---
title: "[PortSwigger] SQL Injection UNION Attack — Retrieving Data from Other Tables"
date: 2026-12-12
tags:
  - writeup
  - portswigger
  - sqli
  - union-based
  - credential-exposure
draft: false
---

> [!summary]
> **Executive Summary:** Combining the column-count and text-column techniques from the two previous labs ([[1 - SQL Injection - UNION Attack Determining Columns|SQL Injection - UNION Attack Determining Columns]], [[2 - SQL Injection - UNION Attack Finding a Text Column|SQL Injection - UNION Attack Finding a Text Column]]), I used a UNION attack against the category filter to read arbitrary data from a table the application never intended to expose: the `users` table. The query returned every username and password hash in the database, including the `administrator` account, which I then used to log in. Overall risk: **Critical** (full compromise of the application's authentication data via a single unauthenticated parameter).

Lab: PortSwigger Web Security Academy, *SQL injection UNION attack, retrieving data from other tables* (Apprentice). The lab instance address, session cookies, CSRF tokens and irrelevant request headers are redacted from the screenshots. The extracted username/password values are the lab's own synthetic per-instance test data (not real credentials) and are shown because they are the technical evidence this lab is about. I followed PortSwigger's own published solution steps for this lab; the write-up below records what I did and observed while following them.

## Reconnaissance & Enumeration

- Same injection point as the previous two labs: the `category` parameter of `GET /filter?category=<name>`.
- Baseline: the "Pets" category page, not yet solved.

![[sqli-union3-1-baseline-page.png]]

*Baseline "Pets" category page before any injection.*

- I intercepted the category request in Burp Proxy/Repeater to confirm the exact request shape before modifying it.

![[sqli-union3-2-burp-repeater-baseline.png]]

*Burp Repeater: baseline `GET /filter?category=Pets` request (host, cookie, referer and target redacted).*

## Exploitation

1. **Confirm two text-capable columns.** Per the lab's solution, I verified the query returns two columns and that both accept text, in one step:

```http
GET /filter?category=Pets'+UNION+SELECT+'abc','def'--  HTTP/2
```

The response was `HTTP/2 200 OK` (9,138 bytes), confirming both columns can hold string data — a precondition for extracting text-based data such as usernames and password hashes.

![[sqli-union3-3-abc-def-two-text-columns.png]]

*Two literal text values in both columns: `200 OK`, confirming both columns accept text (host, cookie, referer and target redacted).*

2. **Query the `users` table directly.** With the column count and types confirmed, I replaced the literal values with columns from a table outside the application's intended query:

```http
GET /filter?category=Pets'+UNION+SELECT+username,+password+FROM+users--  HTTP/2
```

The response rendered the product listing page as normal, but with the `users` table's contents injected into it as extra "products": each username and password hash appeared as a row, including `carlos` and `administrator`.

![[sqli-union3-4-credentials-extracted.png]]

*Response body rendered: `username`/`password` pairs from the `users` table appear inline with the normal product listing (host, cookie, referer and target redacted; the extracted values themselves are the lab's own synthetic test data).*

3. **Use the extracted administrator credentials.** To confirm the extracted data was a real, usable credential pair rather than placeholder text, I went to the application's login page in the browser and signed in as `administrator` using the password hash string extracted in the previous step.

![[sqli-union3-5-login-with-extracted-password.png]]

*Left: the login form with `administrator` as the username and the extracted value entered as the password. Right: the same value selected in Burp's Inspector for comparison against the extraction response (host, cookie, referer and target redacted).*

4. **Result.** The login succeeded and the lab registered as solved, landing on the administrator's own account page.

![[sqli-union3-6-lab-solved-admin-account.png]]

*Lab solved: logged in as `administrator`, "Your username is: administrator" on the account page.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| SQL injection via `category` enables cross-table UNION reads | User input concatenated into the SQL string | Use parameterised queries / prepared statements; never build SQL by string concatenation |
| Entire `users` table readable through an unrelated, unauthenticated endpoint | No query-level restriction limiting the category filter to its own table/columns | Use narrowly-scoped database views or stored procedures for public-facing queries, and a least-privilege database account that cannot read the `users` table at all from this code path |
| Password hashes exposed and directly usable to log in | Weak or unsalted password hashing, and no anomaly detection on the hash format accepted at login | Use a slow, salted hashing algorithm (bcrypt, scrypt, Argon2) so a leaked hash is not trivially usable as a password; consider treating the hash and the login secret as different values entirely |
| No detection of mass data exfiltration | No alerting on abnormally large responses or `UNION`/table-name patterns in parameters | Log and alert on oversized responses from a normally small endpoint, and on SQL keywords in parameters; rate-limit and monitor the login endpoint for credential-stuffing-style use of just-leaked values |
| Administrator account reachable with only a password | No second factor on a privileged account | Enforce multi-factor authentication for all administrative accounts, so a leaked password hash alone is insufficient |

## Lessons Learned

- A UNION attack is not limited to the table the vulnerable query was written against; once the column count and types are known, any table the database user can read is in scope, including tables holding credentials.
- Confirming the text-capable columns first (as in [[2 - SQL Injection - UNION Attack Finding a Text Column|SQL Injection - UNION Attack Finding a Text Column]]) made the final credential-extraction payload a direct substitution, with no further trial and error.
- Extracted "data" is only proven valuable once it is validated — here, by actually using the password hash to log in as administrator, turning a data-exposure finding into a demonstrated full account takeover.
- This chain (column count → text column → cross-table read → credential reuse) is the standard escalation path for UNION-based SQL injection and is worth documenting as a single reusable methodology.
- Related notes: [[1 - SQL Injection - UNION Attack Determining Columns|SQL Injection - UNION Attack Determining Columns]], [[2 - SQL Injection - UNION Attack Finding a Text Column|SQL Injection - UNION Attack Finding a Text Column]], [[2 - SQL Injection - Login Bypass|SQL Injection - Login Bypass]], [[1 - SQL Injection - WHERE Clause Hidden Data|SQL Injection - WHERE Clause Hidden Data]].

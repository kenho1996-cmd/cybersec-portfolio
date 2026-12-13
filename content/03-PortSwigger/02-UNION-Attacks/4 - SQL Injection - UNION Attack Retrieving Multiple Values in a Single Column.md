---
title: "[PortSwigger] SQL Injection UNION Attack — Retrieving Multiple Values in a Single Column"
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
> **Executive Summary:** This lab's query only returns one column capable of holding string data, which would normally limit a UNION attack to extracting a single value per row. By concatenating multiple columns together with a separator string, I retrieved both the username and password hash from the `users` table through that single text column, then split the result to log in as `administrator`. Overall risk: **Critical** (the single-text-column limitation does not meaningfully protect the database — it only requires one extra concatenation step).

Lab: PortSwigger Web Security Academy, *SQL injection UNION attack, retrieving multiple values in a single column* (Apprentice). The lab instance address, session cookies, CSRF tokens and irrelevant request headers are redacted from the screenshots. The extracted username/password values are the lab's own synthetic per-instance test data and are shown because they are the technical evidence this lab is about. I followed PortSwigger's own published solution steps for this lab; the write-up below records what I did and observed while following them.

## Reconnaissance & Enumeration

- Same injection point as the previous labs: the `category` parameter of `GET /filter?category=<name>`.
- I intercepted the baseline category request in Burp Proxy to confirm the request shape before modifying it.

![[sqli-union4-1-burp-intercept-baseline.png]]

*Burp Proxy: intercepted baseline `GET /filter?category=Pets` request (host, cookie, referer and target redacted).*

- Baseline "Pets" category page, not yet solved.

![[sqli-union4-2-baseline-page.png]]

*Baseline "Pets" category page before any injection.*

## Exploitation

1. **Determine the column count and which column accepts text.** Following the same process as [[1 - SQL Injection - UNION Attack Determining Columns|SQL Injection - UNION Attack Determining Columns]] and [[2 - SQL Injection - UNION Attack Finding a Text Column|SQL Injection - UNION Attack Finding a Text Column]], I found the query returns two columns, but only the second accepts text:

```http
GET /filter?category=Pets'+UNION+SELECT+NULL,'abc'--  HTTP/2
```

This returned `HTTP/2 200 OK`, confirming the first column cannot hold text, leaving only one usable text column — the constraint this lab is built around.

![[sqli-union4-3-abc-def-null-single-column-test.png]]

*`UNION SELECT NULL,'abc'--`: `200 OK`, confirming only the second column accepts text (host, cookie, referer and target redacted).*

2. **Concatenate multiple values into the single text column.** Since only one column can carry text, I combined the `username` and `password` columns from the `users` table into that one column, joined with a `~` separator so the two values could be told apart after extraction:

```http
GET /filter?category=Pets'+UNION+SELECT+NULL,username||'~'||password+FROM+users--  HTTP/2
```

The response rendered the concatenated values inline with the product listing, e.g. `carlos~geshuo8wkufavskbdatl` and `administrator~7n08w6tkfohttht2qc04` — each row packing both the username and its password hash into the one available text column.

![[sqli-union4-4-concatenated-credentials-extracted.png]]

*Response rendered: `username~password` pairs concatenated into the single text column (host, cookie, referer and target redacted; the extracted values are the lab's own synthetic test data).*

3. **Split the result and log in.** I took the `administrator` row, split it on the `~` separator, and used the second half as the password at the login page.

![[sqli-union4-5-login-administrator.png]]

*Login form with `administrator` as the username and the password portion of the extracted, concatenated value entered as the password.*

4. **Result.** The login succeeded and the lab registered as solved.

![[sqli-union4-6-lab-solved-admin-account.png]]

*Lab solved: logged in as `administrator`, "Your username is: administrator" on the account page.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| SQL injection via `category` enables cross-table UNION reads | User input concatenated into the SQL string | Use parameterised queries / prepared statements; never build SQL by string concatenation |
| A single text-capable column is still sufficient to exfiltrate multiple fields | String concatenation operators (`\|\|`) are available to any query the injected UNION can run | Restrict the database account used for this query to only the columns/tables it needs (least privilege), so no query path can reach the `users` table at all |
| Password hashes exposed and directly usable to log in | Weak or unsalted password hashing | Use a slow, salted hashing algorithm (bcrypt, scrypt, Argon2) so a leaked hash is not directly usable as a password |
| No detection of concatenation-based exfiltration patterns | No monitoring for SQL operators (`\|\|`, `CONCAT`) or unusual separators in parameters/responses | Log and alert on SQL keywords/operators in request parameters, and on abnormal response sizes from a normally small endpoint |
| Administrator account reachable with only a password | No second factor on a privileged account | Enforce multi-factor authentication for all administrative accounts |

## Lessons Learned

- Limiting a vulnerable query to one text-capable column is not a meaningful mitigation — string concatenation lets an attacker pack an arbitrary number of fields into that single column.
- A consistent, unlikely-to-collide separator (here `~`) is what makes the concatenated output usable afterward; without it, multiple extracted fields would run together unreadably.
- This is a direct variation on [[3 - SQL Injection - UNION Attack Retrieving Data from Other Tables|SQL Injection - UNION Attack Retrieving Data from Other Tables]] — same cross-table read, adapted to a narrower column count by combining values rather than needing a separate column per value.
- Related notes: [[1 - SQL Injection - UNION Attack Determining Columns|SQL Injection - UNION Attack Determining Columns]], [[2 - SQL Injection - UNION Attack Finding a Text Column|SQL Injection - UNION Attack Finding a Text Column]], [[3 - SQL Injection - UNION Attack Retrieving Data from Other Tables|SQL Injection - UNION Attack Retrieving Data from Other Tables]], [[2 - SQL Injection - Login Bypass|SQL Injection - Login Bypass]], [[1 - SQL Injection - WHERE Clause Hidden Data|SQL Injection - WHERE Clause Hidden Data]].
- I later ran an AI pentest agent (Strix) against this same lab instance as a benchmark against my own manual solve above — see [[1 - AI Pentest Agent Benchmark - Strix vs Human on SQL Injection UNION Attack|AI Pentest Agent Benchmark — Strix vs Human on SQL Injection UNION Attack]].

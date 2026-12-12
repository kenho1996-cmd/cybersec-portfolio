---
title: "[PortSwigger] SQL Injection UNION Attack — Finding a Column Containing Text"
date: 2026-12-12
tags:
  - writeup
  - portswigger
  - sqli
  - union-based
draft: false
---

> [!summary]
> **Executive Summary:** Building on the column-count technique from [[1 - SQL Injection - UNION Attack Determining Columns|SQL Injection - UNION Attack Determining Columns]], this lab required identifying *which* of the query's columns can hold attacker-controlled text, as a precondition for extracting arbitrary data with a UNION attack. I confirmed the query returns three columns, then tried a string value in each column position in turn until one was accepted without error. Overall risk: **High** (confirms a specific column is usable as a data-exfiltration channel for a UNION-based attack).

Lab: PortSwigger Web Security Academy, *SQL injection UNION attack, finding a column containing text* (Apprentice). The lab instance address, session cookie and CSRF-irrelevant headers are redacted from the screenshots. I followed PortSwigger's own published solution steps for this lab (confirm the column count with an all-`NULL` UNION, then replace each `NULL` in turn with the lab's provided random string until one position is accepted); the write-up below records what I did and observed while following them.

## Reconnaissance & Enumeration

- Same injection point as the previous two labs: the `category` parameter of `GET /filter?category=<name>`.
- Baseline: the "Gifts" category page, intercepted in Burp Proxy to confirm the exact request shape before modifying it in Repeater.

![[sqli-union2-1-burp-intercept.png]]

*Burp Proxy: intercepted baseline `GET /filter?category=Gifts` request (host, cookie and referer redacted).*

## Exploitation

1. **Confirm the column count.** Following the same approach as the previous lab, I sent:

```http
GET /filter?category=Gifts'+UNION+SELECT+NULL,NULL,NULL--  HTTP/2
```

The response was `HTTP/2 200 OK` (5,205 bytes), confirming the query returns three columns, with none of them yet proven to accept text.

![[sqli-union2-2-three-nulls-success.png]]

*Three `NULL` columns: `200 OK`, confirming the column count before testing which column accepts text (host, cookie and referer redacted).*

2. **Test column 1 with a text value.** Per the lab's solution, I replaced the first `NULL` with a string literal using the random marker value the lab provides on its "finding a column containing text" page (shown here as `abcdef`, used as a placeholder for the lab's actual random string):

```http
GET /filter?category=Gifts'+UNION+SELECT+'abcdef',NULL,NULL--  HTTP/2
```

This returned `HTTP/2 500 Internal Server Error` (2,572 bytes), meaning column 1's underlying data type cannot hold a string value (for example, an integer ID column), and the attack must try the next column instead.

![[sqli-union2-3-abcdef-column1-error.png]]

*Text in column 1: `500 Internal Server Error`, this column cannot be used for text (host, cookie and referer redacted).*

3. **Test column 2 with a text value.** I moved the same style of string value to the second position, this time using the actual random value the lab displayed (`L38CYm` in this run):

```http
GET /filter?category=Gifts'+UNION+SELECT+NULL,'L38CYm',NULL--  HTTP/2
```

This returned `HTTP/2 200 OK` with a markedly larger response body (8,170 bytes, against 5,205 bytes for the plain all-`NULL` request), and the response HTML included `academyLabBanner is-solved`, confirming the lab was solved: column 2 accepts text and the random value was reflected back in the page.

![[sqli-union2-4-column2-text-success.png]]

*Text in column 2: `200 OK`, the lab's random string is accepted and reflected, confirming column 2 as the text-capable column (host, cookie and referer redacted).*

4. **Result.** The lab changed to "Solved", and the Gifts category page (the same injection point as before) rendered normally once back in the browser.

![[sqli-union2-5-lab-solved.png]]

*Lab solved. The Gifts listing shown here is the normal page after the lab registered as solved, with a different product set to earlier labs because each lab instance seeds its own data.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| SQL injection via `category` enables UNION attacks | User input concatenated into the SQL string | Use parameterised queries / prepared statements; never build SQL by string concatenation |
| A column's data type is discoverable by trial and error | Verbose database errors (`500`) distinguish type mismatches from success | Return generic error pages; log the real database error server-side only |
| Attacker-controlled text reflected in a response column | No output encoding/escaping at the point data is rendered | Encode all output in the context it is rendered (HTML-encode for HTML); never trust a column's content just because it came from the database |
| UNION attack feasible at all | Query structure and column types guessable through trial and error | Defence in depth: least-privilege database account, and a WAF to flag `UNION SELECT` patterns (not a substitute for parameterised queries) |
| No detection of column-probing attempts | No alerting on repeated 500s from the same client/session | Log and alert on repeated malformed requests or SQL error responses to the same parameter |

## Lessons Learned

- Determining the column count is necessary but not sufficient for a UNION-based data extraction attack; the attacker also needs at least one column whose underlying type accepts text, to carry extracted string data back in the response.
- A `500` response when testing a given column position means a type mismatch (commonly numeric vs string), not necessarily that the column count is wrong — the column count was already confirmed correct in step 1.
- Testing one column at a time, keeping the others as `NULL`, isolates exactly which position failed; changing several at once would make the error ambiguous.
- Related notes: [[1 - SQL Injection - UNION Attack Determining Columns|SQL Injection - UNION Attack Determining Columns]], [[1 - SQL Injection - WHERE Clause Hidden Data|SQL Injection - WHERE Clause Hidden Data]], [[2 - SQL Injection - Login Bypass|SQL Injection - Login Bypass]].

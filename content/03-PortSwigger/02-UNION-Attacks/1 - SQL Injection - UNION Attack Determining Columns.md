---
title: "[PortSwigger] SQL Injection UNION Attack — Determining the Number of Columns"
date: 2026-12-12
tags:
  - writeup
  - portswigger
  - sqli
  - union-based
draft: false
---

> [!summary]
> **Executive Summary:** The product category filter is vulnerable to SQL injection and the underlying query can be extended with a `UNION SELECT`. Before any data can be extracted with a UNION attack, the attacker must first determine how many columns the original query returns. I did this by appending `UNION SELECT NULL` with an increasing number of `NULL` values until the database stopped rejecting the query, confirming the query returns **three columns**. Overall risk: **High** (confirms the category filter is exploitable for UNION-based data extraction, not just boolean conditions).

Lab: PortSwigger Web Security Academy, *SQL injection UNION attack, determining the number of columns returned by the query* (Apprentice). The lab instance address, session cookie and CSRF-irrelevant headers are redacted from the screenshots. I followed PortSwigger's own published solution steps for this lab (intercept the category request, append `UNION SELECT NULL` variants, increase the NULL count until the error disappears); the write-up below records what I did and observed while following them.

## Reconnaissance & Enumeration

- The shop lists products by category through `GET /filter?category=<name>`, the same injection point used in the WHERE-clause lab (see [[1 - SQL Injection - WHERE Clause Hidden Data|SQL Injection - WHERE Clause Hidden Data]]).
- Baseline: selecting the "Tech gifts" category returns 4 products (3D Voice Assistants, Picture Box, Robot Home Security Buddy, Eye Projectors).

![[sqli-union1-1-baseline-page.png]]

*Baseline "Tech gifts" category page before any injection (lab status not yet solved).*

- I intercepted the category request in Burp Proxy to confirm the exact request shape before modifying it in Repeater.

![[sqli-union1-2-burp-intercept.png]]

*Burp Proxy: intercepted baseline `GET /filter?category=Tech+gifts` request (host, cookie and referer redacted).*

## Exploitation

1. **First probe — a single NULL column.** In Repeater, I changed the `category` parameter to:

```http
GET /filter?category=Tech+gifts'+UNION+SELECT+NULL--  HTTP/2
```

The single quote closes the category string and `--` comments out the rest of the original query, same as in the WHERE-clause lab. The application returned `HTTP/2 500 Internal Server Error`, which per the PortSwigger solution means the number of columns in my `UNION SELECT` does not match the number of columns the original query returns.

![[sqli-union1-3-single-null-error.png]]

*One `NULL` column: `500 Internal Server Error` (host, cookie and referer redacted).*

2. **Second probe — three NULL columns.** I added a third `NULL` (skipping the two-column attempt, which per the lab's expected progression would also have produced an error):

```http
GET /filter?category='+UNION+SELECT+NULL,NULL,NULL--  HTTP/2
```

This time the response was `HTTP/2 200 OK`, with a larger response body (4,030 bytes against 2,525 bytes for the error page), confirming the query executed successfully with three columns.

![[sqli-union1-4-three-nulls-success.png]]

*Three `NULL` columns: `200 OK`, confirming the query returns three columns (host, cookie and referer redacted).*

3. **Result.** Per the lab's goal (determine the column count, not extract data), reaching a `200 OK` with three `NULL` placeholders was sufficient. The lab registered as solved after this request.

![[sqli-union1-5-lab-solved.png]]

*Lab solved. The Tech gifts listing is unchanged because this lab's goal is only to determine the column count, not to display extra data.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| SQL injection via `category` enables UNION attacks | User input concatenated into the SQL string | Use parameterised queries / prepared statements; never build SQL by string concatenation |
| Error messages reveal column-count mismatches | Verbose database errors returned to the client | Return generic error pages; log the real database error server-side only |
| UNION attack feasible at all | Query structure guessable through trial and error | Defence in depth: least-privilege database account, and a WAF to flag `UNION SELECT` patterns (not a substitute for parameterised queries) |
| No detection of column-count probing | No alerting on repeated 500s from the same client/session | Log and alert on repeated malformed requests or SQL error responses to the same parameter |

## Lessons Learned

- Determining the column count is normally the first step of a UNION-based SQL injection attack, before any data extraction is attempted.
- A `500` vs `200` response difference is itself useful signal in a black-box test, even before reading any response content.
- `ORDER BY` with an increasing column number is a common alternative technique for the same goal; `UNION SELECT NULL,NULL,...` was the technique used here, per the lab's intended solution.
- Related notes: [[1 - SQL Injection - WHERE Clause Hidden Data|SQL Injection - WHERE Clause Hidden Data]], [[2 - SQL Injection - Login Bypass|SQL Injection - Login Bypass]].

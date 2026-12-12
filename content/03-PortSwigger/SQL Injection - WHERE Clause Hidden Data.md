---
title: "[PortSwigger] SQL Injection in WHERE Clause — Retrieval of Hidden Data"
date: 2026-12-12
tags:
  - writeup
  - portswigger
  - sqli
draft: false
---

> [!summary]
> **Executive Summary:** The product category filter of a shop application passes the `category` parameter into a SQL query without sanitisation. Appending a boolean-true condition and a comment sequence changed the query logic and made the application return products that the original query was meant to hide. Overall risk: **High** (unauthorised data disclosure; the same flaw class enables broader database access).

Lab: PortSwigger Web Security Academy, *SQL injection vulnerability in WHERE clause allowing retrieval of hidden data* (Apprentice). The lab instance address and session cookie are redacted from the screenshots.

## Reconnaissance & Enumeration

- The shop lists products by category through `GET /filter?category=<name>`, for example `Gifts`.
- The `category` value is the only user-controlled input in the request and is reflected in the page heading.
- Per the lab description, the back end builds a query of the form `SELECT * FROM products WHERE category = '<input>' AND released = 1`, so unreleased products are filtered out. This query shape comes from the lab description, not from output I captured.

![[sqli-where-hidden-data-1-category-page.png]]

*Baseline: the Gifts category page before any manipulation (lab status "Not solved").*

## Exploitation

1. Sent the category request to Burp Repeater and replaced the parameter value with:

```http
GET /filter?category=Gifts' OR 1=1 -- HTTP/2
```

2. The single quote closes the string literal, `OR 1=1` makes the `WHERE` condition always true, and `--` comments out the rest of the query (including the `released = 1` restriction described in the lab).
3. The response rendered normally (HTTP response of about 11.7 KB) with the payload echoed in the page heading and a product list that includes items beyond the original Gifts listing (see Result).

![[sqli-where-hidden-data-2-burp-repeater.png]]

*Burp Repeater: injected `category` value and the rendered response. Host, cookie and referer are redacted.*

## Result

The lab description page shows the lab as **Solved** after the injected request was sent.

![[sqli-where-hidden-data-3-lab-solved.png]]

*Lab page after the attack: status "Solved".*

**Before vs after:** the baseline Gifts page returned **3 products**. After the injected request the application returned **8 products**: There's No Place Like Gnome, Vintage Neck Defender, High-End Gift Wrapping, Lightbulb Moments, Caution Sign, Gym Suit, Baby Minding Shoes and Conversation Controlling Lemon. The extra items were not part of the original Gifts listing, confirming that the original filter no longer applied.

![[sqli-where-hidden-data-4-all-products.png]]

*Rendered response to the injected request showing all 8 products.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| SQL injection via `category` | User input concatenated into the SQL string | Use parameterised queries / prepared statements for every value; never build SQL by string concatenation |
| Hidden items exposed | Access restriction (`released = 1`) lives in the same string an attacker can alter | Enforce visibility in a layer the user input cannot rewrite, such as a database view or application-level authorisation |
| Over-privileged database account | Application connects with broad rights | Apply least privilege: read-only account scoped to the tables the feature needs |
| Payload accepted and reflected | No input validation | Allowlist expected category values server-side and reject everything else; encode output |
| No detection | No alerting on injection patterns | Log and alert on quote/comment sequences in parameters; consider a WAF as defence in depth, not as the fix |

## Lessons Learned

- A single quote that changes application behaviour is a strong signal of string concatenation in a query.
- Comment sequences matter because they remove the developer's trailing conditions, so filters expressed in the same query are not a security boundary.
- Parameterised queries address the root cause; filtering or blocking characters does not.
- Related methodology: [[Nmap Cheatsheet]] (scoping the target before testing).

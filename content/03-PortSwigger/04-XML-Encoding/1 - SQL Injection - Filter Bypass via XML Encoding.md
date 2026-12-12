---
title: "[PortSwigger] SQL Injection — Filter Bypass via XML Encoding"
date: 2026-12-12
tags:
  - writeup
  - portswigger
  - sqli
  - xml
  - waf-bypass
  - credential-exposure
draft: false
---

> [!summary]
> **Executive Summary:** A stock-check feature accepts an XML body and inserts the `storeId` value directly into a SQL query, but a filter in front of the application blocks any request whose body literally contains SQL keywords like `UNION SELECT`. I confirmed the injection point, got blocked by the filter, then bypassed it by encoding the injected text as XML numeric character entities — the filter inspects the raw request body and sees no plaintext keywords, while the backend's XML parser decodes the entities back into the full SQL payload before it reaches the database. This let me extract every user's username and password from the `users` table and log in as `administrator`. Overall risk: **Critical** (the filter adds no real protection against an attacker who controls the encoding of their own input).

Lab: PortSwigger Web Security Academy, *SQL injection with filter bypass via XML encoding* (Apprentice). The lab instance address, session cookie, Referer and Origin headers are redacted from the screenshots. The extracted credentials are the lab's own synthetic per-instance test data and are shown because they are the technical evidence this lab is about. No official solution text was provided for this lab; the write-up below was reconstructed from my own screenshots.

## Reconnaissance & Enumeration

- The product page's stock-check feature sends `productId` and `storeId` to the server as an XML body rather than form fields or JSON.

![[xmlenc1-1-product-page.png]]

*Product page with the stock-check control that triggers the `POST /product/stock` request.*

- I intercepted the baseline request in Burp Proxy to see the exact XML shape before modifying it.

![[xmlenc1-2-burp-intercept-baseline.png]]

```http
POST /product/stock HTTP/2
Content-Type: application/xml

<?xml version="1.0" encoding="UTF-8"?>
<stockCheck>
    <productId>3</productId>
    <storeId>1</storeId>
</stockCheck>
```

*Burp Proxy: intercepted baseline `POST /product/stock` request (host, session cookie, Referer and Origin redacted).*

## Exploitation

1. **Confirm `storeId` is evaluated server-side, not just matched literally.** I sent the request to Burp Repeater and replaced the store ID with a mathematical expression:

```xml
<storeId>1+1</storeId>
```

The application returned a stock count for a different store, confirming the value is evaluated — almost certainly inserted directly into a numeric SQL expression rather than being parsed as a plain integer.

![[xmlenc1-3-storeid-arithmetic-test.png]]

*`<storeId>1+1</storeId>` returns `549 units` — a different stock figure than a literal `storeId=1`, confirming the value is evaluated server-side (host, session cookie, Referer and Origin redacted).*

2. **Probe for SQL injection with a UNION-based payload — and get blocked.** I tried appending a UNION SELECT to check the column count, the same first step used in the earlier UNION-attack labs:

```xml
<storeId>1 UNION SELECT NULL</storeId>
```

This returned `403 Forbidden` with the body `"Attack detected"` — a filter in front of the application is inspecting the request and blocking it on sight of the `UNION SELECT` keywords.

![[xmlenc1-4-union-select-blocked.png]]

*`1 UNION SELECT NULL` triggers `403 Forbidden` / `"Attack detected"` — a keyword filter blocking the literal SQL syntax (host, session cookie, Referer and Origin redacted).*

3. **Bypass the filter by encoding the payload as XML character entities.** The filter inspects the raw request body as plain text, before the server's XML parser has decoded anything. If the injected text never appears as literal characters in the body — only as XML numeric character references — the filter has nothing to match against, while the XML parser still reconstructs the original text for whatever processes it afterward.

Using Burp's **Hackvertor** extension, I highlighted the injected portion and wrapped it in a `@dec_entities` tag, which converts the enclosed text to decimal XML character entities (`&#49;&#32;&#85;...`) when the request is sent:

```xml
<storeId><@dec_entities>1 UNION SELECT NULL</@dec_entities></storeId>
```

![[xmlenc1-5-waf-bypass-dec-entities.png]]

*The same `1 UNION SELECT NULL` payload, now wrapped in a Hackvertor `@dec_entities` tag — the request body contains only numeric character entities, no literal SQL keywords. Response: `65 units` / `null`, confirming the filter was bypassed and the query returned an extra row (host, session cookie, Referer and Origin redacted).*

The response — `65 units` followed by `null` on its own line — confirmed two things: the filter no longer blocked the request, and the query returns exactly one usable column (the lab also returns `0 units` if more than one column is selected, implying an error on a column-count mismatch).

4. **Concatenate and extract credentials.** With only one usable column, I concatenated the `username` and `password` columns with a `~` separator — the same technique used in [[4 - SQL Injection - UNION Attack Retrieving Multiple Values in a Single Column|SQL Injection - UNION Attack Retrieving Multiple Values in a Single Column]] — and encoded the whole payload again with Hackvertor:

```xml
<storeId><@dec_entities>1 UNION SELECT username || '~' || password FROM users</@dec_entities></storeId>
```

![[xmlenc1-6-credentials-extracted.png]]

*Response: three `username~password` rows extracted from the `users` table, including `administrator~qshwyb4fierx4ph16kz6` (host, session cookie, Referer and Origin redacted; the extracted values are the lab's own synthetic test data).*

5. **Log in as administrator and solve the lab**, using the extracted password.

![[xmlenc1-7-lab-solved.png]]

*Lab solved: logged in as `administrator`, "Your username is: administrator" on the account page.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| SQL injection via the `storeId` XML element | User input concatenated into the SQL string | Use parameterised queries / prepared statements; never build SQL by string concatenation, including values extracted from an XML body |
| Keyword-based filter bypassed via XML entity encoding | The filter inspects the raw, pre-parse request body instead of the value the application actually uses | Filtering and validation must happen *after* the input is fully decoded/parsed into its final form, not on the raw transport encoding |
| Filter gave a false sense of security while the underlying injection remained fully exploitable | Defense placed in front of the vulnerability instead of fixing the vulnerability itself | Treat a WAF/filter as defense-in-depth only — it must never be the sole control for a known injection point |
| Full `users` table (including password hashes) exfiltrated via one text column | No bounds on what a single injected query can return | Apply least privilege to the database account used for this query; it should not be able to read the `users` table at all |
| Password directly usable to log in once extracted | Weak or unsalted password hashing | Use a slow, salted hashing algorithm (bcrypt, scrypt, Argon2); enforce multi-factor authentication for administrative accounts |

## Lessons Learned

- A filter that inspects raw request bytes for literal keywords can be bypassed by any encoding the backend parser will decode on its behalf — XML character entities, URL encoding, double encoding, or anything else the parser normalizes before the vulnerable code runs. The filter and the vulnerable sink must agree on what "the input" actually is.
- This is the same underlying vulnerability as the earlier UNION-attack labs ([[1 - SQL Injection - UNION Attack Determining Columns|SQL Injection - UNION Attack Determining Columns]] through [[4 - SQL Injection - UNION Attack Retrieving Multiple Values in a Single Column|SQL Injection - UNION Attack Retrieving Multiple Values in a Single Column]]) — a numeric-context SQL injection reachable by UNION — with an added filter layer that turned out to be trivially bypassable once the injection point accepted structured (XML) input.
- Burp's Hackvertor extension made the bypass a two-click operation (highlight → Extensions → Hackvertor → Encode → `dec_entities`) — worth keeping in mind whenever a filter blocks an otherwise-confirmed injection point and the input format allows for an alternate encoding.
- Related notes: [[1 - SQL Injection - WHERE Clause Hidden Data|SQL Injection - WHERE Clause Hidden Data]], [[1 - SQL Injection - Blind, Conditional Responses|SQL Injection - Blind, Conditional Responses]].

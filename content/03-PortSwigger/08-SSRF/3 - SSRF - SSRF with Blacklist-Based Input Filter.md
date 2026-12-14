---
title: "PortSwigger Lab — SSRF with Blacklist-Based Input Filter"
date: 2026-12-14
tags:
  - writeup
  - portswigger
  - ssrf
  - server-side-request-forgery
  - filter-bypass
draft: false
---

> [!summary] Executive Summary
> Building on [[1 - SSRF - Basic SSRF Against the Local Server|Lab 1]] and [[2 - SSRF - Basic SSRF Against Another Back-End System|Lab 2]], this lab adds a developer-written **blacklist-based anti-SSRF filter** in front of the same `stockApi` parameter: it rejects any value containing `127.0.0.1` and any value containing the literal string `admin`. Both checks are purely string-matching, with no actual URL normalization or canonicalization, which makes them trivial to bypass. Switching to the alternative loopback shorthand `127.1` evades the IP-based blacklist entirely, and double-URL-encoding a single character of the word "admin" (`a` → `%2561`) evades the string-based keyword filter, since the application decodes the URL twice before using it but the filter itself only decodes it once. The combined bypass reaches the same internal admin interface as Lab 1 and deletes the `carlos` user.

## Reconnaissance & Enumeration

The lab description confirms the target is the same `http://localhost/admin` interface as Lab 1, but warns that "the developer has deployed two weak anti-SSRF defenses" that must be bypassed:

![[ssrf3-1-lab-overview.png]]

The same "Check stock" feature is present on the product page:

![[ssrf3-2-product-check-stock.png]]

Intercepting the request and sending it to Burp Repeater shows the familiar `stockApi` parameter carrying a full URL:

![[ssrf3-3-intercepted-stockapi-request.png]]

## Exploitation

### Defense 1 — IP-literal blacklist on `127.0.0.1`

Setting `stockApi=http://127.0.0.1/` and resending the request is rejected outright:

![[ssrf3-4-blocked-127-0-0-1.png]]

```http
HTTP/2 400 Bad Request

"External stock check blocked for security reasons"
```

The filter is evidently matching the literal string `127.0.0.1`. Since IPv4 addresses can be written in multiple equivalent shorthand forms, trying the collapsed two-part form `127.1` (which the OS/network stack still resolves to `127.0.0.1`) slips straight past the string check and returns a normal `200 OK`, confirming the request reached the loopback interface:

![[ssrf3-5-bypass-127-1.png]]

```
stockApi=http://127.1/
```

### Defense 2 — keyword blacklist on `admin`

Appending `/admin` to the now-working loopback address immediately triggers a second block:

![[ssrf3-6-blocked-admin-string.png]]

```
stockApi=http://127.1/admin
→ "External stock check blocked for security reasons"
```

This time the filter is matching the literal substring `admin` anywhere in the URL. Since the application itself appears to URL-decode the parameter value (potentially more than once) before issuing the outbound request, double-URL-encoding a single character of the blocked word evades a filter that only decodes the value once. Encoding the `a` in `admin` as `%2561` (the double-encoded form of `%61`, which is `a`) produces a URL the filter no longer recognizes as containing "admin", but which the backend still decodes down to `/admin` before making the request. This returns the admin interface successfully:

![[ssrf3-7-double-encoded-a-admin-interface.png]]

```
stockApi=http://127.1/%2561dmin
```

With the filter fully bypassed, the `stockApi` parameter is set to the delete-user endpoint for `carlos`, using the same double-encoding trick to keep the word "admin" hidden from the blacklist throughout the path:

```
stockApi=http://127.1/%2561dmin/delete?username=carlos
```

The response comes back as `HTTP/2 302 Found` with `Location: /admin`, confirming the delete request was processed by the internal admin panel:

![[ssrf3-8-delete-carlos-302.png]]

Reloading the lab confirms it is solved:

![[ssrf3-9-lab-solved.png]]

## Privilege Escalation

Not applicable — the filter-bypass chain itself is the complete exploit, reaching the same already-privileged internal admin endpoint described in Lab 1.

## Remediation

- **Never rely on a blacklist of known-bad strings to defend against SSRF.** Blacklists only cover the specific forms the developer thought to anticipate; every encoding variant, IP-address shorthand, and decoding-order quirk that was not explicitly considered is a bypass. Use an allow-list of exact, fully-qualified destination hosts instead, as recommended in Labs 1 and 2.
- **Canonicalize and fully decode a URL exactly once, consistently, before validating it — and validate the final, resolved form, not the raw string.** The root cause of the `admin` bypass here is a mismatch between how many times the filter decodes the input versus how many times the HTTP client that issues the request decodes it; any such mismatch between a security check and the component that acts on its output is independently dangerous, regardless of SSRF.
- **Recognize that IP addresses have many equivalent textual representations** (`127.0.0.1`, `127.1`, `0x7f000001`, `017700000001`, decimal `2130706433`, IPv6-mapped forms like `::ffff:127.0.0.1`, etc.). A filter that string-matches one canonical form will miss all the others; resolve the address with a proper URL/IP parser and compare the resulting numeric value, not the literal text.
- **Apply the same network segmentation and independent-authentication controls on the admin interface** recommended in Labs 1 and 2 — a filter bypass at the application layer should not, by itself, be sufficient to reach a sensitive internal endpoint.

## Lessons Learned

- This lab is a direct illustration of why security filters built on blacklisted substrings are fundamentally fragile: both "defenses" here were defeated by alternate-but-equivalent encodings of the exact same blocked value, not by finding some entirely different attack vector.
- Double-URL-encoding a single character to survive one decode pass while still being understood after two is a general filter-bypass technique applicable well beyond SSRF — the same idea appears in WAF bypasses for XSS and SQL injection payloads (compare [[1 - SQL Injection - Filter Bypass via XML Encoding|SQL Injection Lab: Filter Bypass via XML Encoding]], which defeats a keyword-based WAF with a different encoding scheme but the identical underlying principle: encode just enough to not match the filter, while still decoding correctly where it matters).
- Together, [[1 - SSRF - Basic SSRF Against the Local Server|SSRF Lab 1]], [[2 - SSRF - Basic SSRF Against Another Back-End System|SSRF Lab 2]], and this lab form a clear escalation: no defense at all → no defense but an unknown target address → a defense that looks reasonable on paper but is trivially bypassed by encoding tricks. The lesson compounds: filtering user-supplied destination data is never sufficient on its own.

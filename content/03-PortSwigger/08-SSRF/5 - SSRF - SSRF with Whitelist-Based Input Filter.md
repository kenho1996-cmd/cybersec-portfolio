---
title: "PortSwigger Lab — SSRF with Whitelist-Based Input Filter"
date: 2026-12-14
tags:
  - writeup
  - portswigger
  - ssrf
  - server-side-request-forgery
  - filter-bypass
  - url-parsing
draft: false
---

> [!summary] Executive Summary
> This **Expert**-rated lab replaces the bypassable blacklist from [[3 - SSRF - SSRF with Blacklist-Based Input Filter|Lab 3]] with a seemingly much stronger defense: the application parses the `stockApi` URL and validates that its **hostname** matches an exact whitelisted value, `stock.weliketoshop.net`. The vulnerability lies in a classic URL-parsing inconsistency around **embedded userinfo credentials**: a URL of the form `http://username@stock.weliketoshop.net/` is accepted by the validating parser, which correctly reads `stock.weliketoshop.net` as the host and `username` as mere credentials to discard. However, the component that actually *issues* the outbound HTTP request parses the URL differently when a (double-URL-encoded) `#` fragment marker is present in the userinfo section, causing it to treat everything before the `#` as the real target and discard everything after — including the "whitelisted" hostname. This decode-order and parser-disagreement bug allows an attacker to smuggle an arbitrary internal host (here, the application's own `localhost`) past the whitelist check entirely, reaching the internal admin interface and deleting `carlos`.

## Reconnaissance & Enumeration

The lab description flags this as requiring the bypass of "an anti-SSRF defense," at Expert difficulty:

![[ssrf5-1-lab-overview.png]]

The familiar "Check stock" feature is present on the product page:

![[ssrf5-2-product-check-stock.png]]

Intercepting the request and setting `stockApi=http://127.0.0.1/` in Repeater is rejected, and — unlike Lab 3's generic blacklist message — this error reveals the validation logic directly:

![[ssrf5-3-blocked-non-whitelisted-host.png]]

```http
HTTP/2 400 Bad Request

"External stock check host must be stock.weliketoshop.net"
```

This confirms the application is parsing the supplied URL and validating its **hostname** against an exact whitelist value, rather than matching substrings in the raw string — a far more robust approach than Lab 3's blacklist, in principle.

## Exploitation

### Probing the URL parser with embedded credentials

HTTP URLs support an optional `userinfo` component before the host, in the form `scheme://userinfo@host/path`. Testing `stockApi=http://username@stock.weliketoshop.net/` is **accepted** by the validator — it correctly parses `stock.weliketoshop.net` as the host (matching the whitelist) and treats `username@` as credentials to be discarded, exactly as RFC 3986 specifies. This confirms the validating parser understands and correctly strips userinfo.

The provided PortSwigger solution describes the next diagnostic step: appending a literal `#` immediately after `username` (i.e. `http://username#@stock.weliketoshop.net/`) causes the request to be **rejected** again — the validator appears to treat a `#` inside the userinfo section as suspicious and blocks it outright.

### Smuggling a `#` past the validator with double URL-encoding

Rather than a literal `#`, double-URL-encoding it — `#` → `%23` → `%2523` — produces a payload the validator no longer recognizes as containing a fragment marker, since it only decodes the parameter once (seeing the literal characters `%23`, not a `#`). Setting:

```
stockApi=http://username%2523@stock.weliketoshop.net/
```

returns a very different, highly suspicious response: an **Internal Server Error**, "Could not connect to external stock check service":

![[ssrf5-4-double-encoded-hash-internal-error.png]]

This is the key signal. It indicates that *after* the validator approved the request (seeing the whitelisted `stock.weliketoshop.net` host), a **second** decode pass happened somewhere further down the request pipeline — most likely in the HTTP client library that actually issues the outbound connection — fully decoding `%2523` down to a literal `#`. At that point, the client's own URL parser treats everything from the `#` onward as a **fragment** (which is never sent to a server and is simply discarded), leaving `username` as the entire host it attempts to connect to. The error confirms the backend genuinely tried, and failed, to resolve a host literally named `username`.

### Weaponizing the parser disagreement

Since the component that performs the real connection stops parsing the host at the (double-decoded) `#`, whatever is placed *before* it becomes the actual connection target — while the validator, which never gets to decode that far, still sees `stock.weliketoshop.net` sitting right after the `@` and approves the whole URL as whitelisted. Replacing the dummy `username` with `localhost:80` redirects the real outbound connection to the application's own loopback interface, while the `%2523`-prefixed remainder keeps the validator satisfied:

```
stockApi=http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos
```

Sending this request returns `HTTP/2 302 Found` with `Location: /admin`, confirming the delete request actually reached the internal admin interface on `localhost`, despite the URL nominally — and, to the validator, convincingly — pointing at the whitelisted external stock service:

![[ssrf5-5-delete-carlos-302.png]]

Reloading the lab confirms it is solved:

![[ssrf5-6-lab-solved.png]]

## Privilege Escalation

Not applicable — the parser-disagreement SSRF is the complete exploit chain, reaching the same already-privileged internal admin endpoint seen throughout this series.

## Remediation

- **Validate the exact same parsed representation of a URL that will actually be used to issue the request** — ideally by having the validation code and the HTTP client share one single parse of the string, performed exactly once. Any point where a URL is decoded, re-parsed, or re-interpreted a second time by a different component creates an opportunity for the two components to disagree about what the "real" destination is.
- **Do not treat a hostname-whitelist check as sufficient on a URL that still contains a userinfo (`user@`) component.** RFC 3986 permits credentials before the host specifically so legacy URLs can embed them, but this syntax has no legitimate use in a stock-check API parameter — reject any URL containing `@` in front of the host outright rather than trying to parse around it safely.
- **Keep validation and the outbound network client on the same URL-parsing library and version**, or better, resolve the URL to a final, canonical, already-decoded form once, validate *that* canonical form, and pass the already-parsed structure (not the original string) to the HTTP client — never let the client re-parse and potentially re-interpret the original raw string.
- **Apply the same network segmentation defense-in-depth** recommended in every lab in this series — a parser disagreement at the application layer should never, by itself, be sufficient to reach a sensitive internal admin endpoint.

## Lessons Learned

- This lab is the clearest demonstration in the whole SSRF series of a general security principle: **"parse once, validate that, and never let anything downstream re-parse the original input differently."** Every exploit chain in this series — the blacklist bypass in Lab 3, the open-redirect chain in Lab 4, and this whitelist bypass — ultimately comes down to two components disagreeing about what a piece of attacker-controlled data actually means.
- Embedded userinfo credentials in a URL (`scheme://user@host`) are rarely used legitimately in modern applications but remain fully valid syntax that most URL parsers support — any security check built on top of URL parsing needs to explicitly account for this syntax, not just the common `scheme://host/path` shape.
- The specific "validator decodes once, consumer decodes twice" bug pattern recurs across this series: it is functionally the same root cause as the double-URL-encoding trick used to defeat the `admin` keyword blacklist in [[3 - SSRF - SSRF with Blacklist-Based Input Filter|SSRF Lab 3]], just applied here to a URL's structural delimiter (`#`) instead of to a literal keyword.

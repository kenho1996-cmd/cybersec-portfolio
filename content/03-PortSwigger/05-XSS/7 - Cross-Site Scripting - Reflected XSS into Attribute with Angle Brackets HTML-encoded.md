---
title: "[PortSwigger] Reflected XSS into Attribute with Angle Brackets HTML-encoded"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - xss
  - reflected-xss
  - filter-bypass
draft: false
---

> [!summary]
> **Executive Summary:** The blog search function HTML-encodes `<` and `>` before reflecting the search term back into the page, which stops a straightforward `<script>` or `<svg onload=...>` payload — any new tag is neutralised. The search term, however, still lands unencoded inside an existing HTML attribute (the search box's own `value` attribute), and the application does nothing to stop a `"` from closing that attribute early. Since the exploit doesn't need to open a new tag at all — just add a new attribute to the one already there — the angle-bracket encoding turns out not to matter. Overall risk: **High** (demonstrates that encoding a subset of dangerous characters is not equivalent to preventing XSS; the specific characters needed depend entirely on where the output lands).

Lab: PortSwigger Web Security Academy, *Reflected XSS into attribute with angle brackets HTML-encoded* (Apprentice).

## Reconnaissance & Enumeration

- Same search-box injection point as [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|the first reflected-XSS lab]] in this series, but this time the lab description states up front that angle brackets are HTML-encoded — ruling out any payload that depends on opening a new HTML tag.

![[xss7-1-lab-description.png]]

*Lab description: "Reflected XSS into attribute with angle brackets HTML-encoded" — the search term is reflected with `<`/`>` encoded, but the task still asks for an attribute-based injection calling `alert`.*

- Submitted a harmless probe value (`123`) to see where exactly the search term lands in the response before committing to a payload.

![[xss7-2-probe-baseline.png]]

*Baseline probe: search term `123` submitted via the search box.*

- Intercepted the resulting baseline request in Burp Proxy to confirm its exact shape (`GET /?search=123`) before reasoning about the output context.

![[xss7-3-burp-intercept-baseline.png]]

*Burp Proxy: intercepted baseline request `GET /?search=123`, confirming the search term is sent as a simple query parameter.*

## Exploitation

1. **Confirm angle-bracket encoding rules out new tags.** Since `<` and `>` are HTML-encoded on output, any payload that depends on opening a fresh element (`<script>`, `<svg onload=...>`, `<img onerror=...>`) will render as inert, escaped text rather than executing — this lab specifically forces a different technique.

2. **Reuse the existing tag instead of opening a new one.** The search term is reflected unencoded into the search box's own `value="..."` attribute. Since the attribute's quote character (`"`) is *not* encoded, I can close that attribute early and append a brand-new attribute to the same, already-open `<input>` tag — no angle brackets required at all:

   ```html
   "onmouseover="alert(1)
   ```

   The leading `"` closes the `value` attribute; `onmouseover="alert(1)` is then parsed as a second, independent attribute on the same tag — a legitimate event-handler attribute, not a new element.

3. **Submit and confirm the attribute injected correctly.** The response reflects `0 search results for '"onmouseover="alert(1)'`, and the lab is marked `Solved` — the `onmouseover` handler fires as soon as the mouse passes over the now-reflected search box, satisfying the `alert()` requirement without ever needing an unencoded angle bracket.

![[xss7-4-payload-lab-solved.png]]

*After submitting `"onmouseover="alert(1)`: `0 search results for '"onmouseover="alert(1)'` and the lab marked `Solved` — the new `onmouseover` attribute was added to the existing search-box tag, with no new tag opened.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Reflected XSS into an HTML attribute, bypassable despite angle-bracket encoding | Only `<` and `>` are encoded; the quote character delimiting the attribute value is not encoded, so the attribute itself can still be closed early | Encode *all* characters that are meaningful in the specific output context — for an HTML attribute value, that includes `"` (or `'`, depending on the quoting style) in addition to `<` and `>` |
| New attributes (e.g. `onmouseover`) could be appended to an existing tag | No validation restricts what can follow once an attribute is closed; the parser accepts any well-formed attribute = value pair | Prefer context-aware output encoding libraries that escape every character with special meaning in the attribute context, rather than a manual, partial blocklist of characters |
| Encoding only a subset of "dangerous-looking" characters created a false sense of safety | Angle-bracket encoding addresses the most common/obvious XSS pattern (opening a new tag) but not the full attack surface for this output context | Treat HTML-encoding decisions on a per-context basis (HTML body vs. attribute vs. JS string vs. URL) and verify each context's full required character set — "we encode some HTML special characters" is not equivalent to "this output is safe" |

## Lessons Learned

- This lab is a direct lesson that partial encoding is not the same as safe encoding: blocking `<`/`>` stops *new-tag* injection specifically, but does nothing about attribute-breakout injection into a tag the application already wrote — attacking the gap between "encoded some dangerous characters" and "encoded the characters that are actually dangerous in this specific context" is the whole technique.
- Probing with an inert value and checking the raw request/response in Burp before committing to a payload — same discipline as [[3 - Cross-Site Scripting - DOM XSS in document.write Sink|Lab 3]] — is what confirmed the value lands in an attribute rather than a tag body, which is the fact the whole exploit depends on.
- `"onmouseover="alert(1)` (or `"onfocus="alert(1)` autofocus variants) is a standard fallback whenever angle-bracket filtering blocks new-tag payloads but the reflection point is inside an existing tag's attribute list.
- Related notes: [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|Cross-Site Scripting - Reflected XSS into HTML Context]], [[3 - Cross-Site Scripting - DOM XSS in document.write Sink|Cross-Site Scripting - DOM XSS in document.write Sink]].

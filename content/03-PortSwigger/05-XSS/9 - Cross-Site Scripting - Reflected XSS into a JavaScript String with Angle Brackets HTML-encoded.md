---
title: "[PortSwigger] Reflected XSS into a JavaScript String with Angle Brackets HTML-encoded"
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
> **Executive Summary:** The search-query-tracking functionality reflects the search term inside a JavaScript string literal (not inside HTML markup), and angle brackets (`<`/`>`) are HTML-encoded on output. Encoding angle brackets is irrelevant here, though, because the reflection point is already inside a `<script>` context — there's no HTML tag to open or close in the first place. The exploit instead needs to break out of the *JavaScript string literal itself*, using the string's own quote character to terminate it early and chain in a new, independently-executing JavaScript expression. Overall risk: **High** (demonstrates that HTML-encoding controls are context-specific: encoding that is effective for an HTML body or attribute context provides zero protection once the reflection point is inside a script block).

Lab: PortSwigger Web Security Academy, *Reflected XSS into a JavaScript string with angle brackets HTML encoded* (Apprentice).

## Reconnaissance & Enumeration

- The lab description states the reflection occurs inside a JavaScript string (as opposed to the earlier labs' HTML-body or HTML-attribute contexts), and that angle brackets are HTML-encoded — explicitly ruling out any payload that depends on opening a new HTML tag.

![[xss9-1-lab-description.png]]

*Lab description: "Reflected XSS into a JavaScript string with angle brackets HTML encoded" — the search term lands inside a JavaScript string on the page, with `<`/`>` HTML-encoded.*

- Submitted a harmless probe value (`123`) to establish the request shape before reasoning about the exact JavaScript context the value lands in.

![[xss9-2-probe-baseline.png]]

*Baseline probe: search term `123` submitted via the search box.*

- Intercepted the resulting baseline request in Burp Proxy to confirm it's a simple `GET /?search=123` query-parameter submission, consistent with the earlier reflected-XSS labs in this series.

![[xss9-3-burp-intercept-baseline.png]]

*Burp Proxy: intercepted baseline request `GET /?search=123`.*

## Exploitation

1. **Confirm angle-bracket encoding doesn't apply to this context.** Since the reflection point is already inside a JavaScript string literal embedded in a `<script>` block, HTML-encoding `<`/`>` has no bearing on the exploit — no HTML tag needs to be opened or closed. The relevant delimiter here is the **string's own quote character**, not an HTML tag character.

2. **Break out of the JavaScript string using its own quote, then chain a new expression with the string-concatenation operator.** Rather than trying to inject a `<script>` tag (which the angle-bracket encoding would neutralise anyway, and which isn't even the right context), the payload terminates the existing string literal and appends a JavaScript expression directly:

   ```
   '-alert(1)-'
   ```

   The leading `'` closes the original string; `-alert(1)-` is then parsed as a numeric-subtraction expression against the call to `alert(1)` (JavaScript coerces freely here), and the trailing `'` re-opens a dummy string literal so the overall line still parses as valid, syntactically-complete JavaScript rather than throwing a syntax error that would prevent `alert(1)` from ever running.

3. **Submit via Burp Repeater and confirm execution.** Sending `GET /?search='-alert(1)-'` returns a rendered response where the lab is marked `Solved` and the page shows `0 search results for "-al...` — confirming the injected code executed inside the page's own `<script>` context.

![[xss9-4-payload-lab-solved.png]]

*Burp Repeater: request `GET /?search='-alert(1)-'` (request line highlighted) with the rendered response showing `LAB Solved` and the reflected `-al...` search-results text.*

4. **Confirm the exact injection context from the raw response source.** Viewing the same Repeater response's **Raw** tab (and the Inspector's decoded-parameter view) shows the precise line the search term lands in:

   ```js
   var searchTerms = ''-alert(1)-'';
   document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');
   ```

   This confirms the reasoning in steps 1–2 directly: the payload closed the original `''` string, spliced in `-alert(1)-` as a live expression, and reopened a dummy string so the `var searchTerms = ...;` statement still parses — exactly as intended, with no angle brackets involved anywhere in the injected line.

![[xss9-5-injection-context-script.png]]

*Burp Repeater response (Raw tab): the exact injected line, `var searchTerms = ''-alert(1)-'';`, confirming the payload broke out of the JavaScript string literal rather than any HTML tag.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Reflected XSS by breaking out of a JavaScript string literal | User input is concatenated directly into a JavaScript string inside a `<script>` block, with no JavaScript-aware escaping of the quote character | Use context-aware output encoding: a value destined for a JavaScript string literal must have `'`, `"`, `\`, and other JS-meaningful characters escaped — HTML encoding of `<`/`>` does nothing for this context |
| Angle-bracket encoding gave a false sense of coverage | The encoding was presumably designed against HTML-body/tag injection and never updated once the same input became reachable from a script context | Treat every distinct output context (HTML body, HTML attribute, JavaScript string, URL, CSS) as needing its own, specifically-matched encoding scheme — a single blanket encoding pass rarely covers all of them correctly |
| Attacker-controlled data embedded directly into application JavaScript at all | Server-side template logic writes the raw search term into a `<script>` block rather than passing it through a safe data channel | Avoid embedding user input directly into inline script; if dynamic data must reach client-side JavaScript, serialize it properly (e.g. `JSON.stringify` server-side with correct escaping) or pass it via a `data-*` HTML attribute read by JavaScript instead of writing it as a literal into script source |

## Lessons Learned

- This lab is a clean illustration that **the encoded character set must match the output context**, not just "look like" XSS prevention. Angle-bracket encoding is exactly the right control for HTML-body injection ([[1 - Cross-Site Scripting - Reflected XSS into HTML Context|Lab 1]]) and useless for JavaScript-string injection — the same defensive control can be both correct and completely irrelevant depending on where the tainted value ends up.
- The general technique — close the existing string with its own quote, then use a language operator (here, `-`) to splice in a new expression, then reopen a dummy string so the overall statement still parses — is directly reusable any time a reflected value lands inside a JS string literal, independent of what HTML-level encoding is or isn't in place.
- This is a useful contrast with [[7 - Cross-Site Scripting - Reflected XSS into Attribute with Angle Brackets HTML-encoded|Lab 7]]: both labs defeat an angle-bracket filter by exploiting a different delimiter in the actual output context (an HTML attribute's quote there, a JS string's quote here) rather than trying to fight the filter head-on.
- Related notes: [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|Cross-Site Scripting - Reflected XSS into HTML Context]], [[7 - Cross-Site Scripting - Reflected XSS into Attribute with Angle Brackets HTML-encoded|Cross-Site Scripting - Reflected XSS into Attribute with Angle Brackets HTML-encoded]].

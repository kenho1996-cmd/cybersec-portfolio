---
title: "[PortSwigger] Reflected XSS into HTML Context with Nothing Encoded"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - xss
  - reflected-xss
draft: false
---

> [!summary]
> **Executive Summary:** A blog's search function reflects the user-supplied search term directly back into the page's HTML with no output encoding at all. Submitting a `<script>` tag as the search term causes the browser to parse and execute it as part of the page, allowing arbitrary JavaScript to run in the victim's browser session. Overall risk: **High** (classic reflected XSS — in a real attack this would let an attacker hijack sessions, perform actions as the victim, or serve further malicious content via a crafted link).

Lab: PortSwigger Web Security Academy, *Reflected XSS into HTML context with nothing encoded* (Apprentice).

## Reconnaissance & Enumeration

- The lab is a blog application ("We Like To Blog") with a search box that submits the query as a URL parameter and echoes the search term back into the resulting page.
- The lab description states the goal plainly: perform a cross-site scripting attack that calls the `alert` function — i.e. prove arbitrary script execution, not just HTML injection.

![[xss1-1-lab-description.png]]

*Lab description: "Reflected XSS into HTML context with nothing encoded" — the search function reflects user input into the page without encoding.*

## Exploitation

1. **Identify the injection point.** The search box submits the entered term to the server, which reflects it back verbatim into the resulting "search results" page — a classic reflected-XSS sink if the value isn't HTML-encoded on the way out.

2. **Submit a `<script>` payload instead of a search term:**

   ```html
   <script>alert(1)</script>
   ```

   Because the application performs no encoding on the reflected value, the browser parses this as a literal `<script>` element rather than as inert text, and executes it immediately when the results page renders.

![[xss1-2-payload-submitted-lab-solved.png]]

*Payload `<script>alert(1)</script>` submitted via the search box. The application reflects it unencoded into the page, and the lab is already marked `Solved`.*

3. **Observe the script execute.** The injected `<script>` tag runs as soon as the page loads, firing a native browser `alert()` dialog — direct, unambiguous proof of arbitrary JavaScript execution in the page's origin.

![[xss1-3-alert-popup.png]]

*The reflected `<script>alert(1)</script>` executes on page load, producing a JavaScript alert dialog scoped to the lab's origin — confirmation of code execution, not just HTML injection.*

4. **Dismiss the alert and confirm the reflection.** After clicking OK, the page renders `0 search results for ''` — the browser consumed the `<script>` tag as markup rather than displaying it as literal search-term text, which is exactly what confirms the input was interpreted as HTML/JS rather than escaped.

![[xss1-4-search-results-lab-solved.png]]

*After the alert is dismissed: `0 search results for ''` and the `LAB Solved` badge — the payload was executed as script, not rendered as text.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Reflected XSS in the blog search function | User-controlled search term is concatenated directly into the HTML response with no output encoding | HTML-encode all user-controlled output at the point it is written into an HTML context (encode `<`, `>`, `&`, `"`, `'`); prefer a templating engine with auto-escaping enabled by default |
| Arbitrary `<script>` tags accepted and executed | No input validation or sanitisation on the search parameter | Defense-in-depth: deploy a Content-Security-Policy (CSP) that blocks inline `<script>` execution, in addition to fixing the encoding issue — CSP alone should not be relied on as the sole fix |
| No contextual awareness of where input lands in the response | Output encoding, if any, is not applied consistently across every place user input is reflected | Apply context-aware encoding at every injection sink (HTML body, HTML attribute, JS string, URL) rather than a single blanket filter |

## Lessons Learned

- The distinction between HTML injection and true XSS is whether the browser *parses and executes* the injected markup rather than just displaying it — the `alert()` firing (not just the raw `<script>` tag appearing in a page) is what proves real script execution.
- "Nothing encoded" is the simplest possible case of this vulnerability class: the payload didn't need any filter bypass, obfuscation, or alternate event-handler trick — it worked exactly as typed, which makes it a useful baseline before tackling labs with partial encoding or filtering.
- Reflected XSS requires a victim to follow an attacker-crafted link (the payload lives in the request, not stored server-side); the impact model is different from stored XSS, but the fix (output encoding at render time) is identical.

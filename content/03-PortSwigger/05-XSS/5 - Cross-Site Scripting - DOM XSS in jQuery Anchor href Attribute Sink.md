---
title: "[PortSwigger] DOM XSS in jQuery Anchor href Attribute Sink Using Source location.search"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - xss
  - dom-xss
draft: false
---

> [!summary]
> **Executive Summary:** The "Submit feedback" page's "back" link is a jQuery-selected anchor (`<a>`) element whose `href` attribute is set directly from a `returnPath` query parameter, with no validation on what scheme that path uses. Because `href` accepts a `javascript:` URL as a valid value, the link itself becomes the payload — no script injection via `<script>` tags, event handlers, or HTML breakout is needed at all; clicking the manipulated link simply runs attacker-chosen JavaScript in the page's own origin. Overall risk: **High** (this variant is especially dangerous because the malicious URL doesn't need to render anything unusual on the page — it looks like an ordinary link until clicked, making it well suited to being shared or sent to a victim).

Lab: PortSwigger Web Security Academy, *DOM XSS in jQuery anchor `href` attribute sink using `location.search` source* (Apprentice).

## Reconnaissance & Enumeration

- The lab description names the exact mechanism: jQuery's `$` selector finds an anchor element on the "Submit feedback" page and sets its `href` attribute from `location.search` — specifically a `returnPath` parameter intended to control where the "back" link sends the user.

![[xss5-1-lab-description.png]]

*Lab description: "DOM XSS in jQuery anchor `href` attribute sink using `location.search` source" — the submit-feedback page's "back" link `href` is set from a `returnPath` query parameter.*

- Baseline: the "Submit feedback" page loaded with `returnPath=/`, the normal/expected value.

![[xss5-2-baseline-feedback-page.png]]

*Baseline request: `?returnPath=/` — the intended, benign use of the parameter to point the "back" link at the home page.*

## Exploitation

1. **Confirm the injection point and context.** Changing `returnPath` to a random alphanumeric string and inspecting the page's "back" `<a>` element shows that value placed directly inside its `href` attribute — confirming the parameter controls that attribute with no validation on the value's format or scheme.

2. **Replace the path with a `javascript:` URL.** Because `href` accepts any URL scheme a browser recognises, including `javascript:`, there is no need to break out of an attribute or inject HTML at all — the entire exploit is just supplying a scheme the application never expected to see in what it assumed would always be a relative path:

   ```
   returnPath=javascript:alert(document.cookie)
   ```

   I built the full URL with this payload in the `returnPath` query parameter and navigated to it.

![[xss5-3-returnpath-javascript-payload.png]]

*Address bar: the full exploit URL with `returnPath=javascript:alert(document.cookie)` — the page itself is still "Not solved" at this point, since the payload only runs once the link is clicked.*

3. **Trigger the payload by clicking the link.** Loading the page with this URL sets the "back" link's `href` to `javascript:alert(document.cookie)`. The `alert()` doesn't fire on page load — a `javascript:` URL only executes when the link itself is actually clicked, which is what makes this sink meaningfully different from the previous `document.write`/`innerHTML` labs. Clicking "back" ran the payload and solved the lab.

![[xss5-4-lab-solved.png]]

*After clicking the manipulated "back" link: the `javascript:` URL executed, and the lab is marked `Solved`.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| DOM-based XSS via `location.search` → anchor `href` attribute | A user-controlled query parameter is assigned directly to an `href` attribute with no validation of the resulting URL's scheme | Validate that `returnPath` (and any user-controlled redirect/link target) is a relative path or matches an explicit allowlist of permitted destinations before assigning it to `href` |
| `javascript:` scheme accepted as a valid `href` value | No scheme restriction on URLs assigned to `href` from user input | Reject or strip any URL whose scheme is not `http`/`https` (or a relative path) before using it in a link; never trust that "it's just a path" without checking |
| Payload requires user interaction (a click) rather than firing on load | Inherent to the `javascript:` URL sink, not itself a separate bug | Treat this as equally severe despite the extra click: an attacker fully controls the link text and surrounding context, making the click trivial to induce via phishing or a crafted referring page |
| Vulnerability invisible to server-side inspection | Both source (`location.search`) and sink (jQuery `.attr('href', ...)` or equivalent) are evaluated entirely in client-side JavaScript | As with the other DOM-XSS labs in this series, server-side logs and WAFs do not see this data flow; client-side code review and dynamic testing of every sink that writes to `href`, `src`, `action`, or similar URL-bearing attributes is required |

## Lessons Learned

- This is the first lab in this series where the "script" isn't `<script>`, an event handler, or injected markup at all — it's a URL scheme. `javascript:` URLs are a frequently-overlooked DOM-XSS sink because they look completely benign in markup (`<a href="...">`) and only betray themselves at the moment of being clicked.
- The exploit required no HTML injection and no breakout of any attribute — the entire vulnerability is "this attribute accepts any scheme, including one that executes code," which is a useful reminder that not every DOM-XSS sink is about HTML parsing at all.
- Confirming the injection point (random string lands in `href`) before committing to the final payload, the same discipline used in [[3 - Cross-Site Scripting - DOM XSS in document.write Sink|the document.write lab]], is what told me this was a direct attribute assignment and not, for example, a path that got concatenated with other segments.
- This is a direct variation on the `location.search` → sink pattern running through [[3 - Cross-Site Scripting - DOM XSS in document.write Sink|Lab 3]] and [[4 - Cross-Site Scripting - DOM XSS in innerHTML Sink|Lab 4]]: same source every time, but the correct payload depends entirely on which specific sink receives the value — `document.write` needed an attribute breakout, `innerHTML` needed an event-handler element, and this `href` sink needed neither, just an unexpected URL scheme.
- Related notes: [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|Cross-Site Scripting - Reflected XSS into HTML Context]], [[2 - Cross-Site Scripting - Stored XSS into HTML Context|Cross-Site Scripting - Stored XSS into HTML Context]], [[3 - Cross-Site Scripting - DOM XSS in document.write Sink|Cross-Site Scripting - DOM XSS in document.write Sink]], [[4 - Cross-Site Scripting - DOM XSS in innerHTML Sink|Cross-Site Scripting - DOM XSS in innerHTML Sink]].

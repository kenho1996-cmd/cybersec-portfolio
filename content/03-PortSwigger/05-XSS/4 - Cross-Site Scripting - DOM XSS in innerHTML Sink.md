---
title: "[PortSwigger] DOM XSS in innerHTML Sink Using Source location.search"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - xss
  - dom-xss
draft: false
---

> [!summary]
> **Executive Summary:** Like [[3 - Cross-Site Scripting - DOM XSS in document.write Sink|the previous lab]], the search-tracking functionality reads the search term from `location.search` client-side, but this time assigns it directly to an element's `innerHTML` rather than passing it to `document.write`. The `innerHTML` sink parses its input as HTML and will render arbitrary elements, but — unlike `document.write` — it will **not** execute a `<script>` tag inserted this way, so the lab requires a payload built entirely from an element whose script execution is attribute-driven rather than tag-driven. Overall risk: **High** (another DOM-based XSS: the source/sink pair is entirely client-side, invisible to server-side inspection, and this lab specifically demonstrates that "it's rendered as HTML" is not the same guarantee as "a `<script>` tag inside it will run").

Lab: PortSwigger Web Security Academy, *DOM XSS in `innerHTML` sink using source `location.search`* (Apprentice).

## Reconnaissance & Enumeration

- Same application as the previous two labs, same `location.search` source, but a different sink: the lab description states the search term is assigned to a `div` element's `innerHTML`, changing the DOM's HTML content directly rather than writing a fresh document.

![[xss4-1-lab-description.png]]

*Lab description: "DOM XSS in `innerHTML` sink using source `location.search`" — the search term is assigned directly to an element's `innerHTML`.*

## Exploitation

1. **Recognise the sink's specific limitation.** A browser's HTML parser deliberately does not execute `<script>` elements that are inserted via `innerHTML` — this is a built-in mitigation against exactly this class of bug. A payload that worked against the `document.write` sink in the previous lab (a bare `<script>alert(1)</script>`) would therefore silently fail to execute here, even though it would still be inserted into the DOM as inert markup.

2. **Use an element whose script execution is attribute-driven, not tag-driven.** An `<img>` tag with a deliberately broken `src` and an `onerror` handler sidesteps this restriction entirely: the browser still fires `onerror` event handlers on elements inserted via `innerHTML`, because that's ordinary DOM/event-handling behaviour, not script parsing.

   ```html
   <img src=1 onerror=alert(1)>
   ```

   `src=1` is not a resolvable image URL, so the `onerror` event fires immediately once the browser attempts (and fails) to load it — triggering the handler's JavaScript.

![[xss4-2-payload-entered.png]]

*Payload `<img src=1 onerror=alert(1)>` entered as the search term, before submission.*

3. **Submit and confirm execution.** After submission, the broken-image placeholder icon itself is visible proof that the `<img>` tag was genuinely inserted into the live DOM via `innerHTML` (rather than just displayed as escaped text) — its `src=1` request fails as expected, firing `onerror` and the `alert()`, and the lab is marked solved.

![[xss4-3-broken-img-lab-solved.png]]

*After submission: the broken-image icon confirms a real `<img>` element was inserted via `innerHTML`, its `onerror` handler fired the `alert()`, and the lab is marked `Solved`.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| DOM-based XSS via `location.search` → `innerHTML` | Client-side script assigns unencoded user-controlled data directly to an element's `innerHTML` | Use `textContent` instead of `innerHTML` when inserting plain text; if HTML must be inserted dynamically, sanitise it first with a vetted library (e.g. DOMPurify) rather than assigning raw input |
| `<script>`-tag filtering (if any) would not have stopped this payload | The vulnerability does not depend on `<script>` tags executing at all — event-handler attributes on ordinary elements (`onerror`, `onload`, etc.) execute independently of script-tag parsing | Do not treat "no `<script>` tags allowed" as a sufficient XSS control; any HTML sanitisation must also strip or neutralise event-handler attributes and other script-capable constructs (`javascript:` URLs, SVG `onload`, etc.) |
| Vulnerability invisible to server-side inspection | Both source (`location.search`) and sink (`innerHTML` assignment) are evaluated entirely in client-side JavaScript | As with the `document.write` sink, this class requires client-side code review and dynamic browser-based testing — server logs and WAFs never see the exploited data flow |

## Lessons Learned

- The key fact this lab demonstrates: `innerHTML` parses its input as real HTML and will happily insert arbitrary elements, but the browser specifically refuses to execute a `<script>` tag inserted this way. That's a narrower, more surprising restriction than "no XSS possible here" — it just means the payload has to use an element whose script execution isn't gated on being inside a `<script>` tag.
- `<img src=1 onerror=alert(1)>` is the standard payload shape for exactly this situation, and is worth remembering as a drop-in alternative whenever a `<script>` payload gets silently swallowed by an `innerHTML`-style sink.
- The broken-image icon rendering on the page was itself useful confirmation *before* even checking for the alert — seeing a real (if broken) `<img>` element appear where plain text was expected is a quick visual signal that input landed in an HTML-parsing sink rather than being escaped.
- This is a direct variation on [[3 - Cross-Site Scripting - DOM XSS in document.write Sink|the previous lab]]: same source, same general DOM-XSS class, but the sink's specific execution rules forced a different payload shape — a reminder that "DOM XSS" is not one single payload, it's a class of bugs whose correct exploit depends on exactly which sink is involved.
- Related notes: [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|Cross-Site Scripting - Reflected XSS into HTML Context]], [[2 - Cross-Site Scripting - Stored XSS into HTML Context|Cross-Site Scripting - Stored XSS into HTML Context]], [[3 - Cross-Site Scripting - DOM XSS in document.write Sink|Cross-Site Scripting - DOM XSS in document.write Sink]].

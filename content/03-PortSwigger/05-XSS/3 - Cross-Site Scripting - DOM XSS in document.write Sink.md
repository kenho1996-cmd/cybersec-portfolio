---
title: "[PortSwigger] DOM XSS in document.write Sink Using Source location.search"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - xss
  - dom-xss
draft: false
---

> [!summary]
> **Executive Summary:** The blog's search-tracking functionality reads the search term straight out of `location.search` (the URL's query string) client-side and writes it into the page via `document.write`, with no encoding. Unlike the first two labs, the server never sees the exploit happen — the vulnerable data flow (source → sink) runs entirely in the browser's own JavaScript, so standard URL-encoding of the query string isn't enough on its own to stop it: the payload needs to break out of the specific HTML attribute context `document.write` places it in. Overall risk: **High** (DOM-based XSS — a client-side source/sink pair that a server-side scanner or WAF inspecting request bodies would not catch, since the vulnerable logic never touches the server at all for this step).

Lab: PortSwigger Web Security Academy, *DOM XSS in `document.write` sink using source `location.search`* (Apprentice).

## Reconnaissance & Enumeration

- The lab description identifies the exact source and sink up front: the search-tracking script reads `location.search` and passes it to `document.write`, which the two previous labs' server-rendered sinks didn't do — this one is purely client-side.

![[xss3-1-lab-description.png]]

*Lab description: "DOM XSS in `document.write` sink using source `location.search`" — explicitly names the vulnerable source/sink pair.*

## Exploitation

1. **Probe the sink with a random alphanumeric string first.** Rather than guessing the output context blind, I entered a harmless marker value (`1232232`) into the search box.

![[xss3-2-devtools-baseline-probe.png]]

*Probe value `1232232` entered into the search box before submission.*

2. **Inspect the rendered element to find the exact injection context.** After submitting, the DevTools Inspector shows the page's `trackSearch()` function calling `document.write('<img src="/resources/images/tracker.gif?searchTerms=' + query + '">')` — and the resulting DOM confirms the probe value landed inside the `src` attribute of a dynamically written `<img>` tag: `<img src="/resources/images/tracker.gif?searchTerms=123">`.

![[xss3-3-injection-context-img-src.png]]

*DevTools Inspector: the `trackSearch()` function's `document.write` call (top box) and the resulting `<img src="...searchTerms=123">` element (bottom box) — confirming the source/sink pair writes the search term into an `img` tag's `src` attribute.*

3. **Craft a payload for that attribute context.** Since the value lands inside a quoted `src` attribute rather than a tag body, a plain `<script>` tag wouldn't work — it would just be inert attribute text. Breaking out of the attribute first, closing the tag, and opening a new element with an `onload` event handler solves that:

   ```html
   "><svg onload=alert(1)>
   ```

   The leading `">` closes the quoted `src` attribute and the enclosing `<img>` tag; `<svg onload=alert(1)>` is a self-contained element whose `onload` event fires as soon as the browser parses and renders it — no `<script>` tag required, which also sidesteps any filter that only blocks `<script>` specifically.

4. **Submit and confirm execution.** Because this is a DOM-based sink, the payload executes client-side as soon as `document.write` renders it — there's no server round-trip required for the script itself to run, only for the page to load with the malicious query string attached.

![[xss3-4-search-results-lab-solved.png]]

*After submission: `0 search results for '"><svg onload=alert(1)>'` and the `LAB Solved` badge — the `<svg onload>` fired during render, confirming DOM-based script execution.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| DOM-based XSS via `location.search` → `document.write` | Client-side script reads the URL query string and writes it into the page's HTML with no encoding or context-aware escaping | Avoid `document.write` entirely in favour of safe DOM APIs (`textContent`, `createElement` + `setAttribute`) that do not parse their input as HTML; if HTML must be written dynamically, use a vetted sanitisation library (e.g. DOMPurify) first |
| Payload needed to escape an HTML-attribute context, not just raw text | Output encoding, if any, was not matched to the actual rendering context (attribute vs. tag body vs. script) | Apply context-aware encoding specific to where the value is written — attribute-encoding for attribute values, HTML-encoding for tag bodies — rather than a single generic filter |
| Event-handler-based payload (`onload`) bypassed any filtering aimed only at `<script>` tags | Filtering (if present) targeted a specific tag name rather than the broader class of "anything that can execute script" | Do not rely on blocklisting specific tags/attributes; a browser has many script-execution vectors (`onload`, `onerror`, `javascript:` URLs, etc.) that a tag-specific filter will miss |
| Vulnerability invisible to server-side request inspection | The source (`location.search`) and sink (`document.write`) are both evaluated entirely client-side in the browser, after the server has already responded | Treat DOM-based XSS as a distinct testing category from server-reflected/stored XSS; server-side WAFs and logging cannot detect or prevent this class, so client-side code review and browser-based dynamic testing are required |

## Lessons Learned

- This is a materially different vulnerability class from [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|the reflected]] and [[2 - Cross-Site Scripting - Stored XSS into HTML Context|stored]] labs, even though the end result (an `alert()` firing) looks the same: the source/sink pair here never touches the server during the vulnerable step, so this is **DOM-based XSS**, not reflected or stored. A tool or process that only inspects server requests/responses would miss this entirely.
- Probing the sink with an inert value before crafting the real payload is what told me I needed to break out of an HTML attribute rather than inject a bare `<script>` tag — guessing the payload without first observing the rendering context would likely have failed silently.
- `<svg onload=alert(1)>` is a reusable technique for contexts where `<script>` tags specifically might be filtered or stripped: an event-handler attribute on a parsed element fires just as reliably and doesn't require the `<script>` tag name at all.
- Related notes: [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|Cross-Site Scripting - Reflected XSS into HTML Context]], [[2 - Cross-Site Scripting - Stored XSS into HTML Context|Cross-Site Scripting - Stored XSS into HTML Context]].

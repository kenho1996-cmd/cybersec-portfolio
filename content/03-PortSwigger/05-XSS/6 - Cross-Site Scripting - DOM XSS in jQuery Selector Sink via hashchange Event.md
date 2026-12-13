---
title: "[PortSwigger] DOM XSS in jQuery Selector Sink via a hashchange Event"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - xss
  - dom-xss
draft: false
---

> [!summary]
> **Executive Summary:** The home page uses jQuery's `$()` selector to auto-scroll to a blog post whose title is taken from `location.hash`. jQuery's selector function can interpret a string starting with `<` as an HTML fragment to construct rather than as a CSS selector to query — so a hash value crafted to look like an HTML tag gets parsed and inserted as real markup. The vulnerability can't be triggered just by loading a crafted URL, because the same hash value present on initial page load is also the value jQuery scrolls to without re-parsing; it only fires on a `hashchange` event *after* the page has already loaded, which meant this lab had to be solved by hosting a working exploit on PortSwigger's exploit server and delivering it to a simulated victim rather than just crafting a one-shot URL for myself. Overall risk: **High** (a genuine, deliverable client-side attack chain, not just a theoretical sink).

Lab: PortSwigger Web Security Academy, *DOM XSS in jQuery selector sink using a `hashchange` event* (Apprentice).

## Reconnaissance & Enumeration

- The lab description identifies the source/sink pair precisely: jQuery's `$()` selector auto-scrolls to a given post on the home page, with the post title taken from `location.hash`.
- Crucially, the description also signals that solving requires *delivering* an exploit to a victim, rather than just demonstrating `alert()` against my own browser directly — the vulnerability needs a `hashchange` event to fire after the page has already finished loading.

![[xss6-1-lab-description.png]]

*Lab description: "DOM XSS in jQuery selector sink using a `hashchange` event" — the home page's jQuery `$()` call uses `location.hash` to auto-scroll to a post.*

## Exploitation

1. **Understand why a direct URL doesn't work.** On normal page load, jQuery reads whatever is already in `location.hash` and scrolls to it once — but by the time an attacker-controlled page could inspect or react to that value, the vulnerable selector call has typically already run with the initial hash. To trigger the sink a second time, after the page has fully loaded, the hash needs to *change* — firing a `hashchange` event — which a simple malicious link alone can't reliably do against a fresh page load.

2. **Build a self-triggering exploit using an iframe.** The exploit server lets me host arbitrary HTML and deliver it to the lab's simulated victim. I crafted an `<iframe>` whose `src` is the target site's own home page (with an empty `#` hash), and whose `onload` handler appends a crafted HTML fragment to its own `src` — which changes the hash *after* the iframe has already loaded, firing `hashchange` inside it:

   ```html
   <iframe src="https://YOUR-LAB-ID.web-security-academy.net/#" onload="this.src+='<img src=x onerror=print()>'"></iframe>
   ```

   The appended fragment `<img src=x onerror=print()>` is not a valid CSS selector, so jQuery's selector function falls back to treating it as HTML to construct — inserting a real `<img>` element with a deliberately broken `src`, whose `onerror` handler calls `print()`, satisfying the lab's objective.

![[xss6-2-exploit-server.png]]

*PortSwigger's exploit server: used to host and deliver the crafted HTML to the lab's simulated victim, since the exploit depends on a `hashchange` event firing after initial page load.*

3. **Store the payload in the exploit server's response body:**

![[xss6-3-iframe-payload-body.png]]

*Exploit server "Body" field: the iframe payload that loads the target home page, then appends `<img src=x onerror=print()>` to its own `src` on load — triggering a `hashchange` event against the already-loaded page.*

4. **Verify against my own browser, then deliver to the victim.** Clicking "View exploit" first confirmed the `print()` dialog fired correctly against my own session. Once confirmed, clicking "Deliver exploit to victim" sent the same page to the lab's simulated victim, whose browser ran the same `hashchange`-triggered chain and solved the lab.

![[xss6-4-lab-solved.png]]

*After delivering the exploit to the victim: the lab is marked `Solved`, back on the exploit server's "Craft a response" page.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| DOM-based XSS via `location.hash` → jQuery `$()` selector | jQuery's selector function treats a string starting with `<` as HTML to construct, rather than exclusively as a CSS selector, and the application passes untrusted hash data directly into it | Use `$(document.getElementById(id))` or an equivalent API that cannot be coerced into parsing HTML, instead of passing raw, attacker-controlled strings into jQuery's general-purpose `$()` selector |
| Payload fires on `hashchange`, not just initial load | The vulnerable selector call runs again whenever the hash changes post-load, which an attacker can trigger from within a page they control (e.g. an iframe modifying its own `src`) | Treat every event handler that re-reads `location.hash` (not just the initial page-load code path) as a potential re-entry point for the same sink, and validate/sanitise on every invocation, not only once at load |
| Exploit required attacker-controlled hosting (exploit server) to deliver, but was still fully attacker-controlled end to end | The victim needed to visit an attacker page containing the iframe; no interaction with the vulnerable site's own forms or inputs was required | Does not reduce severity: a realistic attacker delivers such a page via phishing, malvertising, or a compromised third-party site exactly as the exploit server simulates — "requires visiting an attacker-controlled page" is the normal delivery model for DOM XSS, not a mitigating factor |
| Vulnerability invisible to server-side inspection | The entire source/sink/trigger chain (`location.hash`, jQuery selector, `hashchange` listener) executes in client-side JavaScript on every visitor's browser | As with the other DOM-XSS labs in this series, this requires client-side code review of every jQuery `$()` call, `location.hash` read, and `hashchange`/`popstate` listener — a server-side WAF or log review will never see this |

## Lessons Learned

- This lab is a meaningfully harder variant of the `location.search`-based DOM-XSS labs earlier in this series: the sink can't be triggered by simply loading a crafted URL, because the vulnerable code only re-runs on a `hashchange` event *after* the page has already loaded once. Recognising that distinction was the key step — without it, a direct URL payload would have looked like it "didn't work" for the wrong reason.
- Using an iframe that modifies its own `src` after `onload` is a reusable technique whenever a sink needs to be triggered post-load rather than on initial render: the `onload` handler gives a reliable, attacker-controlled moment to fire the second event.
- jQuery's `$()` selector silently switching from "find an element" to "construct this HTML" based solely on whether the string starts with `<` is a classic, well-documented jQuery gotcha — any application passing user-controlled strings into `$()` is a candidate for this exact bug class, independent of whatever specific source (`location.hash`, `location.search`, a cookie, etc.) supplies the string.
- Verifying against my own browser ("View exploit") before using "Deliver exploit to victim" is good practice generally: it confirms the payload actually works before spending the one delivery attempt the lab typically allows against the simulated victim.
- Related notes: [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|Cross-Site Scripting - Reflected XSS into HTML Context]], [[2 - Cross-Site Scripting - Stored XSS into HTML Context|Cross-Site Scripting - Stored XSS into HTML Context]], [[3 - Cross-Site Scripting - DOM XSS in document.write Sink|Cross-Site Scripting - DOM XSS in document.write Sink]], [[4 - Cross-Site Scripting - DOM XSS in innerHTML Sink|Cross-Site Scripting - DOM XSS in innerHTML Sink]], [[5 - Cross-Site Scripting - DOM XSS in jQuery Anchor href Attribute Sink|Cross-Site Scripting - DOM XSS in jQuery Anchor href Attribute Sink]].

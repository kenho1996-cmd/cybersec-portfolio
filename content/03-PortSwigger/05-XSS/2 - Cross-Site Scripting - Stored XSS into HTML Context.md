---
title: "[PortSwigger] Stored XSS into HTML Context with Nothing Encoded"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - xss
  - stored-xss
draft: false
---

> [!summary]
> **Executive Summary:** The blog's comment functionality stores user-submitted comments and renders them back into the page with no output encoding, when *any other visitor* later views the blog post. Submitting a `<script>` tag as a comment body persists it server-side, so the payload executes in the browser of every subsequent visitor to that post — no crafted link or social engineering required. Overall risk: **Critical** (stored XSS is more severe than reflected XSS: a single successful post compromises every visitor to the page, persistently, until the comment is removed).

Lab: PortSwigger Web Security Academy, *Stored XSS into HTML context with nothing encoded* (Apprentice).

## Reconnaissance & Enumeration

- The lab is the same "We Like To Blog" application as the reflected-XSS lab, but the injection point here is the comment form on an individual blog post rather than the search box.
- The lab description makes the storage aspect explicit: solving it requires a comment that calls `alert` *when the blog post is viewed* — i.e. the payload must persist and fire on a later page load, not just on submission.

![[xss2-1-lab-description.png]]

*Lab description: "Stored XSS into HTML context with nothing encoded" — the comment functionality on blog posts is vulnerable.*

## Exploitation

1. **Locate the injection point.** From the blog home page, opened a post ("Don't Believe Everything You Read") to reach its comment section.

![[xss2-2-blog-post-listing.png]]

*Blog home page listing posts — navigated into a post to reach its comment form.*

2. **Submit a `<script>` payload as the comment body**, alongside throwaway values for the other required fields:

   ```html
   <script>alert(1)</script>
   ```

   Unlike the reflected-XSS lab, this request doesn't execute anything immediately — the comment is only *stored* at this point. The payload will execute the next time anyone (including the lab's own solved-check) loads the post and the comment list is rendered.

![[xss2-3-comment-payload-submitted.png]]

*Comment form: payload `<script>alert(1)</script>` entered as the comment body, with `Name`, `Email` and `Website` filled with placeholder values, before clicking `Post Comment`.*

3. **Confirm storage and execution.** After submission, the application returns a confirmation page. Because the lab automatically reloads the blog post to check for the `alert()` call, the stored comment is rendered — unencoded — as soon as that reload happens, firing the alert and marking the lab `Solved` without any further action from me.

![[xss2-4-comment-confirmation-lab-solved.png]]

*"Thank you for your comment!" confirmation page, with the lab already marked `Solved` — the stored comment executed on its next render.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Stored XSS in the blog comment functionality | Comment body is persisted and later rendered into the page's HTML with no output encoding | HTML-encode all stored user content at render time, not just at submission time — every future read of the stored value is a fresh injection sink |
| A single malicious comment affects every subsequent visitor | No distinction in trust between "data the server stored" and "data safe to render as HTML" | Treat all persisted user-generated content as untrusted at the point of output, regardless of how long ago or by whom it was submitted |
| No moderation or sanitisation on comment submission | Comments are accepted and stored verbatim, including raw HTML/script tags | Sanitise or strip disallowed HTML on input (e.g. an allowlist-based HTML sanitiser) in addition to encoding on output — defense in depth, not either/or |
| No Content-Security-Policy restricting inline scripts | Nothing prevents an injected `<script>` tag from executing even if other defenses fail | Deploy a CSP that disallows inline script execution as a secondary mitigation layer |

## Lessons Learned

- Stored XSS is strictly more dangerous than the reflected variant from [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|the previous lab]]: there's no need to trick a victim into clicking a crafted link — the payload sits on the page for anyone who visits it, including the attacker never needing to interact with the victim again after the initial post.
- The "nothing encoded" sink is identical in both labs (search term vs. comment body) — the only real difference is *when* the unencoded value gets rendered: immediately for reflected, on every future page load for stored. That timing difference is what makes stored XSS the higher-severity finding even though the underlying flaw (missing output encoding) is the same.
- Confirmation here didn't require manually reloading the page and watching for the alert — PortSwigger's lab-solved check does that reload internally, which is a useful reminder that a stored payload's blast radius includes automated crawlers/bots as much as human visitors.
- Related notes: [[1 - Cross-Site Scripting - Reflected XSS into HTML Context|Cross-Site Scripting - Reflected XSS into HTML Context]].

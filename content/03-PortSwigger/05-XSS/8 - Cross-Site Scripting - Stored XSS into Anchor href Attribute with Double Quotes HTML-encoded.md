---
title: "[PortSwigger] Stored XSS into Anchor href Attribute with Double Quotes HTML-encoded"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - xss
  - stored-xss
  - filter-bypass
draft: false
---

> [!summary]
> **Executive Summary:** The blog comment form's `Website` field is stored and later used, verbatim, as the `href` attribute of a link on the comment author's name — clicking the name visits whatever URL was submitted as the website. Double quotes are HTML-encoded on output, which would normally stop an attacker from closing the `href` attribute early and adding a new one (the technique used in [[7 - Cross-Site Scripting - Reflected XSS into Attribute with Angle Brackets HTML-encoded|Lab 7]]). That defense is irrelevant here, though, because the exploit doesn't need to break out of the attribute at all — the entire field value becomes the `href`, so supplying a `javascript:` URL as the "website" is sufficient on its own. Overall risk: **Critical** (stored XSS — persists for every visitor who views the comment and clicks the author's name, combined with a trivially bypassed encoding control).

Lab: PortSwigger Web Security Academy, *Stored XSS into anchor `href` attribute with double quotes HTML-encoded* (Apprentice).

## Reconnaissance & Enumeration

- Same comment-form injection point as [[2 - Cross-Site Scripting - Stored XSS into HTML Context|the earlier stored-XSS lab]], but this time the lab names the specific sink: the comment author's `Website` field value is placed into an anchor's `href` attribute, and double quotes are HTML-encoded in that output.

![[xss8-1-lab-description.png]]

*Lab description: "Stored XSS into anchor `href` attribute with double quotes HTML-encoded" — the `Website` field becomes the `href` of a link on the comment author's name, calling `alert` when that name is clicked.*

- Submitted a baseline comment with placeholder values (`aa`, `aa@aa.com`, `aa123` for the Website field) to see the form's normal behaviour before touching the payload.

![[xss8-2-comment-baseline.png]]

*Baseline comment submitted with placeholder values, including `aa123` in the `Website` field, to confirm the form's expected shape before injecting anything.*

- Intercepted the resulting `POST /post/comment` request in Burp Proxy to confirm exactly how the comment fields are sent.

![[xss8-3-burp-intercept-baseline.png]]

*Burp Proxy: intercepted baseline `POST /post/comment` request confirming the comment fields, including `website`, are submitted as standard form parameters.*

## Exploitation

1. **Recognise that quote-encoding doesn't matter here.** Unlike Lab 7, where the search term lands *inside* an existing attribute's value (requiring a `"` to break out), this field's entire submitted value *is* the `href` attribute's value. There's no need to inject a quote, close anything early, or add a second attribute — whatever URL scheme is submitted is used as-is.

2. **Submit a `javascript:` URL as the website**, exactly the same technique as [[5 - Cross-Site Scripting - DOM XSS in jQuery Anchor href Attribute Sink|the jQuery anchor `href` lab]], but stored this time rather than reflected once:

   ```
   javascript:alert(1)
   ```

![[xss8-4-payload-website-field.png]]

*`Website` field set to `javascript:alert(1)`, with placeholder values in the other required fields, before clicking `Post Comment`.*

3. **Submit and confirm storage.** After submission, the comment is stored with the malicious `href`. Because the lab's automated solve-check loads the post and clicks the stored comment author's name, the `javascript:` URL executes without any further action from me, and the lab is marked `Solved`.

![[xss8-5-lab-solved.png]]

*"Thank you for your comment!" confirmation page, with the lab marked `Solved` — the stored `javascript:` href executed when the comment author's name was clicked.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Stored XSS via a `javascript:` URL in the `Website` field's `href` | No restriction on the URL scheme accepted into a field that is later used as an `href` attribute | Validate that user-supplied URLs use an allowed scheme (`http`/`https` only, or a relative path) before storing or rendering them as a link target — reject `javascript:`, `data:`, and other script-capable schemes outright |
| Double-quote encoding gave no protection against this specific payload | The encoding defends against attribute-breakout injection, but this exploit never needed to break out of the attribute — the whole field value *is* the attribute value | Recognise that output encoding and input validation solve different problems: encoding prevents breaking out of a context, but does nothing to stop a value that is "legitimately" placed in that context from itself being dangerous (a `javascript:` URL is syntactically valid in an `href`) |
| Stored payload affects every visitor who clicks the comment author's name | Persisted, attacker-controlled data is rendered into a clickable link with no revalidation at render time | Treat the stored value as untrusted at every render, not just at submission — validate URL scheme at output time as well as (or instead of) at input time |
| No comment moderation or link preview before stored content is served to other visitors | Comments are published immediately and automatically | Consider a moderation queue, or at minimum automated scanning of submitted links for disallowed schemes, before stored user content is rendered to other visitors |

## Lessons Learned

- This lab is best understood side-by-side with [[7 - Cross-Site Scripting - Reflected XSS into Attribute with Angle Brackets HTML-encoded|Lab 7]]: both labs encode a character that would matter for an *attribute-breakout* attack, and both are solved by *not needing to break out of the attribute at all*. Lab 7 added a new attribute to an existing tag; this lab supplied a dangerous value for an attribute the application was always going to render as-is. Recognising which technique applies depends entirely on whether the user-controlled value lands *inside* an existing attribute's quotes or *becomes* the whole attribute value.
- This is the stored counterpart to [[5 - Cross-Site Scripting - DOM XSS in jQuery Anchor href Attribute Sink|the `javascript:` href lab]] — same payload shape, but the persistence (comment stored server-side, versus a URL an attacker has to get a victim to click) changes both the severity and the delivery model: here, every future visitor who clicks the comment author's name is affected, with the attacker only needing to post once.
- `javascript:` URLs keep reappearing across this lab series precisely because they require no HTML injection, no attribute breakout, and no event handler — they are a complete, self-contained exploit whenever an application places user-controlled data directly into an `href` (or similarly URL-bearing) attribute without scheme validation.
- Related notes: [[2 - Cross-Site Scripting - Stored XSS into HTML Context|Cross-Site Scripting - Stored XSS into HTML Context]], [[5 - Cross-Site Scripting - DOM XSS in jQuery Anchor href Attribute Sink|Cross-Site Scripting - DOM XSS in jQuery Anchor href Attribute Sink]], [[7 - Cross-Site Scripting - Reflected XSS into Attribute with Angle Brackets HTML-encoded|Cross-Site Scripting - Reflected XSS into Attribute with Angle Brackets HTML-encoded]].

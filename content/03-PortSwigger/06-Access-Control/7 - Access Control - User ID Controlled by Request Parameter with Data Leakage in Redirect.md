---
title: "[PortSwigger] Access Control - User ID Controlled by Request Parameter with Data Leakage in Redirect"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - idor
draft: false
---

> [!summary]
> **Executive Summary:** Another variant of the same account-page IDOR seen in [[5 - Access Control - User ID Controlled by Request Parameter|Lab 5]] and [[6 - Access Control - User ID Controlled by Request Parameter with Unpredictable User IDs|Lab 6]] — except this time the application appears to have added a fix: requesting another user's `id` now returns a redirect rather than their account page. That fix is incomplete, though. The redirect response's *body* still contains the full, unredirected account page — including the target user's API key — because the server only changed where the browser is sent, not what data the response actually carries. A normal browser never notices (it just follows the redirect), but intercepting the raw HTTP response in Burp Repeater exposes the leaked body in full. Overall risk: **Critical** (same impact as the other IDOR labs; a half-fix that changes the status code without changing the response body is not a fix at all).

Lab: PortSwigger Web Security Academy, *User ID controlled by request parameter with data leakage in redirect* (Apprentice). Provided credentials: `wiener:peter`.

## Reconnaissance & Enumeration

- The lab description confirms this is specifically about sensitive information leaking in the **body of a redirect response** — a hint that the account page's `id` parameter is still exploitable, just not in the way a browser displays it.

![[ac7-1-lab-description.png]]

*Lab description: "User ID controlled by request parameter with data leakage in redirect" — obtain carlos's API key via data leaked in a redirect response body, logging in first as `wiener:peter`.*

- Logged in as `wiener` and confirmed the baseline account page at `/my-account?id=wiener`, showing `wiener`'s own username and API key (highlighted).

![[ac7-2-own-account-baseline.png]]

*`wiener`'s own account page, confirming the same `id`-keyed endpoint as the earlier IDOR labs — `wiener`'s own API key highlighted.*

## Exploitation

1. **Send the account-page request to Burp Repeater and change `id` to `carlos`.** In a normal browser, loading `/my-account?id=carlos` now redirects away (the client-visible page no longer shows carlos's data) — this is the application's attempt to fix the IDOR from Lab 5.

2. **Inspect the raw response in Repeater instead of letting the browser follow the redirect.** The rendered response body — the one the server actually sent back, before any redirect is followed — still contains carlos's full account page: `Your username is: carlos` and `Your API Key is: ...`, fully rendered underneath the `Submit solution` controls. The server generated the real account-page content for `carlos` first, and only *then* wrapped it in a redirect, instead of refusing the request outright.

![[ac7-3-burp-repeater-id-carlos.png]]

*Burp Repeater: request `GET /my-account?id=carlos` (highlighted), with the rendered response body underneath still disclosing `carlos`'s username and API key (both highlighted) — despite the redirect, the leaked data is already present in the body.*

3. **Retrieve carlos's API key from the leaked response body and submit it as the lab's solution** — no need to ever actually follow the redirect or load the page as carlos in a browser; the data was already fully present in the intercepted response.

![[ac7-4-submit-solution-dialog.png]]

*"Submit solution" dialog with carlos's API key (highlighted), extracted directly from the redirect response's body in Burp Repeater.*

4. **Confirm the lab is solved.**

![[ac7-5-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner (highlighted).*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Sensitive data (another user's API key) disclosed in a redirect response body | The server builds the full account-page response for the requested `id` first, and only adds a redirect header/status afterward — the authorization check (if any) controls where the browser is sent, not what the response body contains | Perform the authorization check *before* any account data is rendered or serialized into the response at all; a denied request should return no body containing the other user's data, redirect or not |
| False sense of security from a redirect "fix" | The development team evidently believed returning a redirect was sufficient to stop the IDOR, without checking what the response body itself contained | Any access-control fix must be verified against the raw HTTP response (e.g. via a proxy), not just against what a browser visibly renders — browsers silently discard/ignore bodies on redirect responses, which can hide a real leak during casual testing |
| Underlying IDOR unchanged from Lab 5/Lab 6 | The `id` parameter is still attacker-controlled with no server-side ownership check against the authenticated session | As in the earlier labs: derive "whose data to return" solely from the authenticated session, never from a client-supplied parameter, at every point data is serialized into a response |

## Lessons Learned

- A redirect is not an access-control decision — it's just a response status and a `Location` header. If the response body is still built from the requested (unauthorized) resource before that redirect is applied, the data has already leaked, status code notwithstanding.
- Always inspect the *raw* HTTP response via a proxy when testing a suspected access-control fix, not just the browser's rendered behavior — a browser following a redirect will never show you a leaked body that a proxy intercept reveals immediately.
- This is the third variant of the same account-page IDOR in this series ([[5 - Access Control - User ID Controlled by Request Parameter|Lab 5]]: plain IDOR, [[6 - Access Control - User ID Controlled by Request Parameter with Unpredictable User IDs|Lab 6]]: GUID-based IDOR with ID disclosure, this lab: IDOR "fixed" with a redirect that still leaks the body) — all three share the identical root cause and identical remediation: check the authenticated session, not the request parameter.

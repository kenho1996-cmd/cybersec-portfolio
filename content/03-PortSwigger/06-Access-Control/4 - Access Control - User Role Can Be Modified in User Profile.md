---
title: "[PortSwigger] Access Control - User Role Can Be Modified in User Profile"
date: 2026-12-13
tags:
  - writeup
  - portswigger
  - access-control
  - broken-access-control
  - mass-assignment
draft: false
---

> [!summary]
> **Executive Summary:** The account page's "update email" feature sends a JSON request and receives back a JSON response that includes fields the client never submitted — most notably `apikey` and `roleid`. The server apparently builds the response from the user's full, updated profile object and returns all of it, which both discloses the existence of a `roleid` field and implicitly reveals that the endpoint deserializes the request body into (or near) that same profile object. Adding `"roleid":2` to the *request* body — a field the legitimate client-side form never offers — is accepted and silently promotes the account to administrator, which is confirmed by both the response body and by a new `Admin panel` link appearing in the navigation. Overall risk: **Critical** (a textbook mass-assignment vulnerability: unauthenticated-for-this-purpose, direct self-service privilege escalation to full administrator).

Lab: PortSwigger Web Security Academy, *User role can be modified in user profile* (Apprentice). Admin panel at `/admin`, restricted to users with `roleid` of 2. Provided credentials: `wiener:peter`.

## Reconnaissance & Enumeration

- The lab description is explicit about the authorization model: `/admin` is only accessible to logged-in users with a `roleid` of `2` — naming the exact field the exploit needs to control.

![[ac4-1-lab-description.png]]

*Lab description: "User role can be modified in user profile" — `/admin` is restricted to users with `roleid` of 2; solve by deleting `carlos`, logging in first as `wiener:peter`.*

- Logged in as `wiener` and used the account page's "Update email" feature with a throwaway value, to observe the request/response shape of a normal, legitimate action.

![[ac4-2-update-email-baseline.png]]

*"My Account" page: submitting `123@123.com` via the `Email` field (highlighted) and `Update email` — the baseline, legitimate use of the feature.*

- Intercepted the resulting `POST /my-account/change-email` request in Burp Proxy to confirm its shape before inspecting the response in more detail.

![[ac4-3-burp-intercept-change-email.png]]

*Burp Proxy: intercepted `POST /my-account/change-email` request (table row highlighted), carrying only `{"email":"123@123.com"}` as its JSON body.*

- Sent the same request through Burp Repeater and examined the **response** closely: despite the request only containing an `email` field, the JSON response discloses `username`, `email`, `apikey`, **and `roleid`: `1`** — fields the client never submitted, confirming the server serializes (and discloses) far more of the account object than the request needed.

![[ac4-4-response-roleid-disclosed.png]]

*Burp Repeater response: the server echoes back `"roleid":1` (highlighted) — a field never submitted in the request, confirming its existence and current value on this low-privilege account.*

## Exploitation

1. **Add the disclosed field to the request body.** Since the response revealed a `roleid` field the request never set, I added it directly to the outgoing JSON body — `"roleid":2` — alongside the existing `email` field, on the hypothesis that the endpoint deserializes the entire request body into the user's profile object without restricting which fields can be set (a classic mass-assignment flaw).

2. **Resend via Burp Repeater and confirm the escalation.** The response now reflects `"roleid":2` — confirming the server accepted a client-supplied value for a field that should only ever be set by server-side, administrator-only logic, not by the account-holder themselves.

![[ac4-5-forged-roleid-request.png]]

*Burp Repeater: request body `{"email":"aa@aa.com","roleid":2}` (highlighted) — adding the undisclosed-but-discovered `roleid` field — with the response confirming `"roleid":2` (highlighted) was accepted.*

3. **Confirm the escalation took effect across the application, not just in the API response.** Reloading "My Account" now shows a new `Admin panel` link in the top navigation — a UI element only shown to users the server now considers administrators.

![[ac4-6-admin-panel-link-appears.png]]

*"My Account" page after the forged `roleid` update: a new `Admin panel` link (highlighted) now appears in the navigation, confirming the account's role was genuinely elevated server-side.*

4. **Access the admin panel and delete `carlos`.** With `roleid: 2` now attached to the session, `/admin` is fully accessible, listing both users with `Delete` actions.

![[ac4-7-admin-panel-users.png]]

*`/admin`, now reachable with the forged `roleid`: the `Users` list, with `carlos` (highlighted) targeted for deletion.*

5. **Confirm the lab is solved.**

![[ac4-8-lab-solved.png]]

*Lab marked `Solved` with the "Congratulations, you solved the lab!" banner (both highlighted) — `carlos` deleted after self-escalating to `roleid: 2` via the email-update endpoint.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Self-service privilege escalation via an unvalidated extra JSON field (`roleid`) | The `/my-account/change-email` endpoint deserializes the entire request body into the user's profile object (or a structure close to it) without an allowlist restricting which fields the client is permitted to set — a classic **mass assignment** vulnerability | Explicitly allowlist which fields a given endpoint may update (e.g. only `email`) and ignore or reject any other field present in the request body, regardless of what the underlying data model contains |
| Sensitive fields (`roleid`, `apikey`) disclosed in a response to an unrelated request | The endpoint returns the full account/profile object in its response, rather than only the fields relevant to the action performed (updating an email address) | Return only the minimal data needed to confirm the specific action succeeded; never echo back sensitive or authorization-relevant fields (role, API keys, internal IDs) from an endpoint that has no legitimate reason to disclose them |
| No server-side authorization check gating who may set `roleid` | Whatever code handles the request body appears to treat `roleid` the same as any other updatable profile field, with no explicit restriction that only an existing administrator (or no one, via this endpoint) may change it | Any field that encodes a privilege or permission level must be fully excluded from user-writable request paths; changing it should require a dedicated, separately-authorized administrative action, if it should ever be changeable via the application at all |

## Lessons Learned

- This lab is a clean example of **mass assignment**: the vulnerability wasn't a missing authorization check on `/admin` itself (which correctly gated on `roleid`) — it was that an *unrelated, seemingly low-risk* endpoint (updating an email address) could be abused to set a field it was never designed to expose to the client at all.
- The disclosure came from the **response**, not the request: carefully reading what a normal, legitimate action's response contains — not just what the request sends — is what revealed the `roleid` field's existence and name in the first place. This is a reusable habit distinct from the cookie-tampering approach in [[3 - Access Control - User Role Controlled by Request Parameter|Lab 3]]: there, the forgeable value was already visible in a cookie; here, it had to be *discovered* by reading an API response closely.
- Any JSON (or form-encoded) API that accepts a request body and deserializes it into a broader internal object is a mass-assignment candidate — the fix is never to trust the deserializer's default behaviour, but to explicitly allowlist what a given endpoint is permitted to change.
- Related notes: [[1 - Access Control - Unprotected Admin Functionality|Access Control - Unprotected Admin Functionality]], [[2 - Access Control - Unprotected Admin Functionality with Unpredictable URL|Access Control - Unprotected Admin Functionality with Unpredictable URL]], [[3 - Access Control - User Role Controlled by Request Parameter|Access Control - User Role Controlled by Request Parameter]].

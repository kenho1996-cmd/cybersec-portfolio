---
title: "[PortSwigger] Authentication - Broken Brute-Force Protection, Multiple Credentials per Request"
date: 2026-12-14
tags:
  - writeup
  - portswigger
  - authentication
  - brute-force
  - broken-access-control
draft: false
---

> [!summary]
> **Executive Summary:** The login endpoint accepts credentials as a JSON body, and its brute-force protection logic treats each *request* as a single login attempt regardless of how many candidate passwords that request actually contains. Submitting a single request whose `password` field is a JSON array of every candidate password — instead of a single string — evaluates all of them in one shot, bypassing both account lockout and any per-attempt rate limiting, and still returns a `302 Found` success response the moment any array element matches. Overall risk: **Critical** (brute-force protection entirely bypassed via a single request, enabling full account takeover with no rate limiting or lockout triggered at all).

Lab: PortSwigger Web Security Academy, *Broken brute-force protection, multiple credentials per request* (Expert). The victim's username (`carlos`) is known; the goal is to brute-force his password using the lab's candidate password wordlist, despite the lab's brute-force protections.

## Reconnaissance & Enumeration

- The lab description confirms the target: brute-force Carlos's password from the provided candidate wordlist, then access his account page.

![[auth5-1-lab-description.png]]

*Lab description, with the victim's username and the candidate passwords wordlist link highlighted.*

- Investigated the login page with Burp running and submitted a normal login attempt. Unlike the form-encoded `username=...&password=...` bodies seen in earlier labs (e.g. [[1 - Authentication - Username Enumeration via Different Responses|Authentication - Username Enumeration via Different Responses]]), this login endpoint's `POST /login` request submits credentials as a **JSON object**: `{"username":"...","password":"..."}`. Sent the captured request to Burp Repeater.

## Exploitation

1. In Burp Repeater, replaced the single string value of the `password` field with a JSON **array** containing every candidate password from the wordlist, while leaving `username` as the plain string `"carlos"`:

```json
{
    "username":"carlos",
    "password":[
        "123456",
        "password",
        "12345678",
        "qwerty",
        "123456789",
        "12345",
        "1234",
        "111111",
        "1234567",
        "dragon",
        "123123",
        ...
    ]
}
```

![[auth5-2-repeater-json-array-password.png]]

*The tampered request body (highlighted): `username` stays a single string, but `password` is replaced with a JSON array holding the entire candidate password wordlist in one request.*

2. Sent the request. The brute-force protection logic appears to count this as a *single* login attempt — regardless of how many password values the array actually contains — so no lockout or rate limit is triggered. The server evaluates the array and, since one of its elements is the correct password, the response is `302 Found` with `Location: /my-account?id=carlos`, confirming a successful authenticated login.

![[auth5-3-repeater-302-found.png]]

*The response to the array-based request (highlighted): `302 Found` with a `Location` header pointing to Carlos's account page — a single request fully authenticated the correct password out of the entire wordlist.*

3. Since Repeater doesn't carry a browser's cookie jar, the session cookie issued in that response needs to be loaded in an actual browser to use it. Right-clicked the response and selected **"Open response in browser"**, which generates a one-time URL that replays the response (and its `Set-Cookie` header) through the browser.

![[auth5-4-open-response-in-browser.png]]

*Burp Repeater's response-pane context menu (highlighted): "Open response in browser" generates a URL that loads the authenticated response directly in the browser, carrying over the session cookie.*

4. Loading that URL logged the browser in as Carlos. Navigating to "My account" confirmed access to his account page, solving the lab.

![[auth5-5-lab-solved.png]]

*Lab marked `Solved` (highlighted); account page confirms the session belongs to `carlos`.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Brute-force protection bypassed via multiple credentials per request | The server's rate-limiting/lockout logic counts HTTP requests, not individual credential-verification attempts — so a single request containing an array of N passwords is checked N times internally but counted as one attempt externally | Count every individual credential check against the lockout/rate-limit threshold, not just the number of HTTP requests received; reject or flatten array-typed values in fields expected to be a single scalar |
| Backend accepts an array where a single string is expected | The password-verification logic iterates over the `password` field without first validating that it is a single string value | Strictly validate the JSON schema of authentication requests server-side — reject any request where `username` or `password` is not exactly the expected scalar type before any credential-checking logic runs |
| No secondary defense (MFA, CAPTCHA, IP-based throttling) | Password-only authentication with no additional verification layer means a single logic flaw in rate-limiting is sufficient for full compromise | Defense in depth: require multi-factor authentication for sensitive accounts, and add independent IP-based or device-based throttling that isn't solely reliant on the request-counting logic above |

## Lessons Learned

- Brute-force protections are often built on an implicit assumption — "one request equals one guess" — that a JSON-based login endpoint silently breaks the moment it allows a field to carry an array instead of a scalar.
- Always test how an authentication endpoint's input parser behaves with unexpected types (arrays, objects, nulls) in place of an expected string, not just unexpected *values* — a logic flaw like this one is invisible if you only ever vary the value and never the type.
- Conceptually close to [[4 - Authentication - Username Enumeration via Subtly Different Responses|Authentication - Username Enumeration via Subtly Different Responses]] and [[1 - Authentication - Username Enumeration via Different Responses|Authentication - Username Enumeration via Different Responses]]: all three labs target the login endpoint's brute-force posture, but this one shows that even when enumeration is impossible, a parser-level logic flaw can make the entire protection scheme worthless in a single request.

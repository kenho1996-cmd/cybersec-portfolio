---
title: "[PortSwigger] Authentication - Username Enumeration via Subtly Different Responses"
date: 2026-12-14
tags:
  - writeup
  - portswigger
  - authentication
  - username-enumeration
  - brute-force
draft: false
---

> [!summary]
> **Executive Summary:** The login endpoint returns what looks like an identical `Invalid username or password.` error for every failed attempt, but a single response out of hundreds carries a subtle, byte-for-byte difference in that error message — a missing trailing full stop — which reveals a valid username without ever needing a timing side-channel or a status-code difference. Automating detection with Burp Intruder's Grep - Match feature (flagging responses containing the exact, period-terminated string) turns an invisible-to-the-eye discrepancy into a one-column sort. Once the username is confirmed, a straightforward password brute-force (distinguished by a `302 Found` response) completes the takeover. Overall risk: **High** (full account takeover via wordlist attacks, enabled by an inconsistency most manual testers would miss by eye alone).

Lab: PortSwigger Web Security Academy, *Username enumeration via subtly different responses* (Practitioner). No valid credentials are known in advance; the lab provides candidate username and password wordlists and states the account's values can be found within them.

## Reconnaissance & Enumeration

- The lab description confirms the account's username and password are both predictable and drawn from the lab's own candidate wordlists.

![[auth4-1-lab-description.png]]

*Lab description, with the candidate username and password wordlist links highlighted — both are provided directly by the lab.*

- With Burp running, submitted an invalid username/password pair on the login form to capture a baseline request.

![[auth4-2-baseline-invalid-login.png]]

*Baseline login attempt (highlighted): an arbitrary invalid username and password, used to capture the request structure before automating the attack.*

- In Burp Proxy's HTTP history, located the captured `POST /login` request and sent it to Intruder.

![[auth4-3-proxy-history-post-login.png]]

*The captured `POST /login` request (highlighted) in Proxy > HTTP history, sent to Intruder to begin the username enumeration attack.*

## Exploitation

### Stage 1 — Enumerating the valid username

1. In Intruder's Positions tab, the `username` parameter was automatically marked as the sole payload position for a Sniper attack: `username=§placeholder§&password=invalid`.
2. Loaded the candidate usernames wordlist as a Simple list payload.
3. Rather than relying on response length or timing (as in [[1 - Authentication - Username Enumeration via Different Responses|Authentication - Username Enumeration via Different Responses]]), this lab's responses are near-identical in length and timing across every candidate. Instead, configured a **Grep - Match** rule under Settings: pasted the exact text of the visible error message, `Invalid username or password.` (including its trailing period), as the expression to flag in each response.

![[auth4-4-grep-match-configuration.png]]

*Grep - Match configuration (highlighted): the exact error string `Invalid username or password.` is added as a flagging expression before starting the attack — this adds a column to the results table marking which responses contain that precise string.*

4. Started the attack and sorted the results by the new **"Invalid username or password."** flag column. Every row received a `1` in that column (confirming the string was present) — except for request `56`, payload `alpha`, which has no flag at all.

![[auth4-5-username-attack-alpha-anomaly.png]]

*Sorted attack results (highlighted): row 56, username candidate `alpha`, is the only response with no match for the exact flagged string — every other candidate's response contains it verbatim.*

5. Inspecting that response directly in the Render view confirms why: the displayed error text is `Invalid username or password` — missing the trailing full stop that every other candidate's response includes. The visual difference is invisible to the eye in a rendered page (trailing punctuation doesn't change layout), but it's a byte-for-byte deviation the Grep - Match rule caught instantly.

![[auth4-6-response-missing-period.png]]

*Response rendering for the `alpha` candidate (highlighted): the error text is missing its trailing period — the one subtle tell that `alpha` is a valid, existing username.*

### Stage 2 — Brute-forcing the password

6. Returned to Intruder, fixed the username to the confirmed value and marked the `password` parameter as the new payload position: `username=alpha&password=§placeholder§`.

![[auth4-7-password-attack-payload.png]]

*Payload position reconfigured (highlighted) to attack the `password` parameter with the confirmed username fixed in place.*

7. Loaded the candidate passwords wordlist and started the attack. One request stands out immediately by its `Status code` (`302 Found`, versus `200` for every failed attempt) and markedly shorter response length — the `302` response's `Location` header points to `/my-account?id=alpha`, confirming a successful login.

![[auth4-8-password-attack-302-found.png]]

*Password attack results (highlighted): the single `302 Found` response, with its `Location: /my-account?id=alpha` header shown in the response pane, identifies the correct password.*

8. Logged in manually with the confirmed username and password.

![[auth4-9-manual-login-alpha.png]]

*Manual login (highlighted) using the enumerated username and the password identified via the status-code differential.*

9. Lab marked solved; account page confirms the session belongs to `alpha`.

![[auth4-10-lab-solved.png]]

*Lab marked `Solved` (highlighted) after logging in as the enumerated user.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Username enumerable via a subtle response discrepancy | A valid username's error path renders a slightly different error string (missing trailing punctuation) than the generic invalid-credentials path, due to the two cases being generated by different code paths that happened to diverge in formatting | Generate the identical error message from a single code path for both "unknown username" and "wrong password" cases — ideally a single shared string constant, never two independently-maintained copies that can drift |
| Byte-for-byte response differences are easy to miss manually but trivial to automate | Humans compare pages visually; tooling compares bytes — any asymmetry that would never be noticed by eye is instantly actionable with Burp's Grep - Match/Extract features | Treat exact response-body equality (not just visual similarity) as a testable security property; diff authentication error responses programmatically in CI against a fixed byte-for-byte baseline |
| Password brute-force distinguishable by status code | No rate limiting or account lockout allowed an unbounded number of password attempts against a known-valid username | Implement account lockout/rate limiting after a small number of failed attempts, and enforce multi-factor authentication for sensitive accounts |

## Lessons Learned

- "The pages look the same" is not the same as "the responses are identical." This lab is a direct reminder that Burp's Grep - Match / Grep - Extract features exist precisely to catch byte-level discrepancies that no amount of careful eyeballing would reveal in a rendered page.
- A trailing period is a trivially small implementation detail, but it's exactly the kind of accidental divergence that happens when generic and specific error paths are built from slightly different code rather than a single shared message.
- This is a closely related sibling to [[1 - Authentication - Username Enumeration via Different Responses|Authentication - Username Enumeration via Different Responses]]: the oracle changes (byte-exact string match here vs. response length there), but the underlying lesson — any asymmetry between the "valid username" and "invalid username" code paths is an enumeration vector — is identical.

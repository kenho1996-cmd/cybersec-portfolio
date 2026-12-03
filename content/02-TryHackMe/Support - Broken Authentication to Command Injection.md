---
title: "[TryHackMe] Support — Broken Authentication to Command Injection"
date: 2026-11-13
tags:
  - writeup
  - tryhackme
  - broken-authentication
  - session-management
  - idor
  - lfi
  - command-injection
draft: false
---

> [!summary]
> **Executive Summary:** A support portal combined five weaknesses into a full compromise. A weak account password gave initial access, a predictable client-side cookie unlocked an internal panel, an insecure object reference in an internal API exposed administrator details, a file-inclusion flaw revealed a shared master password, and finally an unvalidated command parameter allowed command execution on the server. Overall risk: **Critical**.

Room: TryHackMe **Support** (capstone of the Web Application Vulnerabilities II module). Flags, passwords, cookie values and target addresses are intentionally omitted.

## Reconnaissance & Enumeration

- Port scanning showed SSH and HTTP exposed.
- Response headers identified Ubuntu with Apache and PHP.
- Content discovery with PHP-aware extensions revealed several application pages, an API script, a configuration script and a themes directory.
- The login page's source and contact details exposed a valid corporate help-desk email address.

<!-- TODO: add actual output/screenshot of the port scan and content discovery -->

## Exploitation

1. **Weak credentials.** The help-desk account used a password found in a common wordlist, so a dictionary attack against the login succeeded.
2. **Predictable client-side cookie.** After login, a cookie indicating whether the user belonged to the IT group held an unsalted hash of a simple boolean value. Replacing it with the hash of the opposite value was enough to unlock an administrative panel and an internal user API entry point.
3. **Insecure object reference in the API.** The API returned user records based on a numeric identifier supplied by the client without checking authorization. Iterating the identifier exposed an administrator account's details, including that two-factor authentication was disabled.
4. **File inclusion via a theme parameter.** A theme-selection parameter on the dashboard allowed directory traversal out of the themes folder, which exposed the application's configuration file and a master password.
5. **Administrator access and command injection.** Logging in as the administrator unlocked a diagnostics feature. The backend only checked that the input started with an allowed command and did not neutralize command separators, so additional commands could be appended and executed on the server.

<!-- TODO: add actual request/response screenshots (redact credentials, cookies and flags) -->

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| Weak login password | No password policy or rate limiting | Enforce strong password rules, rate limiting and lockout, and require multi-factor authentication |
| Cookie controlling access level | Authorization state trusted from the client | Keep authorization decisions server-side; never store roles in client-controlled values; sign any session data |
| Insecure object reference in API | Missing object-level authorization | Verify on every request that the caller may access the requested object; use non-guessable identifiers as defense in depth |
| File inclusion through theme parameter | User-controlled path with no allowlist | Map theme names to a fixed allowlist; reject path traversal sequences; resolve and validate the final path |
| Shared master password in config | Secrets kept in plaintext in the code tree | Move secrets to a secrets manager or protected environment; rotate exposed credentials; avoid shared master passwords |
| Command injection in diagnostics | Input concatenated into a shell command | Avoid shell execution; call functions directly with fixed arguments; allowlist commands and parameters; escape or reject separators |
| Administrator without 2FA | Missing second factor on a privileged account | Enforce multi-factor authentication for all administrative accounts |

## Lessons Learned

- A 32-character hexadecimal value in a cookie is a strong hint of an unsalted hash that may protect something predictable.
- Each weakness alone gave partial information; the full compromise came from combining the findings in order.
- Several issues share one root cause: trusting client-supplied input for authorization or paths. Server-side validation and least privilege address most of them.
- Related methodology: [[Nmap Cheatsheet]]

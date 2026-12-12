---
title: "[PortSwigger] SQL Injection — Login Bypass"
date: 2026-12-12
tags:
  - writeup
  - portswigger
  - sqli
  - authentication
draft: false
---

> [!summary]
> **Executive Summary:** The login function of a shop application builds its authentication query from the submitted username without sanitisation. Submitting a username followed by a SQL comment sequence changed the query so the password check was skipped, and the application logged me in as the `administrator` user with no valid password. Overall risk: **Critical** (authentication bypass to a privileged account).

Lab: PortSwigger Web Security Academy, *SQL injection vulnerability allowing login bypass* (Apprentice). The lab goal is to log in as the `administrator` user. The lab instance address, session cookies and CSRF tokens are redacted from the screenshots.

![[sqli-login-bypass-2-lab-description.png]]

*Lab description page (shown here after completion: status "Solved").*

## Reconnaissance & Enumeration

- The application exposes a login form at `/login` that submits `username`, `password` and a `csrf` token with a `POST` request.
- The only inputs I controlled were the username and password fields. The CSRF token is tied to the session, so each request needs a valid token from the current session.
- Intercepting the form submission in Burp Proxy showed a normal `POST /login` request with three body parameters.

![[sqli-login-bypass-3-intercepted-login.png]]

*Burp Proxy: the intercepted login request (host, cookie and referer redacted).*

## Exploitation

1. **First attempt.** I entered `admin'--` as the username with an empty password in the browser. The lab remained "Not solved", and the login page later showed "Invalid username or password" (consistent with the account name not being the target `administrator`).

![[sqli-login-bypass-1-payload-entered.png]]

*Login form with the first payload entered; lab status "Not solved".*

2. **Targeting the administrator account.** I intercepted the login request, sent it to Burp Repeater and changed the body to use the target account name followed by the quote and comment sequence:

```http
POST /login HTTP/2
Content-Type: application/x-www-form-urlencoded

csrf=<redacted>&username=administrator'--&password=''
```

3. **Why it works (typical login query, not observed output).** Login code of this kind usually builds a statement like `SELECT * FROM users WHERE username = '<input>' AND password = '<input>'`. The single quote closes the username string and `--` comments out the rest of the statement, so the password condition is never evaluated and the query returns the administrator row. The query shape is an assumption based on the lab category; the lab does not display the server code.
4. **Result.** The server answered `HTTP/2 302 Found` with `Location: /my-account?id=administrator` and issued a new session cookie, which indicates a successful login as the administrator.

![[sqli-login-bypass-4-repeater-302-burp.png]]

*Burp Repeater window: injected username and the `302` redirect to the administrator's account page (host, cookies and tokens redacted).*

![[sqli-login-bypass-4-repeater-302-browser.png]]

*Browser window at the same moment: it still shows the earlier failed attempt ("Invalid username or password", lab "Not solved") because the page had not been refreshed.*

5. **Using the administrator session.** I replaced the `session` cookie in the Repeater request with the new session cookie issued by the `302` response (the administrator's session) and sent the request again. The lab changed to "Solved" at this final send.

![[sqli-login-bypass-5-lab-solved-burp.png]]

*Burp Repeater window: the request now carries the administrator session cookie (redacted). The response is `400 Bad Request` with "Invalid CSRF token (session does not contain a CSRF token)": the replayed body still contained the old CSRF token, which no longer matched the new session. The lab was marked solved by this final send even though this particular response was an error. My interpretation (not separately verified): presenting the administrator session cookie counted as being logged in as the administrator, so the lab registered the goal as met regardless of the CSRF error on this replay.*

![[sqli-login-bypass-5-lab-solved-browser.png]]

*Browser window after the final send: lab status "Solved" and the "Congratulations, you solved the lab!" banner.*

## Remediation

| Finding | Root cause | Fix |
|---------|------------|-----|
| SQL injection in the login username | User input concatenated into the authentication query | Use parameterised queries / prepared statements for username and password; never build SQL by string concatenation |
| Password check skipped by a comment sequence | Authentication logic lives in the same SQL string the attacker can alter | Fetch the user by username with a parameterised query, then verify the password hash in application code using a slow salted hash (bcrypt, scrypt or Argon2) |
| Privileged account reachable by login bypass | No second factor and no extra protection on the administrator | Require multi-factor authentication for administrative accounts; restrict the admin interface by network or role |
| Over-privileged database account | Application connects with broad database rights | Apply least privilege: a dedicated account limited to the tables and operations the login feature needs |
| Quote and comment characters accepted | No input validation | Validate input length and format server-side; treat validation as defence in depth, not as the primary fix |
| No detection of the attack | No alerting on injection patterns or anomalous logins | Log failed and unusual logins, alert on SQL metacharacters in credential fields, add rate limiting and account lockout |

## Lessons Learned

- A login form is a high-value injection point: the same bug that exposes data can also hand out authentication.
- The CSRF token did not stop this attack, because the injection happened inside a valid, token-bearing request. CSRF protection and SQL injection protection address different problems, and both are needed.
- A successful bypass returns a real session for the privileged account, so session handling (rotation after login, secure cookie flags) matters as much as the login check itself.
- Comment sequences turn conditions written after the injection point into something the attacker controls, so authentication checks must not rely on trailing SQL.
- Parameterised queries address the root cause; filtering or blocking characters does not.
- Related notes: [[1 - SQL Injection - WHERE Clause Hidden Data|SQL Injection - WHERE Clause Hidden Data]] (the same flaw class in a search filter).

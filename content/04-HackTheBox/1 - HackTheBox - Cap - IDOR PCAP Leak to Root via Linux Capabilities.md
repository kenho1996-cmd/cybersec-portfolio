---
title: "HackTheBox — Cap: IDOR PCAP Leak, Credential Reuse, and Root via Linux Capabilities"
date: 2026-12-18
tags:
  - writeup
  - hackthebox
  - idor
  - credential-reuse
  - linux-privesc
  - capabilities
draft: false
---

> [!summary]
> **Executive Summary:** *Cap* is a retired Easy-rated Linux machine built around a web "Security Snapshot" dashboard that lets a logged-in user capture and review network packet data. The dashboard's download endpoint takes a numeric scan ID directly from the URL with no ownership check, so lower IDs belonging to other captures are readable by any authenticated user (IDOR). One of those earlier captures is a plaintext FTP login, giving a working username and password that turns out to be reused for SSH. From there, `user.txt` is retrievable directly over FTP before ever touching a shell. Once on the box, `getcap -r /` shows `/usr/bin/python3.8` carries the `cap_setuid` capability, which is enough to spawn a root shell with a single Python one-liner and read `root.txt`. I worked through this machine in HTB's Guided Mode, task by task; this write-up follows that same task order.

## Reconnaissance & Enumeration

**Task 1 — How many TCP ports are open?**

A default Nmap scan against the target found exactly three open TCP ports.

![[cap-task1-question.png]]

![[cap-task1-nmap-scan.png]]

```
nmap 10.129.241.93

PORT   STATE SERVICE
21/tcp open  ftp
22/tcp open  ssh
80/tcp open  http
```

Three services worth enumerating: FTP, SSH, and a web application on port 80. With credentials unknown at this point, the web app was the obvious next step.

**Task 2 — After running a "Security Snapshot", the browser is redirected to a path of the format `/[something]/[id]`. What is `[something]`?**

The site on port 80 is a small dashboard application (logged in as a user named **Nathan**) that lets you trigger a network capture ("Security Snapshot") and then view the results. Triggering a capture redirects the browser to `/data/<id>` — confirming the path segment is **`data`**.

![[cap-task2-question.png]]

![[cap-task2-dashboard-data0.png]]

*`http://10.129.241.93/data/0` — the dashboard rendering a capture's summary: packet counts, IP/TCP/UDP breakdowns.*

## Exploitation

**Task 3 — Are you able to get to other users' scans?**

The `id` in `/data/<id>` is a small sequential integer with no per-user ownership check on the server side — a textbook Insecure Direct Object Reference. Requesting `/data/0` while logged in as Nathan returns a capture that isn't necessarily his own first scan, confirming the endpoint will serve *any* scan ID regardless of who created it.

![[cap-task3-question.png]]

![[cap-task3-idor-confirmed.png]]

**Task 4 — What is the ID of the PCAP file that contains sensitive data?**
**Task 5 — Which application layer protocol in the pcap file can the sensitive data be found in?**

Scan ID **`0`** is the one worth pulling down. The dashboard exposes a matching `/download/<id>` endpoint that serves the raw `.pcap` capture file for a given scan. Downloading `/download/0` and opening the resulting capture in Burp's Repeater/Inspector (viewing the raw response bytes) surfaces a complete plaintext **FTP** session — including the `USER` and `PASS` commands sent during an authenticated FTP login:

![[cap-task4-question.png]]

![[cap-task5-question.png]]

![[cap-task4-5-ftp-creds-pcap.png]]

```
USER nathan
331 Please specify the password.
PASS Buck3tH4TF0RM3!
230 Login successful.
```

FTP transmits credentials in cleartext by design, and because this capture was reachable through the IDOR, any authenticated web user — not just the account that actually ran the capture — can recover another user's FTP password simply by pulling scan `0`.

**Task 6 — We've managed to collect Nathan's FTP password. On what other service does this password work?**

The recovered credential pair, `nathan:Buck3tH4TF0RM3!`, also works over **SSH** — a straightforward case of password reuse across services on the same host.

![[cap-task6-question.png]]

![[cap-task6-ssh-login.png]]

With FTP access alone (no shell needed yet), `user.txt` can be retrieved directly from Nathan's home directory:

![[cap-task7-ftp-get-usertxt.png]]

```
ftp> ls
-r--------   1 1001     1001           33 Dec 18 12:59 user.txt
ftp> get user.txt
226 Transfer complete.
```

![[cap-task7-usertxt-flag.png]]

*`user.txt` contents — redacted.*

## Privilege Escalation

**Task 8 — What is the full path to the binary on this machine that has special capabilities that can be abused to obtain root privileges?**

After logging in over SSH as `nathan`, enumerating Linux capabilities assigned to binaries on the filesystem (`getcap -r / 2>/dev/null`) turns up something unusual: `/usr/bin/python3.8` carries `cap_setuid` and `cap_net_bind_service` in its effective/permitted/inheritable sets.

![[cap-task8-question.png]]

![[cap-task8-ssh-login.png]]

![[cap-task8-getcap-output.png]]

```
getcap -r / 2>/dev/null
/usr/bin/python3.8 = cap_setuid,cap_net_bind_service+eip
```

`cap_setuid` on a binary that can execute arbitrary code is effectively a root shell waiting to happen: the capability lets the process call `setuid(0)` without needing to be run via `sudo` or owned by root. A single Python one-liner is enough:

```bash
/usr/bin/python3.8 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

![[cap-task8-root-shell-roottxt.png]]

```
root@cap:~# cat root.txt
<redacted>
```

This confirms full root compromise of the box.

## Remediation

- **Fix the IDOR first — it's the root enabler of everything downstream.** The `/data/<id>` and `/download/<id>` endpoints must verify that the requesting user actually owns the referenced scan before returning it, instead of trusting a sequential ID taken straight from the URL. Use non-guessable, per-user scoped identifiers (or an explicit ownership check against the session) rather than raw auto-increment integers.
- **Never capture or transmit credentials over unencrypted protocols.** The root cause of the credential leak is that FTP sends `USER`/`PASS` in cleartext. Any legitimate network diagnostic tooling that captures traffic including authentication flows needs those flows to be over an encrypted channel (FTPS/SFTP) in the first place — the pcap only mattered because the underlying service was insecure.
- **Eliminate password reuse across services.** A single compromised cleartext credential should not also hand over SSH access to the same box. Enforce unique credentials per service, and prefer key-based authentication for SSH entirely so a leaked password doesn't grant shell access at all.
- **Audit and minimise Linux capabilities on binaries.** `setcap` should never be applied to a general-purpose interpreter like `python3.8` in production — any script an attacker can get that interpreter to run inherits root-equivalent power. Capabilities should be scoped to purpose-built binaries that need them (e.g., a small helper that only needs `cap_net_bind_service` to bind a low port), never to a general scripting runtime. Regularly run `getcap -r /` as part of host hardening checks to catch unintended capability grants.
- **Principle of least privilege for file permissions.** `user.txt` being retrievable by the FTP account over cleartext FTP, with no further authentication boundary beyond the single reused password, compounds the overall impact — defence in depth should not let one leaked secret cascade into full compromise of both the low-privilege and root accounts.

## Lessons Learned

- **IDOR vulnerabilities are often the quiet root cause behind a much louder-looking exploit chain.** It's tempting to focus the write-up on "found creds in a pcap," but none of that would have been reachable without the broken object-level authorization on `/data/<id>` and `/download/<id>` first. Always identify and call out the *first* broken control in a chain, not just the most dramatic one.
- **Cleartext protocols turn legitimate diagnostic tooling into an attacker's recon tool.** A "Security Snapshot" feature built to help *the application owner* diagnose traffic ended up handing an attacker working credentials, purely because the captured traffic itself included an insecure login.
- **Password reuse collapses blast radius.** One leaked FTP password being valid for SSH converted an information leak into full account takeover of the underlying host, well before any binary exploitation was needed.
- **`getcap -r /` should be a standard enumeration step on every Linux box.** Linux capabilities are a frequently overlooked privilege escalation vector compared to SUID binaries — they don't show up in a normal `find / -perm -4000` sweep, so a dedicated capability check is essential. See [[Linux PrivEsc]] for the broader checklist this came from.
- Related notes: [[Linux PrivEsc]], [[Nmap Cheatsheet]].

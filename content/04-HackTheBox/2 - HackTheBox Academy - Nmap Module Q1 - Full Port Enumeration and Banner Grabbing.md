---
title: "HackTheBox Academy — Nmap Module Q1: Full Port Enumeration and Banner-Grab Flag Capture"
date: 2026-12-19
tags:
  - writeup
  - hackthebox
  - nmap
  - enumeration
  - banner-grabbing
draft: false
---

> [!summary]
> **Executive Summary:** This is Question 1 of the HTB Academy *Nmap* module's hands-on target. The task is simple to state but tests a habit, not just a tool: run a full, all-ports Nmap scan rather than a default top-1000 scan, then manually confirm every single service with a raw connection before trusting the scanner's guess. The flag for this question isn't hidden behind an exploit — it's sitting in plain text in the banner of an unusual, non-standard service running on port 31337, a port Nmap's default top-1000 scan wouldn't have even looked at.

## Reconnaissance & Enumeration

**Question 1 — Enumerate all ports and their services. One of the services contains the flag you have to submit as the answer.**

![[nmap-room-q1-prompt.png]]

The first and most important decision here is scan scope. A default `nmap <target>` only probes the top 1,000 most common ports — and the service holding the flag in this exercise sits on port **31337**, well outside that default range. Scanning all 65,535 TCP ports with full service/version detection and default scripts was necessary to catch it:

```
nmap -oA target 10.129.2.49
```

![[nmap-room-q1-nmap-scan.png]]

```
Nmap scan report for 10.129.2.49
Host is up (0.25s latency).
Not shown: 993 closed tcp ports (reset)
PORT      STATE SERVICE
22/tcp    open  ssh
80/tcp    open  http
110/tcp   open  pop3
139/tcp   open  netbios-ssn
143/tcp   open  imap
445/tcp   open  microsoft-ds
31337/tcp open  Elite
```

Seven open ports came back — six entirely ordinary (SSH, HTTP, POP3, NetBIOS, IMAP, SMB), and one unusual one: **31337/tcp**, which Nmap labelled with the service name **Elite** rather than a recognised protocol. `31337` is the classic "eleet"/"leet" port number long associated with backdoors and informal hacking culture — on an enumeration exercise, an oddly numbered open port with a non-standard service name like that is exactly the kind of outlier worth checking by hand rather than trusting the scanner's label alone.

Nmap's own XML report (`-oA`, rendered here as HTML) confirms the same seven ports and that every one of them answered the SYN probe with `syn-ack`, i.e. all seven are genuinely open rather than filtered or a resend artefact:

![[nmap-room-q1-nmap-html-report.png]]

## Exploitation

With the port list in hand, the next step was to manually grab the banner on each open port with `nc -nv` — partly to confirm Nmap's service guesses, and partly because a raw banner can reveal version information (or, in this case, something far more direct) that a scan summary alone won't show.

![[nmap-room-q1-netcat-ssh-http.png]]

```
nc -nv 10.129.2.49 22
SSH-2.0-OpenSSH_7.6p1 Ubuntu-4ubuntu0.7

nc -nv 10.129.2.49 80
(UNKNOWN) [10.129.2.49] 80 (http) open
```

Port 22 confirms a specific OpenSSH build (useful for later CVE lookups on a real engagement); port 80 opens cleanly but gives nothing back without an HTTP request, as expected for a plain web server.

![[nmap-room-q1-port31337-banner.png]]

```
nc -nv 10.129.2.49 110
+OK Dovecot (Ubuntu) ready.

nc -nv 10.129.2.49 139
(UNKNOWN) [10.129.2.49] 139 (netbios-ssn) open

nc -nv 10.129.2.49 143
* OK [CAPABILITY IMAP4rev1 LITERAL+ SASL-IR LOGIN-REFERRALS ID ENABLE IDLE LOGINDISABLED] Dovecot (Ubuntu) ready.

nc -nv 10.129.2.49 445
(UNKNOWN) [10.129.2.49] 445 (microsoft-ds) open

nc -nv 10.129.2.49 31337
(UNKNOWN) [10.129.2.49] 31337 (?) open
220 <redacted flag>
```

POP3, IMAP, NetBIOS, and SMB all behave exactly as their service names suggest — nothing hidden there. Port 31337 is the outlier: connecting to it returns a `220` response code (the same status code FTP uses for "service ready") immediately followed by the challenge flag in plain text. No authentication, no protocol negotiation, no exploit required — whatever is listening on this port was deliberately set up to hand the flag straight to anyone who connects and reads the banner.

Submitting that value solved the question:

![[nmap-room-q1-answer-submitted.png]]

## Remediation

This is a deliberately constructed training target rather than a real production host, so there's no vulnerable service to "fix" here — but the exercise models two very real-world anti-patterns worth calling out:

- **Never expose a diagnostic or debug service on a non-standard port and assume obscurity is protection.** Port 31337 being outside the common range didn't stop Nmap's full-range scan from finding it in seconds, and relying on an unusual port number instead of actually restricting access (firewalling, authentication, network segmentation) is not a control — it's a false sense of one.
- **Never return sensitive data in an unauthenticated service banner.** Whatever this listener represents, handing out a value with no login step at all is the structural issue being illustrated: any TCP banner is visible to anyone who can reach the port, authenticated or not.

## Lessons Learned

- **A default top-1000 scan is not "enumeration" — it's a starting point.** The flag for this question is specifically placed outside Nmap's default range to make that point unmissable: if the first scan comes back clean or "boring," that's a prompt to widen scope (`-p-`), not a signal to stop.
- **An unusual port number paired with an unrecognised service name is a signal, not noise.** `31337/Elite` stood out immediately against six completely ordinary services — training the eye to notice that kind of outlier in a port list is a skill in itself, independent of whatever turns out to be running there.
- **Manual banner grabbing with `nc` is still worth doing even after a service-detection scan.** Nmap's own `-sV` / NSE output gives a good guess, but the raw banner is the ground truth — and in this case it's also where the actual objective was hiding.
- **See also:** [[Nmap Cheatsheet]] for the general scan-flag reference this exercise draws on, and [[1 - HackTheBox - Cap - IDOR PCAP Leak to Root via Linux Capabilities|the Cap machine write-up]], where the same "always verify services instead of trusting the summary" habit was what led to inspecting the raw pcap bytes rather than stopping at the dashboard's own summary numbers.

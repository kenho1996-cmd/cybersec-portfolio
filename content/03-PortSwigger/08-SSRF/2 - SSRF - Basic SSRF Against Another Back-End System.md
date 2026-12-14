---
title: "PortSwigger Lab — Basic SSRF Against Another Back-End System"
date: 2026-12-14
tags:
  - writeup
  - portswigger
  - ssrf
  - server-side-request-forgery
  - access-control
draft: false
---

> [!summary] Executive Summary
> This lab extends [[1 - SSRF - Basic SSRF Against the Local Server|Lab 1's basic SSRF]] to a scenario where the vulnerable, trusted admin interface is not on the application server itself, but on a **separate internal host** reachable only from the application's private network (the `192.168.0.X` range). The same `stockApi` parameter that performs a server-side fetch is abused, but this time the internal admin host's IP address is unknown, so Burp Intruder is used to brute-force the final octet of the address across the entire private range. Once the correct host is identified by its distinguishing `200 OK` response, the same delete-user request chain from Lab 1 is replayed against it to remove the `carlos` account. The root cause and impact are identical to Lab 1 — unauthenticated, remote account deletion via SSRF — but this lab demonstrates that an SSRF primitive can be used as an **internal network scanner**, not just a localhost-loopback bypass.

## Reconnaissance & Enumeration

The lab description states the admin interface sits somewhere in the `192.168.0.X` range on port `8080`, but the exact host is not given — it must be discovered:

![[ssrf2-1-lab-overview.png]]

As in Lab 1, a product page exposes a "Check stock" feature that triggers a server-side request:

![[ssrf2-2-product-check-stock.png]]

Intercepting this request in Burp Proxy confirms the target endpoint, `POST /product/stock`, which carries the `stockApi` parameter used to perform the vulnerable server-side fetch:

![[ssrf2-3-proxy-intercept-stock-request.png]]

## Exploitation

### Step 1 — Scan the internal range with Burp Intruder

The intercepted request is sent to Burp Intruder. The `stockApi` value is set to `http://192.168.0.1:8080/admin`, and the final octet of the IP address is marked as the single payload position (`§1§`). The payload type is set to **Numbers**, with `From = 1`, `To = 255`, `Step = 1` — one request per possible host in the subnet:

![[ssrf2-4-intruder-numbers-payload-setup.png]]

```
stockApi=http://192.168.0.§1§:8080/admin
```

After starting the attack and sorting the results table by **Status code** ascending, one request stands out from the uniform wall of `500` and `400` responses: request/payload **62**, returning **`200 OK`** with a much larger response length (3376 bytes) than every other probed host. Rendering that response confirms it is the admin interface, listing `wiener` and `carlos` with "Delete" links — exactly the panel seen in Lab 1, just hosted on a different internal machine (`192.168.0.62:8080`) rather than on the application server's own loopback:

![[ssrf2-5-intruder-results-200-found.png]]

### Step 2 — Extract the delete endpoint and deliver the attack

The matching request is sent to Burp Repeater. Reading the raw HTML response reveals `carlos`'s delete link, following the same `/admin/delete?username=<name>` pattern as Lab 1, just on the newly discovered host:

![[ssrf2-6-repeater-delete-carlos-html.png]]

```html
<a href="http://192.168.0.62:8080/admin/delete?username=carlos">Delete</a>
```

The `stockApi` parameter is updated to this exact URL and resent:

```
stockApi=http://192.168.0.62:8080/admin/delete?username=carlos
```

The response comes back as `HTTP/2 302 Found` with `Location: http://192.168.0.62:8080/admin`, confirming the delete action was accepted by the internal admin host:

![[ssrf2-7-delete-carlos-302.png]]

Reloading the lab confirms it is solved — `carlos` has been deleted from a back-end system the attacker never had direct network access to, discovered purely through the application server's own willingness to proxy arbitrary internal requests:

![[ssrf2-8-lab-solved.png]]

## Privilege Escalation

Not applicable — as in Lab 1, the SSRF chain itself is the complete exploit; there is no separate escalation phase beyond reaching the already-privileged internal admin endpoint.

## Remediation

- **Never let a client-supplied value determine the destination host of a server-side request**, whether that destination is `localhost` or an arbitrary address inside the internal network. The vulnerable pattern is the same as Lab 1 — only the blast radius changes, since here the entire internal `/24` subnet is reachable, not just the local host.
- **Segment internal management interfaces away from application servers that process user-controllable URLs or hostnames.** A firewall rule preventing the application tier from reaching `192.168.0.0/24:8080` (or any unrelated internal range) at the network layer would have stopped this attack even if the `stockApi` parameter remained unvalidated.
- **Use a strict allow-list of destination hosts** for the stock-check feature — a fixed, small set of known-good stock-service hostnames/IPs — rather than accepting any attacker-supplied address. Reject anything outside that list server-side before the request is issued.
- **Require authentication on the internal admin interface regardless of its network location.** Relying on "it's only reachable from the internal network" as the sole control is fragile — SSRF, misconfigured routing, or a compromised adjacent host can all reach it from where the attacker least expects.

## Lessons Learned

- SSRF is not limited to attacking the vulnerable server's own loopback interface — it can be turned into a generic **internal port/host scanner** by iterating a predictable IP range through the vulnerable parameter via Intruder, exactly like scanning with `nmap`, except the scanning traffic originates from inside the trusted network.
- Sorting Intruder results by status code (or length) to spot the one anomalous response among hundreds of uniform failures is a recurring technique across this entire PortSwigger series — see also [[7 - Authentication - Username Enumeration via Response Timing|Authentication Lab 7]], which uses the same "sort and spot the outlier" approach but on response timing instead of status code.
- This lab reinforces the same lesson as [[1 - SSRF - Basic SSRF Against the Local Server|SSRF Lab 1]]: any backend trust decision based on *where a request appears to come from* (loopback, or "the internal network") collapses the moment something inside that trust boundary can be made to issue requests on an attacker's behalf.

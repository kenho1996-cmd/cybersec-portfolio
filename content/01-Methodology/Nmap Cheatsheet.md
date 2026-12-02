---
title: "Nmap Cheatsheet"
date: 2026-12-02
tags:
  - methodology
  - enumeration
  - nmap
  - recon
draft: false
---

> [!summary]
> Practical Nmap workflow for authorized labs: confirm live hosts, discover open ports quickly, run service and script detection only on the open ports, and save every output to a file.

Related: [[SMB Enumeration]] · [[AD Enumeration]]

> [!warning]
> Only scan systems you are explicitly authorized to test.

## Two-Stage Workflow

```bash
# 1) Fast full-port discovery (tune --min-rate to the network)
ports=$(nmap -p- --min-rate=1000 -T4 <TARGET_IP> | grep '^[0-9]' | cut -d/ -f1 | tr '\n' ',' | sed 's/,$//')
echo "Open ports: $ports"

# 2) Default scripts and version detection on the discovered ports, saved to a file
nmap -p"$ports" -sC -sV <TARGET_IP> -oN nmap_detailed.txt
```

A more robust one-step-at-a-time variant (add `-Pn` only if ICMP is blocked):

```bash
sudo nmap -sS -p- --min-rate=1000 -T4 -oN nmap_all_ports.txt <TARGET_IP>
# Read the open ports from the output yourself (do not blindly trust the grep above), then:
sudo nmap -p 22,80,445 -sC -sV -oN nmap_svc.txt <TARGET_IP>
```

> [!tip]
> `--min-rate 1000` with `-T4` can drop packets on unstable networks and miss ports. Use `-Pn` only when ping is blocked, not on every scan. UDP scans can run in the background, and `--top-ports 20` does not cover all UDP ports.

## Host Discovery (`-sn` = no port scan)

| Method | Option | When to use |
|--------|--------|-------------|
| List targets only | `-sL -n` | Expand the range without probing |
| ARP | `-PR` | Same L2 segment or subnet only; does not cross a router |
| ICMP Echo / Timestamp / Mask | `-PE` / `-PP` / `-PM` | Across networks; echo is often blocked, the other two sometimes get through |
| TCP SYN ping | `-PS` (for example `-PS23`) | Across networks; remains a SYN ping when unprivileged |
| TCP ACK ping | `-PA` | Usually needs privileges to send a real ACK |
| UDP ping | `-PU` | No reply does not mean the host is down |
| Skip DNS / force reverse DNS | `-n` / `-R` | `-R` performs reverse DNS even for hosts that are down |

On a local Ethernet segment with privileges, Nmap prefers ARP by default. Scanning your own VPN subnet may reveal other users on the same network, which is not part of your target scope.

## Scan Types

| Type | Option | Notes |
|------|--------|-------|
| TCP Connect | `-sT` | Completes the 3-way handshake; the only TCP option when unprivileged |
| TCP SYN | `-sS` | Sends RST after SYN/ACK; needs sudo; default; `--reason` usually shows `syn-ack` for open ports |
| UDP | `-sU` | Slow; closed ports often return ICMP type 3 code 3; open ports may stay silent, giving `open\|filtered` |
| Null / FIN / Xmas | `-sN` / `-sF` / `-sX` | 0, 1 or 3 flags set; closed ports reply RST, open ports often stay silent |
| Maimon | `-sM` | FIN+ACK; useless against many modern systems |
| ACK / Window | `-sA` / `-sW` | Maps firewall rules; unfiltered does not mean a service is listening |
| Custom | `--scanflags RST` | Craft your own flag combinations |
| Version / OS / scripts | `-sV` / `-O` / `-sC` | `-sV` completes connections, so it is no longer a stealth SYN scan; `--version-light` (intensity 2) may fail to identify some services |
| Specific NSE script | `--script ssh2-enum-algos` | Use two hyphens and plain straight quotes, not curly quotes |
| Output | `-oN` / `-oG` / `-oX` / `-oA` | `-oA` writes all three formats at once |
| Aggressive | `-A` | Equals `-sV -O -sC --traceroute`; run the steps separately when learning |

`-T0` to `-T5` run from paranoid to insane; the default is `-T3`. `--min-parallelism=64` keeps at least 64 probes in parallel. `-F` scans the 100 most common ports; `-p-` scans all ports.

## Common Options

| Option | Meaning |
|--------|---------|
| `-p-` | Scan ports 1-65535 |
| `-p 80,443` / `-p5000-5500` | Specific ports or a range |
| `-sC` | Default scripts (same as `--script=default`) |
| `-sV` | Service version detection |
| `-sS` / `-sT` | SYN / Connect scan |
| `-sU` | UDP (slow, pick common ports) |
| `-Pn` | Skip host discovery (when ICMP is blocked) |
| `-T4` | Faster timing |
| `-oN` / `-oA` | Normal text / all formats output |
| `-vv` / `--reason` | More verbose progress / explain port states |

## Common UDP Ports

```bash
sudo nmap -sU --top-ports 50 -T4 -oN nmap_udp.txt <TARGET_IP>
# Typical: 53, 69, 123, 161, 500, ...
```

## Reviewing Output

```bash
# Search saved results instead of re-scanning
grep -iE 'open|http|smb|ftp|ssh' nmap_detailed.txt
```

## Reading the Results

1. **Version information** - search for known vulnerabilities for that exact product and version (for example `searchsploit '<product> <version>'`).
2. **Unusual high port** - often a custom web service or other custom application; browse to it and enumerate directories.
3. **Only 80/443 open** - most of the attack surface is the web application.
4. **88 / 389 / 445 open** - possibly an Active Directory member or domain controller; see [[SMB Enumeration]] and [[AD Enumeration]].

## Common Pitfalls

- **ARP discovery only works on the same L2 segment.** Do not mistake other hosts on your own VPN subnet for in-scope targets.
- **"Host seems down"** - re-run with `-Pn`; otherwise no port scan happens at all.
- **`-sS` needs root.** Without root, use `-sT`.
- **Target not fully booted** can show zero open ports (all closed or filtered). Wait a minute or two and scan again.
- **`--script` needs two hyphens** and straight quotes (or no quotes). A curly-quoted script name makes NSE initialization fail.
- **A port can be transiently filtered** (for example 22). Re-scan later, or confirm with `sudo nmap -sS -p 22 -Pn <IP>`.
- **`-sC` alone may not give full version details.** Add `-sV` for complete service versions; DNS may also be on UDP 53.
- **Extracting ports with `grep '^[0-9]'` is brittle** and breaks if the output format changes; prefer reading the open ports from `-oN` or `-oG` output.

## Defensive Notes

- Expose only the ports a service genuinely needs; close or firewall the rest.
- Log and alert on sweeps and rapid connection attempts across many ports.
- Do not leave default banners or version strings that make fingerprinting trivial, and keep services patched so identified versions are not vulnerable.

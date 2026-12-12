# CLAUDE.md — Cybersecurity Portfolio & Knowledge Base (Quartz v4 + Obsidian)

## 1. Project Overview
This repository is a personal Cybersecurity Portfolio and Penetration Testing Knowledge Base built with **Obsidian** and published via **Quartz v4** on GitHub Pages.
- **Primary Audience:** Technical hiring managers, security engineers, and personal reference.
- **Tone:** Professional, concise, technical, and report-oriented (like a junior pentester's engagement report, not a casual walkthrough).

## 2. Directory Structure
Keep all published Markdown files inside `content/`:
- `content/index.md` — Homepage / About Me / Certifications & Navigation
- `content/01-Methodology/` — Reusable pentest notes (e.g., `Nmap.md`, `SQL Injection.md`, `Linux PrivEsc.md`)
- `content/02-TryHackMe/` — TryHackMe room & CTF write-ups
- `content/03-PortSwigger/` — PortSwigger Web Security Academy lab write-ups
- `content/04-HackTheBox/` — **RETIRED** Hack The Box machine write-ups only
- `content/attachments/` — Screenshots and images (referenced via `![[filename.png]]`)
- `_drafts/` — Raw terminal logs, messy notes, and unformatted drafts (excluded from Quartz build)

## 3. Write-up Standard Template & Obsidian Syntax
When converting raw notes from `_drafts/` into a published write-up in `content/`:

1. **YAML Frontmatter (Required):**
   ```yaml
   ---
   title: "[Platform] Machine/Lab Name — Vulnerability Focus"
   date: YYYY-MM-DD
   tags:
     - writeup
     - tryhackme # or portswigger / hackthebox
     - sqli # specific vulnerability/technique tags
   draft: false
   ---
   ```
2. **Obsidian-Native Formatting:**
   - Use Obsidian wikilinks to connect techniques to methodology notes (e.g., `[[SQL Injection]]`, `[[Linux PrivEsc]]`).
   - Use Obsidian Callouts for highlights (e.g., `> [!summary]`, `> [!tip]`, `> [!warning]`).
   - Use standard fenced code blocks with language identifiers (`bash`, `python`, `http`, `sql`).
3. **Mandatory Sections:**
   - **Executive Summary:** 2–3 sentences summarizing the target, initial foothold, privilege escalation (if any), and overall risk.
   - **Reconnaissance & Enumeration:** Ports, services, web directories, and key findings.
   - **Exploitation:** Step-by-step reproduction with exact commands/payloads used.
   - **Privilege Escalation:** *(If applicable)* Enumeration vectors and escalation steps.
   - **Remediation (CRITICAL):** Actionable, root-cause security fixes (e.g., parameterized queries, least privilege, input allowlisting) written for developers/sysadmins.
   - **Lessons Learned:** Brief takeaways and links to related `[[Methodology]]` notes.

## 4. Strict Anti-Hallucination & Integrity Rules
- **NEVER fabricate technical outputs:** Do not invent Nmap scans, HTTP responses, flags, hashes, or exploit commands that are not present in the user's raw draft or logs.
- **Mark gaps explicitly:** If a command output or screenshot is missing from the draft, insert `<!-- TODO: add actual output/screenshot -->` and notify the user.
- **Remediation & Explanations:** You may expand on vulnerability mechanics and industry-standard remediation best practices, provided they accurately match the exploit used.

## 5. OpSec & Pre-Publish Guardrails (Run Before Every Commit/Push)
Before setting `draft: false` or pushing to GitHub, ALWAYS verify:
1. **No Active/Exam Spoilers:**
   - NEVER publish write-ups for **Active** Hack The Box machines.
   - NEVER publish anything from certification exams (e.g., CAPen, CNPen, PT1, OSCP).
2. **Secret & PII Redaction:**
   - Scan modified Markdown files for real public IPs, personal usernames/local paths (e.g., `/Users/ken...`), API keys, Bearer tokens, cookies, or VPN configs.
   - Replace sensitive local paths with generic placeholders (e.g., `~/labs/...`).
3. **No Flags / Answer Spoilers:**
   - Do NOT publish real room flags, challenge answers, or `user.txt` / `root.txt` contents. Redact them (e.g., `THM{...redacted...}`).
   - Focus on reasoning, technique, evidence and remediation, not on copy-paste answers.
4. **Asset Verification:**
   - Confirm every `![[image.png]]` referenced in the article exists in `content/attachments/`.
5. **PortSwigger Lab Screenshots — Non-Redacted + Highlighted (standing rule):**
   - For `content/03-PortSwigger/` write-ups, do **NOT** black-box/redact screenshots. PortSwigger lab instances are single-use, disposable, auto-generated, and torn down after use, so the lab hostname, session cookies, CSRF tokens, and `TrackingId` values shown have no reuse value.
   - Instead, use the original unredacted screenshot and draw a **red outline rectangle** (not filled) around the key evidence in each image (payload, status code, cookie/session value, extracted credentials, lab-solved badge, etc.) using `System.Drawing` (`Pen` red, 4px, `DrawRectangle`). Overwrite the same attachment filename so existing `![[...]]` embeds keep working.
   - This rule applies **only** to PortSwigger lab screenshots. The redaction rules in 5.2 still apply in full to markdown/text content (real IPs, personal paths, etc.) and to screenshots from any other platform (TryHackMe, HTB).

## 6. Common Commands
- **Local preview:** `npx quartz build --serve`
- **Build check (no server):** `npx quartz build`
- **Deploy / Sync:** `npx quartz sync` (or standard `git add`, `git commit`, `git push` if using GitHub Actions)

## 7. Workflow When Asked to "Process Draft"
When the user asks to turn a file in `_drafts/` into a write-up:
1. Read the raw draft and identify the target platform, techniques, and any missing outputs.
2. Generate the structured Markdown file in the appropriate `content/` subfolder using the Section 3 template.
3. Cross-link relevant techniques to existing notes in `content/01-Methodology/` (check existing filenames first).
4. Run the Section 5 OpSec & link checks and report any issues or `TODO` items to the user before committing.

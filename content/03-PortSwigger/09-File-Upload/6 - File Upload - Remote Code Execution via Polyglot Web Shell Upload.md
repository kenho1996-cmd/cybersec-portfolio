---
title: "PortSwigger Lab — Remote Code Execution via Polyglot Web Shell Upload"
date: 2026-12-15
tags:
  - writeup
  - portswigger
  - file-upload
  - remote-code-execution
  - web-shell
  - polyglot-file
draft: false
---

> [!summary] Executive Summary
> Unlike the earlier labs in this series, this upload function genuinely inspects the file's content to confirm it is a valid image — a raw PHP file is rejected outright regardless of extension or declared content-type. The flaw here is that **a file can be a perfectly valid image and contain executable PHP code at the same time**. Using `exiftool`, a PHP payload was embedded inside a genuine JPEG's EXIF `Comment` metadata field, producing a **polyglot file** that passes any image-content validation while still being interpreted as PHP by the server once it is requested with a `.php` extension.

## Reconnaissance & Enumeration

The lab description notes that the upload function "checks the contents of the file to verify that it is a genuine image," but that it is still possible to upload and execute server-side code:

![[fileupload6-1-lab-overview.png]]

A first attempt simply tried uploading a basic PHP web shell directly, using the same filename convention (`shell.php`) as in earlier labs in this series:

![[fileupload6-2-avatar-upload-form.png]]

This is rejected — and critically, the error message is different from every prior lab, confirming the server does more than inspect the filename or declared `Content-Type`:

![[fileupload6-3-shell-php-not-valid-image.png]]

```
Error: file is not a valid image
Sorry, there was an error uploading your file.
```

This rules out every technique used in Labs 1–5: there is no metadata field left to spoof, because the server is actually parsing and validating the file's binary structure as an image.

## Exploitation

Rather than attacking the validator's logic, the attack instead satisfies it completely by using a **polyglot file** — one that is simultaneously a syntactically valid JPEG and a PHP script. The `exiftool` utility was used to embed the PHP payload inside the EXIF `Comment` field of a genuine JPEG, then save the result with a `.php` extension:

![[fileupload6-4-exiftool-polyglot-creation.png]]

```bash
exiftool -Comment="<?php echo 'START ' . file_get_contents('/home/carlos/secret') . ' END'; ?>" cachemem.jpg -o polyglot.php
```

The resulting `polyglot.php` is, at the byte level, still a fully valid JPEG — every marker, header, and pixel-data segment required by the image format is intact — with the PHP payload sitting harmlessly inside a metadata comment field that image parsers ignore. The PHP payload itself was also adapted slightly from the basic `file_get_contents` one-liner used in earlier labs: wrapping the secret in `START ... END` markers makes it trivial to isolate the secret value from the surrounding binary image data in the raw HTTP response.

Uploading this file as the avatar succeeds, since the server's image-content validation genuinely passes:

![[fileupload6-5-polyglot-php-uploaded.png]]

```
The file avatars/polyglot.php has been uploaded.
```

Because the file is still named with a `.php` extension, requesting it directly causes Apache's `mod_php` to execute it as a script rather than serve it as a static image. The PHP interpreter only looks for and executes the `<?php ... ?>` tags — the surrounding valid JPEG bytes are simply treated as plain output, printed back in the response alongside the executed payload's own output:

![[fileupload6-6-get-polyglot-secret-leaked.png]]

Searching the raw response body for the `START` marker reveals carlos's secret sitting between it and the `END` marker, surrounded by binary JPEG image data:

```
START xCXaUirIfqyi3sr8SoG5WNCGECVOBpZv END
```

The secret is submitted through the lab's "Submit solution" dialog:

![[fileupload6-7-submit-solution-dialog.png]]

Confirming the lab as solved:

![[fileupload6-8-lab-solved.png]]

## Privilege Escalation

Not applicable — as with the earlier labs in this series, achieving arbitrary PHP execution on the server is itself the full compromise; reading `carlos`'s secret is simply the lab's proof-of-impact mechanism.

## Remediation

- **Do not treat "the file parses as a valid image" as sufficient proof that a file is safe.** Image format validation and code-execution safety are orthogonal concerns — a file can satisfy both a strict image parser and a script interpreter simultaneously, since most image formats support arbitrary metadata fields that are never inspected for embedded scripting syntax.
- **Re-encode uploaded images through a trusted image-processing library** (resizing, recompressing, or converting format) rather than merely validating and then storing the original bytes untouched. Re-encoding strips EXIF metadata and any other non-pixel-data content, destroying the embedded payload regardless of how well it mimics a valid image.
- **Never serve uploaded files with execution privileges from the directory they're stored in**, as emphasized throughout this series — this remains the single control that would have fully prevented this lab's exploit regardless of how convincing the polyglot file is, since a polyglot JPEG/PHP file is harmless if the web server never interprets `.php` files from that location as scripts.
- **Strip or ignore all file extensions supplied by the client**, storing files under a server-generated name with a server-chosen extension based on genuinely detected content type — this removes the attacker's ability to request the file back with a `.php` extension at all.

## Lessons Learned

- This lab represents the most sophisticated bypass in the series: Labs 1–5 all exploited some gap between *what a filter checked* and *what the server actually did* (trusting a header, mishandling path decoding, an incomplete blacklist, null-byte truncation). This lab instead exploits a gap in the *filter's underlying assumption* — that "valid image" and "safe to serve" are the same property. They are not, because image formats are explicitly designed to carry arbitrary auxiliary metadata.
- Polyglot files are a recurring technique well beyond file upload labs — the same principle (a single byte sequence that is valid under two different parsers) underlies polyglot payloads used to bypass antivirus signature matching, GIFAR-style Java/image polyglots, and ZIP/JPEG polyglots used to smuggle payloads past content inspection. Any time a security control relies on "parses as format X," consider whether the same bytes could also parse as something dangerous.
- Practically, when an upload endpoint successfully rejects both a raw malicious file and simple metadata-tampering tricks, embedding the payload inside a genuinely valid file of the required format using a tool like `exiftool` (for images) should be the next technique attempted before assuming the upload function is unexploitable.

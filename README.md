<p align="center">
  <img src="assets/logo/securepdf-mark.svg" width="96" height="96" alt="SecurePDF logo">
</p>

<h1 align="center">SecurePDF</h1>

<p align="center">
  <b>A privacy-first PDF toolkit for Windows: 17 tools, fully offline, being prepared for open-source release.</b>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.8%20release%20candidate-0D59BF">
  <img alt="Licence" src="https://img.shields.io/badge/licence-AGPL--3.0--only-blue">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20x64-lightgrey">
  <img alt="Automated tests" src="https://img.shields.io/badge/automated%20tests-473%20passed-brightgreen">
</p>

> [!IMPORTANT]
> **Release status: 1.0.8 Release Candidate. Not yet available for download.**
> SecurePDF is being prepared for public open-source distribution under the GNU
> Affero General Public License v3 (AGPL-3.0-only). The installer and its
> complete corresponding source code are **not yet publicly available**. They are
> pending final release validation: clean-machine user acceptance testing,
> trusted code signing and final licensing checks. Both will be published
> together on this repository's Releases page once validation is complete.
> See [Release status and roadmap](docs/release-status.md).

---

SecurePDF edits, organises, compresses, inspects and secures PDF files **entirely
on your own computer**. It has no cloud processing, no account, no adverts and no
telemetry. It runs as a native Windows desktop application with everything it
needs built in.

<p align="center">
  <img src="assets/screenshots/home.png" width="860" alt="SecurePDF home screen showing all 17 tools grouped into Edit, Organize, Optimize, Security Suite and Information">
</p>

## Highlights

- **17 PDF tools in one app.** Edit, watermark, merge, split, rearrange, rotate,
  delete, insert and extract pages, compress, inspect, encrypt, unlock, strip
  metadata, view document information and extract images.
- **Local by design.** Every operation runs on your PC. Files are never uploaded.
- **Built-in Security Suite.** A plain-English PDF Inspector that flags
  JavaScript, auto-run actions, embedded files and other risky content, plus
  AES-256 protection and a guided Secure Transfer workflow.
- **Hardened local architecture.** The app is reachable only from your own
  machine through a per-launch session token. Secrets are protected with Windows
  DPAPI, and temporary files are cleaned up automatically.
- **Your originals are never modified.** Every result is saved as a new file.
- **Open source, release in preparation.** SecurePDF is being prepared for
  public distribution under the GNU AGPL v3 (AGPL-3.0-only). Its source code will
  be published together with the installer.

## Screenshots

All screenshots show the real SecurePDF 1.0.8 release-candidate interface, using
**synthetic sample documents** generated for this purpose. See
[how they were captured](assets/screenshots/README.md).

| Visual PDF editor | PDF Inspector (security report) |
|---|---|
| <img src="assets/screenshots/editor.png" alt="Edit PDF workspace with page thumbnails and editing toolbar"> | <img src="assets/screenshots/inspector.png" alt="PDF Inspector report flagging JavaScript and an automatic action in a synthetic sample"> |
| **Merge PDF:** arrange pages across files | **Rearrange Pages:** drag and drop |
| <img src="assets/screenshots/merge.png" alt="Merge PDF page arrangement across two synthetic documents"> | <img src="assets/screenshots/rearrange.png" alt="Rearrange Pages grid of page thumbnails"> |
| **PDF Information** | **Settings:** optional VirusTotal, off by default |
| <img src="assets/screenshots/info.png" alt="PDF Information table for a synthetic report"> | <img src="assets/screenshots/settings.png" alt="Settings page showing VirusTotal scanning disabled"> |

## Features

| Category | Tools |
|---|---|
| **Edit** | Edit PDF (add and edit text, whiteout, highlight, images) · Watermark (text or image) |
| **Organize** | Merge PDF · Split PDF · Rearrange Pages · Rotate Pages · Delete Pages · Insert Pages · Extract Pages |
| **Optimize** | Compress PDF (lossless, medium and strong presets) |
| **Security Suite** | PDF Inspector · Secure Transfer · Password Protect (AES-256) · Unlock PDF · Remove Metadata |
| **Information** | PDF Information · Extract Images |

The app also includes a built-in PDF viewer, an optional "Open with SecurePDF"
file association, diagnostics with an exportable support bundle, and an offline
user guide in English and Bahasa Melayu. Full details are in
[docs/features.md](docs/features.md).

> [!WARNING]
> **Know the limits before handling sensitive documents.** Whiteout is a visual
> editing feature, not secure redaction. The PDF Inspector is not a malware
> detection engine. A SHA-256 fingerprint verifies integrity against a trusted
> reference but does not authenticate the sender. Read the
> [Known limitations](docs/features.md#known-limitations) before relying on
> SecurePDF for sensitive work.

## Privacy and security at a glance

| | |
|---|---|
| Processing | 100% local, using the MuPDF engine through PyMuPDF |
| Network | None by default. The only network feature, VirusTotal lookup, is opt-in and uses your own key |
| Telemetry | None. No analytics, no "phone home", no account |
| Local server | Bound to `127.0.0.1` on a random port; per-launch session token; Host and Origin checks |
| Secrets at rest | Encrypted with Windows DPAPI (user scope) |
| Temporary files | Per-job folders deleted after download, at shutdown and by an hourly sweep |
| Logs | Never contain file contents, passwords, keys or tokens |

Read more in [docs/privacy-security.md](docs/privacy-security.md).

## System requirements

- Windows 10 (version 1803 or later) or Windows 11, 64-bit (x64)
- Microsoft Edge WebView2 Runtime (included with current Windows)
- .NET Framework 4.7.2 or later (included with Windows 10 1803+ and Windows 11; the installer checks for it)
- Administrator rights to install (per-machine install)
- About 110 MB of disk space for the application

Details: [docs/system-requirements.md](docs/system-requirements.md).

## Documentation

| Document | Contents |
|---|---|
| [User guide](docs/user-guide.md) | Installing, opening PDFs and using every tool |
| [Features](docs/features.md) | What each of the 17 tools does, and its [known limitations](docs/features.md#known-limitations) |
| [Architecture](docs/architecture.md) | High-level system design |
| [Privacy and security](docs/privacy-security.md) | How SecurePDF protects your files |
| [System requirements](docs/system-requirements.md) | Supported Windows versions and prerequisites |
| [Release status and roadmap](docs/release-status.md) | Validation progress and future plans |
| [Changelog](CHANGELOG.md) | Version history |

## Technology

Python · FastAPI · PyMuPDF (MuPDF) · pywebview with Microsoft Edge WebView2 ·
Bootstrap · PDF.js · Windows DPAPI · WiX Toolset MSI · pytest

## Quality

- **Automated test suite:** 473 tests passed, 0 failed, on the 1.0.8 release
  candidate (development machine, 20 December 2026).
- **Release validation:** clean-machine user acceptance testing on fresh Windows
  installations is **pending**. See [docs/release-status.md](docs/release-status.md).

## Licence

SecurePDF is free software: you can redistribute it and/or modify it under the
terms of the **GNU Affero General Public License, version 3 only**
(AGPL-3.0-only), as published by the Free Software Foundation. See
[LICENSE](LICENSE).

SecurePDF is distributed in the hope that it will be useful, but **without any
warranty**; without even the implied warranty of merchantability or fitness for
a particular purpose.

Third-party components keep their own licences. The full third-party notices
and the complete corresponding source code will be published with the installer.

## Developer

**Muhammad Syahir Zulkurnain**: design, development, testing and packaging.

Copyright © 2026 Muhammad Syahir Zulkurnain.

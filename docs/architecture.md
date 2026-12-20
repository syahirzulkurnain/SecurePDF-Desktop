# System architecture

SecurePDF is a **local web application wrapped in a native Windows window**. A
small web server runs inside the application, reachable only from the same
computer, and the desktop window displays its pages. This design gave a
fully tested web core a desktop interface without a rewrite.

## Overview

```
┌──────────────────────── SecurePDF desktop application ────────────────────────┐
│                                                                               │
│  Native window (pywebview → Microsoft Edge WebView2)                          │
│        │  creates a fresh session token at every launch                       │
│        ▼                                                                      │
│  Local web server: FastAPI on 127.0.0.1, random port                          │
│        │                                                                      │
│        ├── Session and loopback guard   token cookie + Host/Origin checks     │
│        ├── Routes                       thin HTTP handlers per tool           │
│        ├── Operations                   pure PDF logic (PyMuPDF / MuPDF)      │
│        ├── Templates                    server-rendered pages (Jinja2)        │
│        └── Static assets                Bootstrap, PDF.js, editor (bundled)   │
│                                                                               │
│  Embedded Python runtime: no separate Python installation needed              │
└───────────────────────────────────────────────────────────────────────────────┘
   Settings → %APPDATA%\SecurePDF          Jobs and logs → %LOCALAPPDATA%\SecurePDF
```

## Layers

| Layer | Responsibility |
|---|---|
| **Desktop shell** | Opens the native window, enforces a single running instance, and routes "Open with SecurePDF" requests into the existing window. |
| **Session guard** | Rejects any request without the per-launch session cookie, and any Host or Origin that is not loopback. |
| **Routes** | Thin handlers: save the upload into a job folder, call an operation, render the result. Errors are shown as friendly messages, never stack traces. |
| **Operations** | One pure module per tool, with no web code. This is the only layer that uses the PDF engine, so each operation is independently testable. |
| **Jobs** | A per-job temporary folder, validated uploads, and automatic cleanup. |
| **Settings** | User settings in the roaming profile; API keys encrypted with Windows DPAPI. |

## A consistent extension model

Every tool follows the same four-part pattern:

1. A **registry entry** (name, icon, description, category). It drives the home
   screen, the menu and routing.
2. An **operation**: a pure function that does the PDF work.
3. A **template**: the tool's options form.
4. A **route**: a short handler connecting the three.

New tools slot in without touching the rest of the system. There is
deliberately no runtime plug-in mechanism, for security reasons.

## Technology stack

| Layer | Technology |
|---|---|
| Language and runtime | Python; the installer embeds the official Windows embeddable CPython 3.14 (x64) |
| Web core | FastAPI, Starlette, Uvicorn, Jinja2 |
| PDF engine | PyMuPDF (MuPDF) |
| Desktop shell | pywebview with Microsoft Edge WebView2 |
| Front end | Bootstrap 5, Bootstrap Icons, SortableJS, PDF.js; all bundled, no CDN |
| Secrets at rest | Windows DPAPI |
| Packaging | WiX Toolset MSI, Authenticode-signed launchers and installer |
| Testing | pytest, with generated synthetic PDF fixtures |

## Packaging

- The installer is a single, self-contained **MSI** that installs per machine
  into `C:\Program Files\SecurePDF`. It needs no Python and no internet.
- The application folder is **read-only at runtime**. All changing data lives in
  the user profile.
- Upgrades replace the previous version in place and keep your settings.
  Downgrades are refused.
- Every build produces a component manifest with each component's declared
  licence, and a SHA-256 checksum of the installer.

## Design principles

1. Files never leave the computer; processing is local.
2. No telemetry, no background network; only the opt-in VirusTotal feature.
3. The application never writes to its install folder.
4. Source files are never modified; outputs are always new files.
5. Temporary job files do not outlive the session.
6. Secrets are never stored in plain text.
7. No stack traces or internal errors are shown in the interface.
8. Every distributed build ships its licence files and is accompanied by its
   complete corresponding source code.

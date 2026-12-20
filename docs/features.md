# Features

SecurePDF 1.0.8 has **17 PDF tools** in five groups. Every tool runs fully
offline on your own computer. Your original file is never modified: each result
is saved as a new file.

## Edit

| Tool | What it does |
|---|---|
| **Edit PDF** | A visual page editor. Add new text, edit existing text, white out content, highlight, and place images. Changes are saved to a new file. |
| **Watermark** | Stamp text or an image on every page, with adjustable opacity. |

![Edit PDF workspace](../assets/screenshots/editor.png)

## Organize

| Tool | What it does |
|---|---|
| **Merge PDF** | Combine several PDFs and arrange their pages, mixing pages freely across files, before saving. |
| **Split PDF** | Split a PDF into separate files by page ranges, or one file per page. |
| **Rearrange Pages** | Drag and drop page thumbnails into a new order. |
| **Rotate Pages** | Rotate individual pages or the whole document. |
| **Delete Pages** | Remove selected pages. |
| **Insert Pages** | Insert another PDF at a chosen position. |
| **Extract Pages** | Save selected pages as a new PDF. |

![Merge PDF](../assets/screenshots/merge.png)

## Optimize

| Tool | What it does |
|---|---|
| **Compress PDF** | Three presets: **lossless** (structural clean-up only), **medium** (images reduced to 150 DPI, JPEG quality 75) and **strong** (96 DPI, quality 60). |

## Security Suite

| Tool | What it does |
|---|---|
| **PDF Inspector** | A local, rule-based scan of the PDF's structure. In plain English, it reports JavaScript, actions that run automatically on opening, launch and remote-go-to actions, embedded files, interactive and XFA forms, external links, metadata and encryption status. It also shows a SHA-256 fingerprint and an overall verdict. |
| **Secure Transfer** | *Send:* compresses the PDF, encrypts it with AES-256 using a generated strong password, computes a SHA-256 fingerprint and writes a recipient note that never contains the password. *Receive:* checks the fingerprint, then decrypts. |
| **Password Protect** | Encrypt a PDF with AES-256 using a password you choose. |
| **Unlock PDF** | Remove a password you already know. |
| **Remove Metadata** | Clear the document information (author, title, subject, creator) and embedded XMP metadata. |

![PDF Inspector](../assets/screenshots/inspector.png)

## Information

| Tool | What it does |
|---|---|
| **PDF Information** | Pages, file size, page sizes, PDF version, encryption and metadata. |
| **Extract Images** | Save every embedded image as a separate file. |

## Application features

- **Built-in viewer.** Open a PDF from the home screen, read it, and hand it
  straight to any tool without uploading it again.
- **Native desktop window**, single instance. Opening a second PDF brings the
  existing window forward.
- **Optional "Open with SecurePDF"** entry for PDF files, chosen at install
  time. Your default PDF application is not changed.
- **Optional desktop shortcut**, which can be declined at install time.
- **Diagnostics** (Settings → Diagnostics): version and component information
  and an exportable support bundle with secrets removed.
- **In-app update** (Settings → Update SecurePDF): installs a newer SecurePDF
  installer, but only if it is signed by the same certificate as the installed
  version and has a higher version number.
- **Administrator pre-configuration** for organisations: a read-only
  `defaults.json` can lock settings and hide tools.
- **Offline user guide** in English and Bahasa Melayu, opened inside the app.

## Optional online feature: VirusTotal

VirusTotal (Public API v3, using your own key) is the **only** feature that uses
the network. It is **off by default** and runs only after you enable it in
Settings **and** click a VirusTotal action in the PDF Inspector.

- *Hash lookup* sends only the file's SHA-256 fingerprint, never the file.
- *Upload* sends the whole file to VirusTotal, a third-party service, where it
  may be shared with VirusTotal's partners. Do not upload confidential documents.
- VirusTotal's free Public API is rate-limited and permitted for personal,
  non-commercial use only. Business use requires a VirusTotal Premium licence.

## Known limitations

SecurePDF is a practical document toolkit, and some of its features have firm
limits. Read these before relying on SecurePDF for sensitive work.

- **Whiteout is not redaction.** Whiteout in Edit PDF is a visual editing
  feature that draws an opaque box over the page. It is not secure redaction,
  and the text, images or data underneath may remain in the file and be
  recoverable. Do not use it to remove sensitive information.
- **The PDF Inspector is not a malware detection engine.** It identifies
  potentially risky PDF characteristics, such as JavaScript, automatic actions
  and embedded files, through a rule-based structural check. It does not detect
  malware, analyse exploits or prove that a file is safe.
- **A SHA-256 fingerprint verifies integrity, not identity.** Secure Transfer's
  fingerprint helps confirm that a file matches a trusted reference value
  received through a separate, trusted channel. It does not authenticate the
  sender's identity.

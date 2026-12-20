# Privacy and security design

SecurePDF is built so that your documents stay on your computer.

## Privacy

- **Local processing.** Every PDF operation runs on your PC using the MuPDF
  engine. Files are never uploaded for processing.
- **No telemetry.** There are no analytics, no usage tracking, no account and
  no "phone home".
- **No external web resources.** All interface libraries (Bootstrap, PDF.js and
  others) are bundled with the app; nothing is loaded from the internet.
- **One optional online feature.** VirusTotal scanning in the PDF Inspector is
  **off by default**, uses your own API key, and runs only when you click a
  VirusTotal action. A hash lookup sends only the file's SHA-256 fingerprint.
  An upload sends the whole file to VirusTotal, where it may be shared with
  their partners, so never upload confidential documents. Organisations can lock
  this feature off.

### Where your data lives

| Data | Location | Lifetime |
|---|---|---|
| Settings | `%APPDATA%\SecurePDF\settings.json` | Until you remove them; kept on uninstall |
| Temporary job files | `%LOCALAPPDATA%\SecurePDF\jobs\` | Deleted after download, at shutdown, and by an hourly sweep |
| Logs | `%LOCALAPPDATA%\SecurePDF\logs\` | Rotating, 5 files × 2 MB |

Logs record operations and errors but **never** file contents, passwords, API
keys or session tokens.

## Security

### The local server is not exposed

- The built-in server listens only on **`127.0.0.1`** (this computer), on a
  random port chosen at each launch. It is not reachable from the network.
- **Per-launch session token.** The desktop window receives a fresh secret at
  every launch and exchanges it for an HttpOnly, SameSite=Strict session cookie.
  Every other request without that cookie is refused, so other programs and
  web pages on the same computer cannot drive SecurePDF.
- **Host and Origin validation.** Only loopback hosts and origins are accepted,
  as a defence against DNS-rebinding attacks.
- The token never appears in logs and is never sent as a referrer.

### Secrets at rest

- The optional VirusTotal API key is encrypted with **Windows DPAPI** (user
  scope) and is never stored in plain text.

### Safe document handling

- Uploads are validated before processing and stored in a per-job folder.
- **Original files are never modified.** Every result is a new file.
- The **PDF Inspector** analyses a document's structure locally, without
  executing it, and explains risks such as JavaScript, automatic actions,
  launch actions and embedded files in plain English.
- **Password Protect** and **Secure Transfer** use **AES-256** encryption.
  Secure Transfer generates a strong random password and a SHA-256 fingerprint,
  and its recipient note never contains the password.

### Signed software and safe updates

- The application launchers and the installer are **Authenticode-signed**.
- The in-app updater accepts a package only if its signing certificate matches
  the installed version's and its version number is higher. The version is read
  from inside the installer, not from its file name.

> [!NOTE]
> The 1.0.8 release candidate is currently signed with a self-signed development
> certificate, so Windows reports it as untrusted. Trusted code signing is
> one of the remaining release gates. See [release-status.md](release-status.md).

## Reporting a security issue

Once the repository is public, please report suspected vulnerabilities
privately through GitHub's **"Report a vulnerability"** feature (Security tab)
rather than in a public issue.

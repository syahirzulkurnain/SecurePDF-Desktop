# Release status and roadmap

## Current status: 1.0.8 Release Candidate

SecurePDF is being prepared for public open-source distribution under the GNU
Affero General Public License v3 (AGPL-3.0-only). Version 1.0.8 is the first
version prepared for that release, and a release candidate has been built and
tested on the development machine.

The **installer and its complete corresponding source code are not yet publicly
available**. They remain pending final release validation and will be published
together once every pending item below is complete.

| Item | Status |
|---|---|
| Application features (17 tools) | Complete |
| Automated test suite | **473 passed, 0 failed** (release candidate, development machine, 20 December 2026) |
| Release-candidate installer built and checked locally | Done: contents, licence files, checksum and signature verified |
| Open-source licensing (AGPL-3.0-only) and third-party notices | Prepared; final review in progress |
| Proprietary third-party files removed from the installer | Done in 1.0.8 |
| Clean-machine user acceptance testing (fresh Windows 10 and 11, upgrade, uninstall, standard user, ARM64) | **Pending** |
| Trusted code signing (the release candidate uses a self-signed development certificate) | **Pending** |
| Confirmation of the exact upstream MuPDF source revision used by the PDF engine, for the corresponding-source package | **Pending** |
| Final release build | **Pending** (made after the items above) |
| Publication of the installer, checksums, third-party notices and full corresponding source | **Pending** (all published together) |

Release dates are not announced. The installer will be published only when every
pending item is complete, and never without its corresponding source code.

## What a release will include

- `SecurePDF-<version>.msi`: the Windows installer
- `SecurePDF-<version>.msi.sha256`: its checksum
- A component manifest listing every bundled component and its licence
- Third-party notices and licence texts
- The complete corresponding source code of SecurePDF and its AGPL-licensed
  components, as required by the GNU AGPL v3

## Roadmap

These are directions under consideration, not commitments.

**Near term**
- Complete release validation and publish 1.0.8.
- Trusted code signing for the installer and application.
- Publish the full application source code and build instructions in this
  repository.

**Future possibilities**
- New Security Suite tools: digital signatures, redaction and OCR.
- A command-line / batch edition built on the same operations layer.
- Further interface languages.

**Out of scope for now**
- macOS and Linux versions.
- Cloud processing or online accounts, which would conflict with the
  local-only design.

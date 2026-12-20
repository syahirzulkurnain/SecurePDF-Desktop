# Changelog

All notable changes to SecurePDF. Format:
[Keep a Changelog](https://keepachangelog.com/); versioning:
[Semantic Versioning](https://semver.org/).

Versions before 1.0.8 were private releases for internal use and were not
published.

## [1.0.8] - Release candidate (pending final release validation)

The first public, open-source release.

### Changed
- **Licence:** SecurePDF is now free software under the GNU Affero General
  Public License v3 (AGPL-3.0-only). The installer includes the licence, the
  project notice, third-party notices and every third-party licence text.
- The application footer shows the copyright notice, the licence, the absence of
  warranty and where the licence text is installed.
- The installer's Add/Remove Programs entry links to this repository.
- The installer now requires .NET Framework 4.7.2 or later (included with
  Windows 10 1803+ and Windows 11) and explains this if it is missing.
- All runtime dependencies are pinned to exact versions, and the build fails if
  the installer contents differ from them.

### Removed (from the installer only; no functional change)
- 96 Microsoft .NET support files that a dependency bundled under a proprietary
  licence. Windows' own .NET Framework provides them; they were never loaded.
- Development-only files: source maps, a demo document, dependency test suites,
  developer headers and unused launcher programs.

### Fixed
- The signing certificate supplied alongside the installer is now exported from
  the installer's own signature, so the two always match.

### Security
- The build refuses to produce a distributable installer if the licence files
  are incomplete, or if any build-machine path is found inside it.

## [1.0.7] - 2026-08-20 (private)
- First build whose in-app update path was verified end to end on a real
  installation: upgrade in place, a single Add/Remove Programs entry, settings
  preserved.

## [1.0.6] - 2026-08-20 (private)
### Fixed
- In-app updates now request administrator permission while the window is still
  open. Declining leaves SecurePDF open and unchanged.

## [1.0.4] - 2026-08-20 (private)
### Fixed
- In-app updates now stage the package in a location that Windows Installer
  accepts.

## [1.0.2] - 2026-08-20 (private)
### Added
- Update SecurePDF from inside the app (Settings → Update SecurePDF), with no
  uninstall and settings preserved.
### Security
- An update is accepted only when it is signed by the same certificate as the
  installed version and has a higher version number, read from inside the
  installer.

## [1.0.1] - 2026-08-20 (private)
### Changed
- Unified branding: one logo drives the application icon, installer, Start
  menu, shortcuts, taskbar and in-app logo.
### Added
- Optional desktop shortcut.
### Fixed
- The Help button now opens the user guide inside the application window.

## [1.0.0] - 2026-07-23 (private)
### Added
- Administrator pre-configuration (`defaults.json`): lock settings and hide tools.
- Diagnostics page and exportable support bundle (secrets removed).
- Per-release component manifest and installer checksum.

## [0.10.0] - 2026-07-23 (private)
### Added
- Windows installer (MSI) with an embedded Python runtime: no Python, internet or
  setup needed. Start-menu shortcut, icon and optional "Open with SecurePDF".
- Code-signed launchers and installer.

## [0.9.0] - 2026-07-18 (private)
### Added
- Built-in PDF viewer (PDF.js, fully offline), with one-click hand-off to tools.
- Opening a PDF file directly with SecurePDF.

## [0.8.0] - 2026-07-17 (private)
### Added
- Native desktop window (Microsoft Edge WebView2) with single-instance behaviour.

## [0.7.0] - 2026-07-17 (private)
### Added
- Security foundations: per-user data locations, DPAPI-encrypted secrets,
  loopback session hardening with a per-launch token, rotating logs.

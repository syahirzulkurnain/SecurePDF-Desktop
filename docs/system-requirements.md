# System requirements

| Requirement | Details |
|---|---|
| **Operating system** | Windows 10 (version 1803 or later) or Windows 11, 64-bit (x64) |
| **Microsoft Edge WebView2 Runtime** | Draws the application window. Included with current Windows 10 and 11. |
| **.NET Framework** | Version 4.7.2 or later. Included with Windows 10 version 1803 and later and with Windows 11. The installer checks for it and explains what to do if it is missing. |
| **Permissions** | Administrator rights to install (per-machine install). The app itself runs as a normal user. |
| **Disk space** | About 110 MB for the application, plus room for the files you process |
| **Memory** | 8 GB RAM or more recommended for large or image-heavy documents |
| **Internet** | **Not required.** Only the optional VirusTotal feature uses the network. |
| **Python** | Not required. A private Python runtime is included. |

## Notes

- **Windows on ARM64:** the installer targets x64 and is expected to run under
  Windows' x64 emulation. This is part of the pending release validation and has
  not yet been confirmed on ARM64 hardware.
- **macOS and Linux** are not supported. SecurePDF relies on Windows features
  such as DPAPI and WebView2.
- Uninstalling SecurePDF removes the application but keeps your settings in
  `%APPDATA%\SecurePDF`, so a reinstall picks them up.

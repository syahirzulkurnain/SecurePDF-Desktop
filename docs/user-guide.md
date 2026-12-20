# User guide

This guide covers installing SecurePDF and using its tools. The installed app
also has a full offline guide in English and Bahasa Melayu, opened from the
**Help** button.

> [!IMPORTANT]
> The installer is not yet published. The steps below describe how installation
> will work once the 1.0.8 release passes final validation.

## 1. Install

1. Download `SecurePDF-<version>.msi` and its `.sha256` file from this
   repository's **Releases** page.
2. *(Recommended)* Check that the download is intact. In PowerShell:
   ```powershell
   Get-FileHash .\SecurePDF-1.0.8.msi -Algorithm SHA256
   ```
   The value must match the published `.sha256` file.
3. Run the MSI and accept the Windows administrator prompt.
4. Choose the optional features:
   - **Desktop shortcut**
   - **Open .pdf files with SecurePDF**: adds SecurePDF to "Open with" without
     changing your default PDF application.
5. SecurePDF installs to `C:\Program Files\SecurePDF` and appears in the Start
   menu.

If .NET Framework 4.7.2 or later is missing, the installer stops and says so.
Install it through Windows Update, then run the installer again.

## 2. Start SecurePDF

Open **SecurePDF** from the Start menu or the desktop shortcut. It opens in its
own window. If it is already running, starting it again brings the existing
window to the front.

## 3. Open and view a PDF

On the home screen, use **Open a PDF**: choose a file, then select **View**.
The built-in viewer shows the document, and the buttons above it
(**Use this file with**) send it straight to Edit PDF, Watermark, Rotate,
Delete, Extract, Rearrange, the PDF Inspector or Secure Transfer.

If you enabled the file association, you can also right-click a PDF in File
Explorer and choose **Open with → SecurePDF**.

## 4. Use a tool

1. Pick a tool from the home screen or the **Tools** menu.
2. Choose your PDF (or several, for Merge).
3. Set the options, for example the compression level or page ranges.
4. Select **Process** (or the tool's save button) and download the result.

Your original file is never changed. Temporary working copies are deleted
automatically after you download the result.

### Tips for specific tools

- **Edit PDF:** use the toolbar to select, add text, edit existing text, white
  out, highlight or add an image. Undo and redo are available. Select
  **Save New File** when you are finished.
- **Merge PDF / Rearrange Pages:** drag the page thumbnails into the order you
  want, then save.
- **Compress PDF:** *Lossless* keeps image quality; *Medium* (recommended) and
  *Strong* reduce image resolution for smaller files.
- **PDF Inspector:** read the verdict at the top, then each finding. A red
  finding (such as JavaScript or an automatic action) means you should only
  open the file if you trust its source.
- **Secure Transfer:** *Send* produces an encrypted PDF, a strong password and
  a recipient note. Send the password through a **different channel** from the
  file. The recipient uses *Receive* to verify the fingerprint and decrypt.
- **Password Protect / Unlock PDF:** encrypt with your own password, or remove a
  password you already know.

## 5. Settings

- **VirusTotal (optional, off by default):** to use it, create a free VirusTotal
  account, copy your API key into Settings and select **Enable VirusTotal**.
  Remember that uploads share the file with VirusTotal, and that the free API is
  for personal, non-commercial use only.
- **Diagnostics:** shows version information and can export a support bundle
  (logs and settings with secrets removed) to attach to a bug report.

## 6. Update

Download the newer MSI from the Releases page and either run it directly or use
**Settings → Update SecurePDF** inside the app. Your settings are kept. The
in-app updater only accepts a newer version signed with the same certificate
as the installed one.

## 7. Uninstall

Use **Settings → Apps → Installed apps** (or Add/Remove Programs) and remove
**SecurePDF**. Your settings in `%APPDATA%\SecurePDF` are kept so a reinstall
picks them up; delete that folder if you want to remove them too.

## Troubleshooting

| Problem | What to do |
|---|---|
| The window does not appear, or is blank | SecurePDF needs the Microsoft Edge WebView2 Runtime. Restart the PC; if the problem continues, install or repair WebView2. |
| Installer says .NET Framework 4.7.2 is required | Install the latest .NET Framework 4.x through Windows Update, then run the installer again. |
| Windows SmartScreen or antivirus warns about the installer | Check the SHA-256 checksum against the Releases page. See the release notes for the signing status of each release. |
| Something else goes wrong | Open **Settings → Diagnostics**, export a support bundle and attach it to a GitHub issue. Never attach confidential documents. |

# Another Project — Downloads

Another Project is a project-based code editor for Java and Apex, with a built-in AI assistant,
live preview and Salesforce tools.

This repository holds the **downloads only**. Get the latest build from the
[**Releases**](https://github.com/MilkicDaniel/Another-Project-Downloads/releases/latest) page.

## Install

**Windows 10/11 (x64):** download `Another-Project-Setup-2026.12.17-r1.exe` and run it. It needs the WebView2
Runtime and .NET Framework 4.8 (normally already present). The installer is not code-signed, so Windows may show
"Windows protected your PC" — choose **More info → Run anyway**.

**macOS (Apple Silicon):** download `Another-Project-macOS-2026.12.17-r1.zip`, unzip it, and move
**Another Project.app** to Applications. It is signed ad-hoc, so the first time macOS blocks it: open it once, then
go to **System Settings → Privacy & Security → Open Anyway** (or run
`xattr -dr com.apple.quarantine "/Applications/Another Project.app"`).

Checksums for each release are in its `Another-Project-SHA256SUMS-<version>.txt`.

The Windows and macOS builds are in testing.

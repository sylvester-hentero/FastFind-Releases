# FastFind — Official Windows Releases

[![Download Page](https://img.shields.io/badge/Download%20Page-sylvester--hentero.github.io-2563eb?style=for-the-badge)](https://sylvester-hentero.github.io/FastFind-Releases/)
[![Latest Release](https://img.shields.io/github/v/release/sylvester-hentero/FastFind-Releases?label=Latest%20Version&style=for-the-badge&color=0f766e)](https://sylvester-hentero.github.io/FastFind-Releases/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078d4?style=for-the-badge)](https://sylvester-hentero.github.io/FastFind-Releases/)
[![Telemetry](https://img.shields.io/badge/Telemetry%20%26%20Ads-Zero-16a34a?style=for-the-badge)](https://sylvester-hentero.github.io/FastFind-Releases/)

**FastFind** is a fast, lightweight, all-in-one Windows 10/11 desktop utility combining **instant NTFS file search**, **multi-criteria duplicate finding**, **interactive disk usage analysis**, and a **transparent, safety-first Windows Optimizer & Cleaner** — with zero ads, zero telemetry, and zero paywalls.

> **Note:** This repository hosts **official compiled Windows releases and tester downloads only** — no application source code is published here.

---

## Download FastFind

### **[Open the Clean Download Page →](https://sylvester-hentero.github.io/FastFind-Releases/)**

The download page automatically displays the latest version with direct download buttons for each Windows package (or browse all versions on the [GitHub Releases](https://github.com/sylvester-hentero/FastFind-Releases/releases/latest) page):

| Package | File Pattern | Best For |
| :--- | :--- | :--- |
| **Portable (ZIP)** | `FastFind-v*-Windows-x64-Portable.zip` | **Testers & USB / No-Install** — unzip anywhere and run `FastFind.exe` directly. |
| **Windows Installer (NSIS)** | `FastFind_*_x64-setup.exe` | **Standard Desktop Install** — adds Start Menu shortcut, no admin required to install. |
| **Enterprise Installer (MSI)** | `FastFind_*_x64_en-US.msi` | **MSI / IT Deployment** — standard Windows Installer package. |
| **Checksums** | `SHA256SUMS.txt` | Verify file integrity via `Get-FileHash` in PowerShell. |

### Automatic Update Notifications
Starting with **v0.15.0**, FastFind automatically checks this repository on startup (and via **Settings → Check for Updates**) and displays a non-intrusive banner whenever a newer build is published, with one-click links to download the Portable ZIP, Installer, or Release Notes.

---

## Key Features

### 1. Instant File & Content Search
- **Sub-20 ms Instant Search:** Direct NTFS Master File Table (`$MFT`) scanning + real-time USN Change Journal live updates when run as Administrator (with automatic parallel folder-walk fallback for standard users, USB drives, mapped network drives, and UNC NAS shares).
- **Smart Search Noise Filtering:** Defaults to **Clean** mode (hides `.lnk`, `.dll`, `.bin`, `AppData`, `Windows`, and `node_modules` clutter while keeping your files front and center) with 1-click switching to **Personal Files**, **Developer**, or **Everything (Raw)** (`Alt+E`).
- **Full-Text Content Search:** Search inside plain text, Office documents (`.docx`, `.xlsx`, `.pptx`), and PDFs (`content:"search phrase"`) with inline snippets.
- **Rich Previews & Batch Rename Studio:** Instant `Space` Quick Look, resizable docked Preview Pane (`Alt+P`), thumbnail grid views, native Windows drag-and-drop, and `F2` Batch Rename with live collision checking and 1-click Undo.

### 2. Multi-Criteria Duplicate Finder
- Zero-waste staged pipeline (`size` → partial `xxh3_128` → full `xxh3_128` / `BLAKE3` with persistent hash caching) + perceptual image similarity (`dHash`).
- OneDrive cloud-placeholder protection, 7 smart Auto-Select rules, and BLAKE3-verified NTFS hard-link replacement.

### 3. Disk Usage Analyzer
- Instant logical & on-disk allocated directory sizing (respecting NTFS compression and hard-links), expandable tree-table, and 60 fps HiDPI interactive treemap.

### 4. Windows Optimizer & Cleaner Suite
- **Honest PC Health Check:** Transparent overview of reclaimable junk, startup load, verified registry orphans, and OS health — zero scareware, plus persistent **Lifetime Space Freed** history.
- **50+ Deep Safe Cleaners:** Windows Recycle Bin, Temp, Windows Update/Logs, `Windows.old` detection, GPU shader caches, Chrome/Edge/Brave/Vivaldi/Opera/Arc/Firefox/LibreWolf caches (never touches bookmarks or passwords), Teams/Slack/Spotify/Discord/Steam/Epic/VS Code caches, Running-Browser Guard, and custom clean/exclude folders.
- **Free Software Updater (`winget`):** Scan & update installed apps silently via Microsoft's official catalog with Skip/Pin overrides.
- **Startup, App Sleeper, Services & Browser Extensions:** Reversible startup manager, **App Sleeper** for heavy background apps, third-party **Windows Services Manager** (with automatic snapshot & 1-click restore), and cross-browser extension audit.
- **Windows Privacy, Ads & UX Tweaks:** 12 plain-English, 100% reversible tweaks (Classic Win 11 right-click menu, disable Start ads/Bing search/Advertising ID, show file extensions, Game Mode, Flush DNS, Ultimate Power Plan) with 1-click Reset All.
- **Safe Registry Hygiene:** Verified orphans only, with mandatory automatic UTF-16LE `.reg` backups and 1-click Restore.
- **OS & Storage Pro Tools:** WinSxS DISM cleanup, CompactOS, per-folder NTFS LZX/XPRESS compression, Restore Points & Shadow Copies manager, Drive Health & S.M.A.R.T. monitor, SSD-Aware Secure File Shredder, Scheduled Auto-Clean (`--auto-clean`), and Clean App & Windows Store Bloatware Uninstaller.

### 5. Customizable Interface
- Global **UI Scale (`90%` – `140%`)** adjustable live from the bottom status bar (`A-` / `110%` / `A+`), `Ctrl +` / `Ctrl -` / `Ctrl 0`, or **Settings → Appearance & Units**, plus System / Dark / Light themes.

---

## Quick Tips for Testers

- **Administrator Mode (Optional but Recommended):** Right-click `FastFind.exe` → **Run as administrator** (or click **Restart as Administrator** in the top banner) to unlock 1–3 second raw NTFS `$MFT` indexing, real-time USN updates, DISM/CompactOS, S.M.A.R.T. counters, and Restore Point management.
- **Windows SmartScreen Notice:** Because preview/tester builds are not yet EV code-signed, Windows Defender SmartScreen may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway** (you can verify the file hash against `SHA256SUMS.txt` first).
- **Reporting Feedback & Bugs:** Please open an [Issue](https://github.com/sylvester-hentero/FastFind-Releases/issues) with your Windows version, FastFind version, and steps to reproduce.

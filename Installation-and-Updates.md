# Installation & Automatic Updates

PulseDeck ships prebuilt installers for **Windows (x64)** and **macOS (Apple Silicon & Intel)** on the [GitHub Releases](https://github.com/davide108/pulsedeck/releases/latest) page.

---

## Downloading & Installing

### Windows (Windows 10 / 11 x64)

| File | Type | Best For |
|---|---|---|
| **`PulseDeck-Setup-1.2.0.exe`** | Standard NSIS Installer | Most users — creates Start Menu & Desktop shortcuts, registers uninstaller, and supports **automatic in-app updates** from Settings. |
| **`PulseDeck-1.2.0-portable.exe`** | Portable Executable | Running off a USB drive or without installing to Windows (checks for updates and opens the download link in your browser). |

> **Windows SmartScreen Bypass:** Because PulseDeck is currently unsigned, Windows Defender SmartScreen may show *"Windows protected your PC"* the first time you run the installer. Click **More info** → **Run anyway** to continue.

---

### macOS (macOS 12+ / Apple Silicon & Intel)

| File | Architecture |
|---|---|
| **`PulseDeck-1.2.0-mac-arm64.dmg`** (or `.zip`) | Apple Silicon (**M1 / M2 / M3 / M4**) |
| **`PulseDeck-1.2.0-mac-x64.dmg`** (or `.zip`) | **Intel** Macs |

1. Open the `.dmg` file matching your Mac and drag **PulseDeck** into **Applications**.
2. > **macOS Gatekeeper Bypass:** Because builds are currently unsigned and not notarized with an Apple Developer ID, macOS may block opening PulseDeck on first launch. Either:
   > - Attempt to open PulseDeck once, then go to **System Settings → Privacy & Security** and click **Open Anyway**, **or**
   > - Remove the quarantine attribute from Terminal after copying it into Applications:
   >   ```bash
   >   xattr -cr /Applications/PulseDeck.app
   >   ```

---

## Automatic Updates from GitHub Releases

<p align="center">
  <img src="https://raw.githubusercontent.com/davide108/pulsedeck/main/docs/screenshots/settings.png" alt="PulseDeck Software Updates in Settings" width="820" />
</p>

Starting with **v1.1.1+**, PulseDeck includes a built-in updater powered by `electron-updater` and GitHub Releases (`davide108/pulsedeck`).

### How Updates Work by Platform

- **Windows Installed App (`PulseDeck-Setup-*.exe`):**
  1. Open **Settings → Software Updates** (or leave **Check for Updates Automatically on Startup** enabled).
  2. Click **Check for Updates**. When a newer release is found on GitHub, PulseDeck shows the version badge and release notes.
  3. Click **Download & Install** to stream the update in-app with a live progress bar, speed, and byte counter.
  4. Once downloaded, click **Restart & Install** (or simply quit PulseDeck when ready — `autoInstallOnAppQuit` finishes the upgrade automatically).
- **Windows Portable & macOS Builds:**
  - Checks GitHub Releases (`api.github.com/repos/davide108/pulsedeck/releases/latest`) directly, displays the version & release notes, and provides a one-click **Download Update** button that opens the matching installer asset for your OS/architecture. (macOS unsigned apps cannot silently replace themselves via Squirrel.Mac without an Apple Developer certificate.)

---

## Where PulseDeck Stores Your Data

All library indexes, playlists, lyrics, play history, artwork thumbnails, and settings stay **100% local** inside Electron's `userData` folder:

- **Windows:** `%APPDATA%\pulsedeck\`
- **macOS:** `~/Library/Application Support/pulsedeck/`

Inside that directory:
- `library.db` (+ `-wal` / `-shm`) — SQLite database storing folders, track metadata, DSP analysis results, playlists, play history, lyrics, and settings.
- `artwork/` — Content-addressed (SHA-256) extracted album covers so identical covers across albums are stored only once.

Upgrading PulseDeck preserves all local data automatically without wiping your library, edits, or playlists.

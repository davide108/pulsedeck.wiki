# Troubleshooting & FAQ

### Windows says "Windows protected your PC" (SmartScreen)
PulseDeck installers are currently not signed with a paid Windows Authenticode EV certificate. Click **More info** and then **Run anyway**. You can verify the installer file integrity anytime against `SHA256SUMS.txt` attached to each [GitHub Release](https://github.com/davide108/pulsedeck/releases).

---

### macOS says PulseDeck cannot be opened or verified
Because macOS builds are currently unsigned and not notarized with an Apple Developer ID:
1. Try opening PulseDeck once, then open **System Settings → Privacy & Security** and click **Open Anyway**, **or**
2. Run this command in Terminal after moving PulseDeck into `/Applications`:
   ```bash
   xattr -cr /Applications/PulseDeck.app
   ```

---

### Why do songs automatically crossfade—or why did they stop crossfading?
Check the **Auto-Mix** button (`D`) on the bottom-right player bar (and the status badge at the top of Settings):
- **Auto-Mix OFF (default):** Normal sequential playback one track after another (`Shuffle` and `Repeat` work normally).
- **Auto-Mix ON:** PulseDeck schedules automatic DJ transitions between tracks using your **Up Next (Auto-Mix)** queue.

---

### How do I update PulseDeck?
- **Windows Installer (`PulseDeck-Setup-*.exe`, v1.1.1+):** Open **Settings → Software Updates** and click **Check for Updates**. When a new version appears, click **Download & Install**, then **Restart & Install**.
- **If upgrading from `v1.0.0` or `v1.1.0`:** Run **`PulseDeck-Setup-1.2.0.exe`** once from [Releases](https://github.com/davide108/pulsedeck/releases/latest) to install the working in-app updater; all future releases update directly inside Settings.
- **macOS & Portable builds:** Click **Check for Updates** in Settings, then click **Download Update** to grab the matching `.dmg` or `-portable.exe` from GitHub. Your library database and playlists remain intact across upgrades.

---

### Why are a deck's BPM or Sync buttons disabled?
- **BPM Sync (`SYNC`)** requires valid analyzed or tagged BPM values on **both Deck A and Deck B**. If one track is newly added and hasn't finished analyzing yet, wait a moment for the background DSP analyzer (check **Settings → Library & Background DSP Analyzer**) or set the BPM manually via **Track Info (`I`)**.

---

### A track shows as missing or fails to play
If files were moved or renamed outside PulseDeck:
1. Wait a few seconds for the folder watcher—or open **Manage Folders** and click **Rescan**.
2. Right-click the track → **Track Info** to inspect its recorded file path and verify it still exists on disk.

---

### How do I revert custom metadata or lyrics timing?
- **Metadata:** Open **Track Info (`I`)** on the track and click **Reload File Tags** to discard custom overrides (`metadata_edited_at`) and re-import the embedded tags from disk.
- **Lyrics Timing / Wrong Lyrics Match:** Open **Lyrics (`L`)**, use **`-0.5s` / `+0.5s`** (or **`0s`** reset) at the bottom bar to adjust sync offset, or click **Custom Search** / **Import .lrc / .txt** / **Paste / Edit** to replace the cached lyrics.

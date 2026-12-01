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

### Linux AppImage won't launch (`libfuse2` or sandbox error)
1. **Mark the AppImage executable first:**
   ```bash
   chmod +x PulseDeck-1.3.0-linux-x86_64.AppImage
   ./PulseDeck-1.3.0-linux-x86_64.AppImage
   ```
2. **Missing FUSE 2 (`dlopen(): error loading libfuse.so.2`) on Ubuntu 24.04+ / Debian:**
   - Install FUSE 2:
     ```bash
     # Ubuntu 24.04+
     sudo apt install libfuse2t64

     # Ubuntu 22.04 / Debian
     sudo apt install libfuse2
     ```
   - Or launch without FUSE by extracting on the fly:
     ```bash
     ./PulseDeck-1.3.0-linux-x86_64.AppImage --appimage-extract-and-run
     ```
3. **Sandbox / SUID / AppArmor error (`The SUID sandbox helper binary was found...` or user namespaces restricted):**
   - Launch with `--no-sandbox`:
     ```bash
     ./PulseDeck-1.3.0-linux-x86_64.AppImage --no-sandbox
     ```
   - Alternatively, install the native **`.deb`** package on Ubuntu 24.04+ (`sudo apt install ./PulseDeck-1.3.0-linux-*.deb`), which registers the Electron AppArmor profile automatically.

---

### Why do songs automatically crossfade—or why did they stop crossfading?
Check the **Auto-Mix** button (`D`) on the bottom-right player bar (and the status badge at the top of Settings):
- **Auto-Mix OFF (default):** Normal sequential playback one track after another (`Shuffle` and `Repeat` work normally).
- **Auto-Mix ON:** PulseDeck schedules automatic DJ transitions between tracks using your **Up Next (Auto-Mix)** queue.

---

### How do I update PulseDeck?
- **Windows Installer (`PulseDeck-Setup-*.exe`, v1.1.1+) & Linux AppImage (`PulseDeck-*-linux-*.AppImage`, v1.3.0+):** Open **Settings → Software Updates** and click **Check for Updates**. When a new version appears, click **Download & Install**, then **Restart & Install**.
- **If upgrading from Windows `v1.0.0` or `v1.1.0`:** Run **`PulseDeck-Setup-1.3.0.exe`** once from [Releases](https://github.com/davide108/pulsedeck/releases/latest) to install the working in-app updater; all future releases update directly inside Settings.
- **macOS, Windows Portable, and Linux `.deb` / `.rpm` builds:** Click **Check for Updates** in Settings, then click **Download Update** to grab the matching package from GitHub. Your library database and playlists remain intact across upgrades.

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

---

### PulseDeck feels sluggish or uses too much GPU/RAM on an older PC or large library
1. **Enable Performance / Reduced Effects Mode:** Open **Settings (`Ctrl+,` / `⌘+,`) → Appearance & Interface** and enable **Performance / Reduced Effects Mode**. This replaces expensive `backdrop-filter` glass blur with solid surfaces, disables ambient glow gradients and pulse animations, skips dynamic theme interpolation loops, and caps the spectrum visualizer to ~30 fps.
2. **Automatic Large-Library & Memory Optimizations:** PulseDeck virtualizes Track, Album, and Artist lists, lazy-loads secondary views and overlays on demand, loads waveform peak arrays lazily for the active track instead of the whole library, deduplicates and caps cached cover art at 640px JPEG, throttles background UI telemetry updates, and disposes background DSP analyzer workers after 20 seconds of idle time.
3. **Pause Background Analysis Temporarily:** When importing a very large music collection, you can pause background BPM/key/waveform analysis anytime in **Settings → Library & Background DSP Analyzer → Pause DSP** and resume later.

---

## Party Mode: Phone Can't Connect or Chrome Loops to App Settings

1. **Windows Network Profile (`Public` vs `Private`):** If your PC's Wi-Fi or Ethernet is set to **Public**, Windows Defender Firewall blocks incoming LAN connections to port `4545`. Switch your network profile to **Private** in **Windows Settings → Network & internet** and allow PulseDeck in Windows Firewall.
2. **Android Chrome "Local network" Permission Loop:** On recent Android + Chrome versions, scanning a `http://192.168.x.x` QR code may open Chrome's App Info permissions screen even after granting **Local network** access. Force-stop Chrome once and type the `http://192.168.x.x:4545` URL directly in Chrome (or use another browser / disable any active VPN on the phone).

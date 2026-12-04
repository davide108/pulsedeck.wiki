# Music Library & Playback

PulseDeck is designed as a fast, local-first music player backed by **SQLite (WAL mode)** and virtualized UI rendering so large libraries remain responsive.

---

## Adding & Managing Music Folders

1. Click **Manage Folders** under **Folders** in the left sidebar (or click **+ Add Folder**).
2. Choose any local music folder. PulseDeck scans recursively in batches (`25` tracks/batch) without freezing playback.
3. Each watched folder is monitored in real time by `chokidar`:
   - New audio files are indexed automatically.
   - Modified files (size or `mtime` changed) are re-read and queued for updated analysis.
   - Moved or deleted files are flagged `is_missing` rather than losing your play counts, playlists, or lyrics.

### Supported Audio Formats

PulseDeck indexes and streams:
- **Lossless / Uncompressed:** `.flac`, `.wav`
- **Lossy:** `.mp3`, `.m4a`, `.aac`, `.ogg`, `.opus`

### Smart Filename Fallback

When an audio file is missing embedded ID3/Vorbis/MP4 tags, PulseDeck parses the filename cleanly (`parseFilenameFallback`), recognizing patterns such as:
- `01 - Artist - Track Title.mp3`
- `02. Artist - Track Title.flac`
- `Artist - Track Title (Extended Mix).opus`
- `Track_Title.wav`

You can also toggle individual watched folders **Active / Disabled** in **Manage Folders** to temporarily hide a drive or folder without removing your data, or trigger **Rescan All / Rescan Folder** anytime.

---

## Browsing, Filtering & Smart Views

- **Tracks View:** Sortable, virtualized library table showing cover art, Title, Artist, Album, Genre, BPM, Camelot Key badge, Energy meter, and Duration.
- **Albums & Artists Views:** Grid and artist-grouped browsers for exploring your collection visually. Comma-separated **Artist** tags (e.g. `Artist A, Artist B`) and multi-value audio tags are automatically split into individual artists and merged case-insensitively (while preserving comma-containing names like `Tyler, The Creator` and `Earth, Wind & Fire`), so collaborations appear under each artist.
- **Instant Multi-Criteria Filter Bar:**
  - Press `F` or `Ctrl + F` (`⌘ + F` on macOS) to focus search across Title, Artist, Album, and Genre.
  - Filter simultaneously by **Genre**, **Musical / Camelot Key**, **BPM Range (min–max)**, and **Source Folder**.
- **Smart Views:**
  - **Liked Songs** (`H`) — Your favorite tracks saved via the Heart (`♥`) button (available on every track row, Player Bar, Now Playing overlay, Mini-Player, and right-click menu) or by pressing `H` while listening, ordered newest-liked first with a one-click **Auto-DJ Liked** option.
  - **Recently Added** — Newly indexed tracks sorted by import time.
  - **Most Played** — Top tracks ordered by recorded play count.
  - **High Energy** — Tracks scoring high on DSP loudness + rhythmic punch (`energy >= 0.65`).
- **Custom Playlists:** Create playlists from the sidebar (**+ New**), add tracks via right-click context menu, reorder playlist order cleanly, and rename or delete playlists at any time.
- **Wi-Fi Playlist Sync (Send to Mobile):** Click **Send to Mobile** on any custom Playlist or **Liked Songs** to spin up a local QR + 4-digit PIN transfer server (`http://<lan-ip>:4546`) for **PulseDeck Mobile**, streaming the ordered track list, missing audio files, and cover artwork over local Wi-Fi with live transfer progress.

---

## Normal Playback, Shuffle, Repeat & Mini-Player

By default, **Auto-Mix is off**, so PulseDeck plays just like a classic desktop player:

- Double-click any track to start playing that list sequentially from top to bottom.
- **Previous (`SkipBack`) / Play-Pause (`Space`) / Next (`SkipForward`)** navigate cleanly through the active track list (or restart the track if more than a few seconds in when pressing Previous).
- **Shuffle (`S`):** Randomizes upcoming next/previous order using your current list while keeping tracks played evenly.
- **3-Way Repeat (`R`):**
  1. **Off** — Stops when the list reaches the end.
  2. **Repeat All** — Loops back to the start of the active track list.
  3. **Repeat One** — Repeats the active track indefinitely.
- **Interactive Waveform Scrubber:** Click or drag anywhere on the bottom waveform to seek accurately within the track.
- **Mini-Player & Window Controls:**
  - Click the Mini-Player button in the top title bar (or inside Now Playing) to shrink PulseDeck into an always-on-top compact `392×164` widget with cover art, transport buttons, and progress scrubber.
  - PulseDeck remembers window position, size, and maximized state across restarts.
- **Hardware Media Keys:** Supports OS-level `MediaPlayPause`, `MediaNextTrack`, `MediaPreviousTrack`, `MediaStop`, and MediaSession metadata/lock-screen controls (on Windows, global hardware shortcuts are registered; on macOS, native media keys & MediaSession work without triggering Accessibility permission prompts).

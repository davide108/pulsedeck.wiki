# Lyrics & Track Metadata Editor

PulseDeck includes integrated **Synced & Static Lyrics** and a full **Track Info & Metadata Editor** so you can inspect technical audio properties, fix tags, change cover art, and follow time-synced lyrics without leaving the app.

---

## Synced & Static Lyrics (`L`)

<p align="center">
  <img src="https://raw.githubusercontent.com/davide108/pulsedeck/main/docs/screenshots/lyrics.png" alt="PulseDeck Synced Lyrics Panel" width="880" />
</p>

Press **`L`** anywhere (or click the **Microphone** icon on the bottom player bar) to open the Lyrics view inside the Now Playing stage.

### Resolution Order (Synced Priority)

For each track, `lyricsService` resolves lyrics in this strict order—**always preferring time-synced LRC lyrics over plain static lyrics**:

1. **SQLite Cache (`track_lyrics`)** — Instant load on repeat plays.
2. **Local Sidecar Files** — Checks `<track>.lrc` and `<track>.txt` alongside the audio file in the same folder.
3. **Embedded Audio Tags** — Reads synced (`SYLT`) or unsynced (`USLT` / Vorbis / MP4) lyrics embedded directly inside the file.
4. **Online Lookup via LRCLIB** — If **Auto-Fetch Lyrics Online (LRCLIB)** is enabled in Settings, queries `lrclib.net/api/get` followed by `/api/search` with smart title/artist token scoring and duration tolerance matching (falling back to the primary artist if a comma-separated collaboration returns no `/api/search` matches).

### Interactive Controls
- **Click-to-Seek:** In synced mode, clicking any lyric line jumps playback straight to that timestamp.
- **Per-Track Timing Offset:** Adjust synchronization with **`-0.5s`**, **`+0.5s`**, or **Reset (`0s`)** (persisted per track up to `±15,000 ms`).
- **Custom Search:** If an auto-matched track has an alternate remix name or misspelled artist tag, click **Custom Search** to search LRCLIB manually and pick from matching synced/plain results.
- **Import & Manual Edit:** Click **Import .lrc / .txt** to load a local lyrics file (`<= 1 MB`), click **Paste / Edit** to write or tweak `.lrc` / plain lyrics directly, or **Refetch** / **Clear** as needed.

---

## Track Info & Metadata Editor (`I`)

Open Track Info for any track via:
- Keyboard shortcut **`I`** (for the currently playing track),
- The **Track Info (`i`)** button in the bottom player bar or Now Playing header, or
- **Right-click → Track Info / Edit Metadata** on any row in the library table or album grid.

### What You Can Inspect
- **Technical Audio Details:** Format, Container, Codec & Profile, Bitrate (`kbps`), Sample Rate (`kHz`), Channel layout (`Mono / Stereo / multi-channel`), File Size, Duration, Date Added, and Play Count.
- **Audio Analysis Readout:** Analyzed BPM (with `tag` / `analyzed` / `manual` source badge), Camelot & Musical Key badge, ReplayGain offset (`dB`), and Energy score.
- **File Location:** Full path display with one-click **Copy Path** and **Reveal in File Explorer / Reveal in Finder**.

### Editable Metadata Fields & Rescan Protection
Edit and save any of the following directly into PulseDeck's library database:
- **Title**, **Artist** (separate multiple artists with commas to preview parsed artist pills and group each artist individually in the **Artists** view), **Album**, **Album Artist**, **Genre**, **Year**, **Track #**
- **BPM** and **Musical / Camelot Key** (entering either musical key like `F#m` or Camelot key like `11A` automatically normalizes and synchronizes both)
- **Custom Cover Artwork:** Click **Change Cover** on the album art preview to pick any `.png`, `.jpg`, `.jpeg`, or `.webp` image (`<= 20 MB`, cached safely under `userData/artwork/`).

> **How Edits Survive Rescans:** Saving edits marks `metadata_edited_at` on the track. PulseDeck never writes destructively over your audio files on disk and preserves all your custom edits even if the file timestamp changes during future rescans. To revert back to the file's original embedded tags at any time, click **Reload File Tags**.

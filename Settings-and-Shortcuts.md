# Settings & Keyboard Shortcuts

Press **`Ctrl + ,`** (Windows) or **`⌘ + ,`** (macOS), or click **Settings** at the bottom of the left sidebar, to configure PulseDeck. Every preference is persisted in SQLite immediately.

---

## Settings Sections

1. **Software Updates**
   - Displays your installed PulseDeck version (e.g., `v1.8.0`) and checks GitHub Releases for newer versions.
   - One-click **Check for Updates**, in-app **Download & Install** / **Restart & Install** (Windows NSIS installer and Linux AppImage / `.deb` / `.rpm` builds), or direct platform release links (macOS & Windows Portable).
   - Toggle **Check for Updates Automatically on Startup**.
2. **Playback & Transport**
   - **Shuffle (Random Order)** (`S`)
   - **Repeat Mode** (`Off`, `Repeat All`, `Repeat One`) (`R`)
   - **Keyboard Seek Step** (`3s`, `5s`, `10s`, or `15s` — holding `Shift` while pressing `←`/`→` multiplies seek distance by `3x`)
3. **Auto-Mix & DJ Engine**
   - **Enable Auto-Mix** (`D`)
   - **Transition Style** (`Equal-Power`, `Bass-Swap`, `Quick Cut`)
   - **Mix Length** (`Seconds: 4s–16s` or `Bars (BPM): 4 / 8 / 16`)
   - **Tempo Matching** (`±6%` toggle)
   - **Auto-Mix Source Scope** (`Library`, `Liked`, `Folder`, or `Playlist`)
   - **Manual Override Crossfade Speed** (crossfade time when clicking a new song mid-mix)
   - **Early Skip Learning Threshold** (`10s`, `15s`, `20s`, or `30s`)
4. **Audio Output & DSP**
   - **Main Audio Output Device** (`setSinkId`) — select your primary speakers or audio interface (with **Refresh** button)
   - **Headphone Cue (Pre-Fade Listen) Device** (`setSinkId`) — route PFL-cued decks in DJ Booth to a separate device (e.g., USB headphones) independently of the main speakers
   - **Headphone Cue Volume** — independent slider for PFL cue monitoring level
   - **ReplayGain Loudness Normalization** (targets `-14 dBFS`)
   - **Master Safety Limiter** (`DynamicsCompressorNode` peak protection)
   - **Master Volume** slider & Mute toggle
   - **Deck 3-Band Equalizer** reset button (`Reset Deck A/B EQ to Flat`)
5. **Library & Background DSP Analyzer**
   - **Automatically Analyze New Tracks** toggle + **Pause / Resume Analyzer** controls with live progress readout
   - **Auto-Fetch Lyrics Online (LRCLIB)** toggle
   - Quick shortcuts to **Manage Folders** and **Rescan Active Folders**
6. **Appearance & Interface**
   - **Dynamic Album-Art Accent Colors** — extracts dominant palette colors from the playing cover art to tint buttons, glows, waveforms, and ambient highlights in real time
   - **Accent Color Preset** — choose from 6 built-in presets when dynamic theming is off or artwork is absent:
     - **Electric Indigo** (`#6366F1` / `#38BDF8`)
     - **Neon Cyan** (`#06B6D4` / `#818CF8`)
     - **Emerald Pulse** (`#10B981` / `#34D399`)
     - **Sunset Amber** (`#F59E0B` / `#FB7185`)
     - **Crimson Rose** (`#F43F5E` / `#FB923C`)
     - **Violet Glow** (`#A855F7` / `#EC4899`)
   - **DJ Booth Deck Color Pairing** — choose between 4 hardware-inspired Deck A / Deck B color pairings:
     - **Warm Amber + Crisp Teal** (`#F59E0B` / `#14B8A6`, default)
     - **Cobalt Blue + Coral Red** (`#3B82F6` / `#F43F5E`)
     - **Copper Orange + Ice Steel** (`#FB923C` / `#38BDF8`)
     - **Emerald + Sunset Gold** (`#10B981` / `#FBBF24`)
   - **Show Intro / Outro Cue Markers on Waveforms** toggle
   - **Compact Sidebar** (icon-only collapsible sidebar)
   - **Performance / Reduced Effects Mode** — replaces `backdrop-filter` glass blur with solid dark surfaces, disables ambient radial gradients, glow shadows, and pulse animations, bypasses dynamic color interpolation loops, and caps the spectrum visualizer to ~30 fps for smoother performance on low-end PCs (PulseDeck also respects OS `prefers-reduced-motion`)
7. **Keyboard Shortcuts & Reset**
   - Complete on-screen shortcut cheat sheet plus **Reset All Settings** (resets preferences to defaults while preserving your music folders, playlists, play history, and lyrics).

---

## Complete Keyboard & Media Shortcuts

| Key / Shortcut | Action |
|---|---|
| `Space` | Play / Pause |
| `S` | Toggle Shuffle (Random Order) |
| `R` | Cycle Repeat (`Off` → `Repeat All` → `Repeat One`) |
| `D` | Toggle Auto-Mix |
| `H` | Like / Unlike active track |
| `M` | Mute / Unmute audio |
| `←` / `→` | Seek backward / forward (`Shift + ← / →` seeks `3x` farther) |
| `↑` / `↓` | Volume up / down (`±5%`) |
| `1` – `4` | Set or jump to Hot Cue 1–4 on active deck |
| `Shift + 1` – `4` | Clear Hot Cue 1–4 on active deck |
| `L` | Toggle Lyrics view |
| `I` | Open Track Info & Metadata Editor for active track |
| `F` or `Ctrl + F` (`⌘ + F`) | Focus library search input |
| `Ctrl + ,` (`⌘ + ,`) | Open Settings |
| `Esc` | Close Track Info modal or minimize Now Playing overlay |
| Hardware Media Keys | Play/Pause, Next Track, Previous Track, Stop |

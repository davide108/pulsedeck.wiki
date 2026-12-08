# Party Mode (LAN Crowd DJ)

Turn PulseDeck into a live **social jukebox & crowd-voting DJ room** over your local Wi-Fi or Ethernet network. Guests scan a QR code in any mobile browser—**no app install required**—to see **Now Playing**, vote on **Up Next**, and request songs.

<p align="center">
  <img src="https://raw.githubusercontent.com/davide108/pulsedeck/main/docs/screenshots/party-mode.png" alt="PulseDeck Party Mode Host Panel" width="760" />
  <br/>
  <img src="https://raw.githubusercontent.com/davide108/pulsedeck/main/docs/screenshots/party-guest.png" alt="PulseDeck Party Mode Mobile Guest Web App" width="260" />
</p>

---

## Starting a Party Session

1. Open **DJ Booth** from the left sidebar and switch to the **Party** tab on the right (or click **Party Mode** in the top DJ Booth bar).
2. Click **Start Party Mode**.
3. PulseDeck spins up a local HTTP + Server-Sent Events (SSE) server on port `4545` (configurable in **Settings → Party Mode**), displays a scannable **QR code** (click to enlarge for across-the-room scanning), and generates a fresh **4-digit PIN** for the session.
4. Click **Stop Party** anytime to immediately shut down the server, disconnect guests, and optionally auto-clean temporary party downloads.

> **Windows Firewall Note:** On first launch, Windows Defender Firewall may prompt you to allow PulseDeck/Node access. Also ensure your active Wi-Fi/Ethernet connection in **Windows Settings → Network & internet** is set to **Private** (not **Public**) so phones on the same LAN can reach your PC.

---

## Guest Experience (Mobile Browser)

1. Guests scan the QR code (or open `http://<host-lan-ip>:4545`).
2. They enter a **nickname** (`@Name`, saved locally in their browser) and the **4-digit PIN** (if **Require 4-Digit PIN** is enabled).
3. Inside the mobile web app, guests can:
   - **See Now Playing:** Cover art, title, artist, BPM, Camelot key, and live progress bar.
   - **Search Your Local Library:** Instant results from your active PulseDeck library; already-queued tracks show an **`Upvote ▲`** button.
   - **Paste Spotify or YouTube Links:** Paste `https://open.spotify.com/track/...`, `https://www.youtube.com/watch?v=...`, `https://youtu.be/...`, or `https://music.youtube.com/watch?v=...` links.
   - **Search External Catalog:** If a song isn't in your library and missing-song requests are enabled, guests can search an external catalog and send the request.
   - **Upvote (`▲`) Up Next:** Popular locked requests rise in priority while preserving smooth Auto-Mix transitions.
   - **Track My Requests:** Live status badges (`Pending Approval`, `Downloading...`, `Approved · In Queue`, `Saved to Host Inbox`, `Dismissed`).

---

## Host Controls & Moderation

- **Pending Inbox vs. Auto-Approve:** By default, requests appear in the **Pending** tab with **Accept** / **Dismiss** buttons. Toggle **Auto-Approve** on to lock incoming requests straight into **Up Next** automatically.
- **Works With or Without Auto-Mix:** Accepted Party requests lock into **Up Next** and still play next even if **Auto-Mix** is turned off.
- **PIN Protection:** Toggle **Require 4-Digit PIN** on/off anytime, or click **New PIN** to rotate it mid-party. A fresh PIN is automatically generated whenever you start a new Party session.

---

## Standalone Party TV Window & Karaoke Lyrics

<p align="center">
  <img src="https://raw.githubusercontent.com/davide108/pulsedeck/main/docs/screenshots/party-tv.png" alt="PulseDeck Party TV Window" width="820" />
</p>

Launch **Party TV** from the **Party** tab (**Open TV Window**) or the **`TV`** button in the DJ Booth header to open a dedicated, movable display window built for a TV, projector, or second monitor—while keeping **Deck A / B**, the **Pending Requests** inbox, and all host moderation controls visible in the main PulseDeck window:

- **Auto Secondary Display Placement:** When a second monitor or TV is connected, the Party TV window automatically opens centered on that secondary screen (use the top-right **Fullscreen** button or drag it anytime).
- **Live Visuals & Queue Info:** Shows large album artwork, a live spectrum visualizer synced over IPC, dynamic album-art theming, the top 3 upvoted **Up Next** tracks (with `@requester` badges and vote counts), and the scannable **QR code + PIN**.
- **Karaoke Lyrics Tab (`L`):** Switch to **Lyrics** inside the TV window (or press **`L`**) to follow real-time synced karaoke lines with click-to-seek and auto-scroll.
- **Hover Transport Controls:** Move the pointer over the bottom of the TV window to Play/Pause, scrub, or trigger Mix Next directly from the TV window (`Esc` or **Close TV** closes it cleanly, and stopping Party Mode closes it automatically).

---

## Per-Party Session Recap

When you click **Stop Party**, PulseDeck generates a **Party Session Recap** card summarizing the night:
- Session duration and total unique guests
- Requests played & total crowd upvotes
- **Top Requested Artist** and **Most-Upvoted Track**

You can also reopen the latest session recap anytime from the Party Mode panel.

---

## Optional Missing-Song Downloads (`spotdl` / `yt-dlp`)

PulseDeck **never bundles** external downloaders. When a guest requests a track not in your local library (or pastes a Spotify/YouTube link):

1. On first Party Mode activation, PulseDeck checks if **`spotdl`**, **`yt-dlp`**, and **`ffmpeg`** are installed on your system.
2. If not found, PulseDeck shows the **Optional Request Downloads Setup** modal with one-click OS install commands (`winget` / `pipx` on Windows, `brew` on macOS, `pipx` / `apt` on Linux), or lets you run in **Local Library Only** / **Save to Bookmarks** mode.
3. When tools are installed and **Missing Downloads** is enabled:
   - Text / Spotify track requests try `spotdl` first and automatically fall back to `yt-dlp`.
   - YouTube / YouTube Music links route directly to `yt-dlp` (converting to `.m4a` with embedded cover art when `ffmpeg` is present).
   - Finished files are indexed into a dedicated **`Party Downloads`** folder, analyzed for BPM/key/waveform, and locked into **Up Next**.
   - With **Auto-clean Downloads** enabled, temporary downloaded files are removed automatically when you stop Party Mode.

---

## Built-In Security & Guardrails

- **Per-guest rate limiting** and **duplicate-track cooldowns** prevent spam.
- **PIN brute-force lockout** (after 10 failed attempts per minute per IP).
- **Strict `https:` URL allowlist** (only Spotify track URLs and YouTube/YouTube Music watch URLs; playlists and non-HTTPS schemes are rejected).
- **Safe process spawning:** `spotdl` and `yt-dlp` are always invoked via `spawn(..., { shell: false })` with `--` separating flags from user queries/URLs.
- **XSS-safe guest UI:** All guest nicknames and track metadata are rendered strictly via DOM `textContent` with a strict Content-Security-Policy.

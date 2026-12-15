# MiniPlayer

**A clean, fast video player for Android, with a powerful player inside.**
It is built on libVLC, so it plays practically anything you put on your phone: HEVC/H.265 (including 10-bit), AV1, VP9, H.264, MKV/MP4/AVI/WebM, AC3/EAC3/DTS/TrueHD audio, and embedded or external subtitles.

Current version: **4.6** · Android 8.0 and newer · English and हिन्दी

---

## Download

1. Open **[Releases → latest](../../releases/tag/latest)**.
2. Download the APK for your phone:

   | File | Use it when |
   |---|---|
   | `MiniPlayer-arm64-v8a.apk` | Almost every phone from the last ~6 years (recommended) |
   | `MiniPlayer-armeabi-v7a.apk` | Older 32-bit phones |
   | `MiniPlayer-universal.apk` | Not sure? This one works everywhere (bigger file) |
   | `MiniPlayer-x86_64.apk` | Emulators / Chromebooks |

3. Open the file and install. Allow "Install unknown apps" for your browser or file manager if Android asks.
   Installing a new version over the old one keeps your settings, history and resume positions.

---

## Features

### Home
- Folders with video count and size. Each folder gets its own colour (⋮ → folder options).
- Videos show a thumbnail, duration, resolution, size and a watched-progress bar with a resume badge.
- **Recently watched** row at the top (long-press an item → remove it from the row).
- **Search** (🔍): finds videos by name or folder across the whole library.
- **Sort videos** (⋮ → Sort): newest, oldest, name, largest or longest first.
- **NEW** badge on videos added in the last week that you haven't played yet, and **✓ Watched** on videos you finished (⋮ on a video → mark watched / unwatched).
- Thumbnails even for files Android itself can't preview (e.g. some 10-bit HEVC movies).
- **Resume button** (round, bottom-right): continues the last video at the same spot.
- **Screenshot folder** (🖼️): opens `Pictures/MiniPlayer`, where player screenshots are saved.
- Multi-select: long-press a video to share, move to the Bin or delete several at once.
- **Bin** (Android 11+): restore or delete forever. Items are removed automatically after 30 days.
- Light / Dark / Follow phone, plus 7 accent colours.

### Player
| Gesture | Action |
|---|---|
| Swipe up/down on the left | Brightness (remembered for the next video) |
| Swipe up/down on the right | Volume, plus boost above 100% |
| Swipe left/right | Seek (speed adjustable in Settings) |
| Double-tap left/right | −10s / +10s. Each extra tap adds 10s more |
| Long-press | 2x speed while held |
| Pinch | Zoom / fill the screen |

- Seek bar with **frame preview thumbnails** and chapter marks.
- Audio and subtitle tracks, **load external subtitles** (.srt / .ass / .vtt), subtitle colour and size.
- **Audio & subtitle sync** (±50 ms steps), equaliser, audio output switch.
- Speed 0.25x – 4x, aspect ratio / fill, rotation lock, **screen lock**.
- **Picture-in-picture** and **background play** (also with the screen off).
- **Sleep timer** with a gentle fade-out.
- **Up next** card with a countdown, repeat modes, previous / next.
- **Screenshot** of the current frame → `Pictures/MiniPlayer`.
- Frame step, chapters list, video info (codecs, bitrate, tracks).
- Clock, battery, "ends at" time, tap the duration for remaining time.
- Keyboard / TV remote: Space or K play/pause · ← → or J L seek · N / P next/previous · M mute · F fill · C subtitles · `.` next frame.

### Video downloader
Tap ⬇ on Home (or share a link to **MiniPlayer**, or press **Download** in the Network stream window) and paste a link:
- **YouTube** (personal use): choose 1080p / 720p (merged on the phone), 360p, or audio only.
- **Direct links** (`.mp4`, `.mkv`, `.webm`, `.mov`, `.mp3` …): downloaded over **6 connections at once** when the server allows it, with speed and time left in the notification, automatic retry and resume of broken pieces.
- **HLS streams** (`.m3u8`): picks the best quality and joins all the pieces into one file (`.ts` or `.mp4`).
- **Cancel** from the notification at any time.

Files are saved to `Movies/MiniPlayer` and show up in the app.
Not supported: webpage links (a site's "watch" page), live streams, encrypted/DRM streams, DASH (`.mpd`). Some HLS streams keep the sound in a separate list; those may save without audio.

### Network streams
⋮ → **Network stream (URL)**: paste a direct link (`.mp4`, `.mkv`, `.m3u8`, `.mpd`, `rtsp://`). A link you copied is filled in automatically.
Links you play are saved in **Your links** (long-press to remove), and a few **free test streams** are built in.
**Settings → Stream buffer**: Low 0.6 s (starts fastest) · Normal 1.5 s · High 5 s · Maximum 10 s (smoothest on weak internet).
Webpage links (a site's "watch" page) don't play; the player needs the video file or stream itself.

### Languages
English (default) and full Hindi. **Settings → Language**: Follow the device / English / हिन्दी.

---

## Where things are saved

| What | Folder |
|---|---|
| Screenshots | `Pictures/MiniPlayer` |
| Downloads (YouTube and links) | `Movies/MiniPlayer` |

---

## What's new

| Version | Changes |
|---|---|
| 4.6 | Video downloader for direct links and HLS streams: parallel connections, speed and time left, cancel. |
| 4.5 | Network streams: saved links list, free test streams, clipboard paste, and a Stream buffer setting. |
| 4.4 | Sort videos, NEW and ✓ Watched badges, mark watched/unwatched, remove items from Recently watched, thumbnails for files Android can't preview. |
| 4.3.1 | Removed the big "Continue watching" card. The round resume button is back on Home. |
| 4.3 | Simpler Home: search icon, Recently watched row, screenshot-folder button. Screenshots save the plain way again. |
| 4.1 | Full Hindi translation and a Language setting. |
| 4.0.2 | Slower, smoother swipe-to-seek, with a speed setting. |
| 4.0.1 | Brightness is remembered between videos. |
| 4.0 | New player design: preview thumbnails, double-tap ripples, bottom sheets, sleep timer, sync, chapters and more. |

---

## Build it yourself

You don't need a PC. Every push to this repository builds the app on GitHub:

1. The app's source code is in `MiniPlayer.zip`. Keep only **one** zip in the repository.
2. `.github/workflows/build.yml` unzips it, runs `gradle assembleRelease` and uploads the APKs to **Releases → latest** (about 5–8 minutes).

Local build: unzip, then run `gradle assembleRelease` (JDK 17 + Android SDK 34).

**Tech:** Java · libVLC 3.6 · NewPipeExtractor (YouTube) · minSdk 26 · targetSdk 34.

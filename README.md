# F2L Downloader — Windows

Desktop port of the F2L Downloader Android app (v3.10.0). Same logic, same teal/cyan look and logo, native Windows `.exe`.

## Screenshots

<p align="center">
  <a href="https://ibb.co/Sw2QyGZF"><img src="https://i.ibb.co/Sw2QyGZF/image.png" alt="F2L Downloader for Windows — downloads list"></a>
  <a href="https://ibb.co/ycSsj7WZ"><img src="https://i.ibb.co/ycSsj7WZ/image.png" alt="F2L Downloader for Windows — details view" ></a>
  <a href="https://ibb.co/ycSsj7WZ"><img src="https://i.ibb.co/ycSsj7WZ/image.png" alt="f2lpc3" border="0"></a>
</p>

## Features

- **YouTube tab** (same as the Android app): paste a link — or press Ctrl+V / use *Add download* with a YouTube link, it jumps to the tab prefilled. Video (144p → 4K as available) or Audio (MP3 320/192/128 kbps, M4A), with sizes. Uses yt-dlp (auto-fetched on first use, refreshed every 3 days and once more automatically if a download fails) + bundled ffmpeg. Resumable. A *My YouTube downloads* list sits under the picker
- **YouTube playlists**: a link with a playlist id shows a "download the whole playlist" switch. Pick videos with checkboxes (up to 200), choose one quality preset (Best / 1080p / 720p / 480p / MP3 / M4A) and queue them; the normal *Simultaneous downloads* limit paces them
- **Speed limit** (Settings): Unlimited, 256 KB/s … 10 MB/s per download, applies live to direct links and YouTube
- **Search + sort** the list (newest / oldest / name / size), **Retry failed** in one click next to Pause all / Resume all
- One connection per file, one file on disk (no `.part` files): writes straight into the final file and resumes by size over HTTP Range
- Server busy (HTTP 429/503): waits (Retry-After or 2/4/8/16 s) and retries instead of failing
- Pause / resume (progress survives app restarts), auto-retry with back-off, stall detection (30 s). Removing an unfinished download deletes its partial file
- Batch import: paste many links, clipboard, `.txt` / `.m3u`, drag & drop
- Built-in torrent engine (WebTorrent): magnets and `.torrent` files download inside F2L with live peers/speed/ETA, pause/resume, no extra app. Stops seeding when done
- qBittorrent: magnets and `.torrent` files (drag & drop, file picker, double-click) go to qBittorrent via its Web UI API, with live progress, pause/resume/remove synced. Without Web UI, `.torrent` files open in your default torrent app
- Magnet links: info-hash parsing (hex + base32), `.torrent` fetched from public caches, else a `.magnet` shortcut
- Custom User-Agent presets, Referer, arbitrary headers / cookies
- File name from `Content-Disposition`, Windows-safe names, duplicate-safe naming
- Queue with simultaneous-download limit, taskbar progress, notifications, light/dark theme
- Alive UI: live "N downloading · speed" bar, pulsing active badge, press feedback, toast when a download finishes or fails, Arial-style font

## Run / build
```
npm install
npm start          # run
npm test           # engine tests (local range server)
npm run dist       # needs Windows (or CI): installer + portable .exe in dist/
```
Push to GitHub: `.github/workflows/build-windows.yml` builds the installer and portable `.exe` on `windows-latest`; tag `v*` attaches them to a Release.

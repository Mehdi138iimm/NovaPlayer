<div align="center">

# NOVA Player

### Your music. Your videos. Your own experience.

**A modern desktop media player with a cinematic music room, a powerful video room, and a personal anime workflow.**

[![Latest Release](https://img.shields.io/github/v/release/Mehdi138iimm/NovaPlayer?style=for-the-badge&color=c8ff00&label=LATEST%20RELEASE)](https://github.com/Mehdi138iimm/NovaPlayer/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Mehdi138iimm/NovaPlayer/total?style=for-the-badge&color=00c2a8&label=DOWNLOADS)](https://github.com/Mehdi138iimm/NovaPlayer/releases)
[![Platform](https://img.shields.io/badge/PLATFORM-WINDOWS-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Mehdi138iimm/NovaPlayer)
[![Version](https://img.shields.io/badge/SOURCE%20VERSION-1.20.3-c8ff00?style=for-the-badge)](https://github.com/Mehdi138iimm/NovaPlayer)

[فارسی](README_FA.md) · [Download](https://github.com/Mehdi138iimm/NovaPlayer/releases/latest) · [Website](https://mehdi138iimm.github.io/NovaPlayer/) · [Telegram](https://t.me/NovaPlayerApp)

</div>

---

## Overview

NOVA Player brings your local music and video library into one carefully designed desktop experience. Switch between a cinematic music player and a feature-rich video room, keep your playlists and playback progress organized, and enjoy dedicated tools for subtitles, smart timelines, and anime series.

NOVA is built with **Tauri 2 and Rust**, with a lightweight web-based interface. Your media library is designed around local files; selected online features—such as lyrics lookup, translation, Trending previews, and update checks—connect to their respective services when you use them.

## Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/01-home.png" alt="NOVA Player main music library" />
      <p align="center"><b>Music Room</b><br/>A focused listening space and your music library.</p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/02-playlists.png" alt="NOVA Player playlists screen" />
      <p align="center"><b>Playlists</b><br/>Keep your listening organized.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/03-settings.png" alt="NOVA Player settings" />
      <p align="center"><b>Personalization</b><br/>Tune the app's preferences and experience.</p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/04-video-player.png" alt="NOVA Player video room" />
      <p align="center"><b>Video Room</b><br/>A dedicated space for your local video library.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/05-character-studio.png" alt="NOVA Player Character Studio" />
      <p align="center"><b>Character Studio</b><br/>Customize NOVA's character and its appearance.</p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/06-mini-player.png" alt="NOVA Player mini player" />
      <p align="center"><b>Mini Player</b><br/>A compact playback window for your desktop.</p>
    </td>
  </tr>
</table>

> Screenshots show the app interface. Your own library, playlists, and playback state will appear after you add your media.

## Features

### Music Room

- Local music library with file and folder import, plus drag and drop.
- Album artwork read from supported embedded metadata.
- Search, sorting, shuffle, and repeat modes.
- Playlists and Favorites.
- Cinematic listening mode with animated vinyl artwork.
- Audio visualizer and reactive sound ring.
- **10-band equalizer** with 21 built-in presets and custom presets.
- LRC synchronized lyrics, manual timing adjustment, online lyrics lookup, and Persian translation modes.
- Desktop mini-player with playback controls and current lyric line.
- Windows media keys and system media controls.
- Light and dark themes, language selection, and configurable shortcuts.

### Video Room

- A separate local video library with playback queue, autoplay, and resume position.
- Subtitle support for **SRT, VTT, ASS, and SSA**, including subtitle styling and timing controls.
- Subtitle matching for episode files, with a manual rescan option.
- Playback speed from **0.25× to 4×**.
- A–B loop, frame stepping, aspect modes, rotation, mirroring, Picture-in-Picture, and fullscreen.
- Video image controls, including brightness, contrast, saturation, hue, and presets.
- Volume boost up to **300%**.
- Screenshots saved to your `Pictures/NOVA Snapshots` folder.
- Timeline layers for chapters, bookmarks, scene markers, and Smart Skip segments.

**Video formats:** MP4, M4V, MOV, WebM, and OGV are supported directly in the video room. MKV, AVI, FLV, WMV, and TS can appear in the library and can be opened with the Windows video player.

### NOVA Anime Mode & Smart Skip

- Groups episodes using common season/episode filename patterns.
- Tracks watched and unwatched episodes and remembers where you left off.
- Supports next/previous episode navigation and keeps OVA/Special entries separate.
- Per-series subtitle preferences and Smart Skip switches.
- Smart segments can use embedded chapter titles, ranges you mark yourself, and visual similarity between episodes of the same series.
- Suggested segments show a confidence level and can be reviewed or corrected.

**A transparent note about Smart Skip:** NOVA does not claim to understand a show's story or identify openings through audio fingerprinting or OCR. Smart Skip uses available chapter information, your A/B-marked segments, and supported local cross-episode visual matching. You stay in control of what gets skipped.

### Trending & Discovery

- A Trending chart powered by the iTunes feed, with 30-second previews.
- Cached chart data can remain visible offline after it has been fetched.
- Music search and lyrics services require an internet connection when used.

### Desktop Experience

- Native tray integration and a dedicated mini-player window.
- Interactive first-run NOVA Tour.
- In-app release update checks, which can be disabled in Settings.
- Reduced background animation and resource-saving behavior when minimized or sent to the tray.

## Installation

1. Open the [latest GitHub Releases](https://github.com/Mehdi138iimm/NovaPlayer/releases/latest).
2. Download the Windows installer (`.exe` / `-setup.exe`) attached to the release.
3. Run the installer and follow the setup steps.
4. Launch NOVA Player and import your music or video folders.

If Windows SmartScreen displays a warning, review the publisher and download source before choosing whether to continue.

## Keyboard Shortcuts

NOVA includes configurable shortcuts. The exact actions can be reviewed and changed in the app's Settings. Video-room shortcuts are designed to work independently of the active keyboard language.

## Privacy & Network Use

NOVA is designed around your local media library. Your music and video files are not uploaded as part of normal playback.

Some optional features do use network connections:
- Trending charts and preview clips use the iTunes feed.
- Lyrics lookup and translation contact their respective online providers.
- Update checks retrieve release information from GitHub.

You can disable automatic update checks in Settings. Network-dependent features will not work while offline, although locally available media and cached data remain usable.

## Technology

- **Tauri 2**
- **Rust**
- **HTML, CSS, and JavaScript**
- **Web Audio API**
- **SQLite / local application storage**, where used by the desktop app

## Project & Version

The source package used to prepare this README is **NOVA Player v1.20.3**. The v1.20.3 maintenance update includes fixes for Persian-layout keyboard shortcuts, slider focus, visible-subtitle screenshots, long-video scene analysis, rotation, and relinking video files without duplicates.

For the exact published installer version, check the [Releases page](https://github.com/Mehdi138iimm/NovaPlayer/releases).

## License

NOVA Player is distributed under a **custom, proprietary license**, not an OSI-approved open-source license. Personal, non-commercial use of an unmodified copy is permitted. Redistribution, resale, modification, reverse engineering, and commercial use require prior written permission.

See [`LICENSE`](LICENSE) and [`LICENSE_FA.md`](LICENSE_FA.md) in the source repository for the full terms.

For licensing or commercial permission: **sirmryellow138@gmail.com**

## Feedback & Contact

- **Bug reports and feature requests:** [GitHub Issues](https://github.com/Mehdi138iimm/NovaPlayer/issues)
- **Releases:** [GitHub Releases](https://github.com/Mehdi138iimm/NovaPlayer/releases)
- **Website:** [mehdi138iimm.github.io/NovaPlayer](https://mehdi138iimm.github.io/NovaPlayer/)
- **Telegram:** [@NovaPlayerApp](https://t.me/NovaPlayerApp)

---

<div align="center">

**Made with 💚 by Mehdi Jafari**

If you enjoy using NOVA Player, consider sharing it with someone who might find it useful.

</div>

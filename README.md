# 🎬 WebFilmCraft

**A free, open-source non-linear video editor that runs in your browser: no install, no sign-up, works offline.**

[WebFilmCraft](https://opentoolkit.github.io/WebFilmCraft/) packages the official [FilmCraft](https://github.com/storytold/filmcraft) web release as an installable, offline-ready app with an **Offline only** mode switch. FilmCraft is a multi-track video, color, and audio editor written in Rust.

### ✨ Features

- 🎞️ **Multi-track timeline:** video and audio tracks, razor and ripple edits, markers, transitions, and keyframed motion.
- 🎨 **Color grading and effects:** color wheels, curves, scopes, LUTs, blend modes, and 90+ video effects.
- 🔊 **Audio mixing:** track faders, EQ and DSP effects, broadcast loudness meters, and keyframed volume automation.
- 🔤 **Titles and captions:** text and shape graphics, lower thirds, and caption tracks with SRT and WebVTT import and export.
- 📄 **Media and project files:** opens and saves `.fcproj` projects with auto-recovery, imports MP4, MOV, and WebM media, and exports H.264 MP4, ProRes, GIF, and WAV.

### 🔒 Private and offline

- 💻 **Runs on your device:** No server receives, processes, or stores your videos and projects.
- ✈️ **Works offline:** After the first load finishes caching in the background, everything works offline. Use the draggable **Offline only** pill in the bottom-left corner to block app network requests even while online.
- 📲 **Install as a local app:** Install it from your browser to open it from your desktop or home screen.
- 🔒 **No ads or telemetry:** No ads, no tracking, and no account sign-in.

<details>
<summary><strong>🛠️ Build locally</strong></summary>

<br>

1. Build from a local archive (skips GPG and checksum checks):

   ```bash
   python3 scripts/build.py --zip /path/to/filmcraft-web-VERSION.zip --out dist
   ```

   Or download the release in `VERSION` (`latest` by default, or pass `--version v0.21.1` to pin one) from GitHub and check its GPG signature and `SHA256SUMS.txt` (needs `gpg` and `gpgv`):

   ```bash
   python3 scripts/build.py --out dist
   ```

2. Run the smoke tests (the browser part needs `pip install --require-hashes --no-deps -r requirements-test.txt`):

   ```bash
   python3 scripts/smoke_test.py --dist dist
   ```

3. Serve `dist/` on localhost to test the service worker and install prompt:

   ```bash
   python3 -m http.server 8765 --directory dist
   ```

4. Open `http://localhost:8765/` in a browser.

</details>

## Licenses

- This repository uses the Apache-2.0 license (see [LICENSE](./LICENSE)).
- The icons in [pwa/icons/](./pwa/icons/) come from [filmcraft](https://github.com/storytold/filmcraft) ([assets/app-icon/filmcraft-1024.png](https://github.com/storytold/filmcraft/blob/main/assets/app-icon/filmcraft-1024.png)) under the MIT or Apache-2.0 license (see [pwa/icons/LICENSE.txt](./pwa/icons/LICENSE.txt)).

---

Not affiliated with or endorsed by the [ArtCraft Team](https://github.com/storytold).

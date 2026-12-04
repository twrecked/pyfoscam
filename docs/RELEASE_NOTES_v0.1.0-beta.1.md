# 🚀 pyfoscam v0.1.0-beta.1 — Initial Beta Release

> ### 📢 Beta Release Notice
> **pyfoscam** has moved out of alpha into its first beta release!
>
> Feedback, testing, and issue reports are welcome on [GitHub Issues](https://github.com/twrecked/pyfoscam/issues).

---

## 🌟 Highlights

`v0.1.0-beta.1` consolidates the full suite of features developed and stabilized across the alpha releases:

### 1. Modern Async-First Architecture
- Native `asyncio` core communicating directly via `aiohttp` to camera CGI proxies.
- Encapsulated threadpool offloading for synchronous FTP operations via `asyncio.to_thread`.
- Cancellation-safe motor controls with `try ... finally` guarantees across all timed actions (`ptz`, `zoom`, `focus`).

### 2. Full Hardware & Camera Control
- **PTZ & Lens:** Pan/tilt/zoom with preset recall, optical zoom in/out/stop, and manual focus near/far/stop.
- **Hardware Switches:** Sleep / privacy mode, physical status LED, video flip/mirror, night vision infrared mode, white light / spotlight, and siren alarms.
- **Audio:** Camera volume and mute control.
- **Status & Diagnostics:** Concurrent multi-endpoint state querying via `get_full_state()`.

### 3. Media & Storage Engine
- Incremental date-based FTP catalog traversal with automatic prune and date cutoffs.
- Dual-check file size stabilization and transfer verification to prevent corrupted downloads.
- Fast lossless AVI-to-MP4 remuxing using `ffmpeg` with output verification via `ffprobe`.
- Persistent local disk caching and automated retention pruning.

### 4. Click CLI
- Full command-line interface with subcommands: `config`, `info`, `status`, `snapshot`, `stream`, `ptz`, `preset`, `zoom`, `focus`, `sleep`, `wake`, `led`, `volume`, `mute`, `ir`, `flip`, `mirror`, and `media`.
- Automatic detection of Home Assistant installations with `--hass` flag.

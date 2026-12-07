# 🚀 pyfoscam v0.1.0-beta.3 — Automatic Video Thumbnail Extraction

> ### 📢 Beta Release Notice
> **pyfoscam** `v0.1.0-beta.3` adds automated thumbnail extraction from converted MP4 recordings when remote camera snapshots are absent.
>
> Feedback, testing, and issue reports are welcome on [GitHub Issues](https://github.com/twrecked/pyfoscam/issues).

---

## 🌟 Highlights

### 1. Automatic Video Thumbnail Generation
* **Fallback Extraction via `ffmpeg`**:
  * Added `extract_video_thumbnail(source_video, dest_jpg)` to `transcode.py`.
  * In `download_recording()`, if a remote camera snapshot was not downloaded (such as when snapshots are disabled on the camera or `--no-snaps` is used during discovery), `pyfoscam` now extracts a frame directly from the remuxed `.mp4` into the local thumbnail path (`<clip_id>.jpg`).
  * Ensures that local media libraries and frontend cards always display thumbnails without requiring raw snapshot files to exist on the camera's SD card.

---

## 📦 Changes by Scope

* **`feat(media)`**: Auto-generate thumbnail from video when remote snapshot is absent.
* **`chore(release)`**: Prepare `pyfoscam v0.1.0-beta.3`.
* **`test`**: Unit test for `extract_video_thumbnail()`.

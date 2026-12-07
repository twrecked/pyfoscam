# 🚀 pyfoscam v0.1.0-beta.2 — Alarm Snapshot Controls & Fast Media Cataloging

> ### 📢 Beta Release Notice
> **pyfoscam** `v0.1.0-beta.2` introduces granular alarm snapshot controls, high-speed media discovery options, and resilient Home Assistant storage integration.
>
> Feedback, testing, and issue reports are welcome on [GitHub Issues](https://github.com/twrecked/pyfoscam/issues).

---

## 🌟 Highlights

### 1. Alarm Snapshot Linkage Controls
* **Granular Linkage Management**: Added `get_alarm_snapshots()` and `set_alarm_snapshots(enabled: bool)` to `FoscamCamera`.
  * Allows querying and toggling the snapshot bitmask flag (`0x04`) independently across motion detection (`getMotionDetectConfig` / `getMotionDetectConfig1`) and human detection (`getHumanDetectConfig`).
  * Preserves all other alarm actions including SD video recording (`8`), push notifications (`128`), and email alerts (`2`).
* **CLI Commands**:
  * Added `pyfoscam motion snapshots [status|enable|disable|on|off] [CAMERA]` and top-level alias `pyfoscam motion-snapshots`.
  * Included alarm snapshot status in `pyfoscam status` output and `client.get_full_state()`.

### 2. Fast Media Discovery (`--no-snaps`)
* **Bypass Snapshot Traversal**:
  * Added `include_snapshots: bool = True` to `FoscamFTPClient.list_media()` and `FoscamMediaLibrary.refresh()`.
  * Added `--no-snaps` flag to `pyfoscam media list`.
  * Bypasses traversing thousands of snapshot JPEG files over slow embedded camera FTP connections, reducing uncached listing times from minutes to seconds.

### 3. Home Assistant Media Storage & Empty Storage Resilience
* **Storage Directory Alignment**: Updated `read_hass_config()` in `config.py` to auto-detect sibling `<site>-media/foscam/<slug>` directories used by containerized or customized Home Assistant installs, ensuring CLI commands find and reuse Home Assistant's local caches.
* **Empty Card Handling**: Made FTP camera directory discovery resilient when `/IPCamera` has no subdirectories yet (e.g. on freshly formatted or new SD cards), returning empty results rather than raising an unhandled exception.

---

## 📦 Changes by Scope

* **`feat(client)`**: Add `get_alarm_snapshots()` and `set_alarm_snapshots()` to `FoscamCamera`.
* **`feat(cli)`**: Add `motion snapshots` subcommands and `--no-snaps` option to `media list`.
* **`feat(media)`**: Support `include_snapshots=False` in FTP client and media library.
* **`fix(config)`**: Align Home Assistant media directory resolution for sibling storage.
* **`fix(ftp)`**: Handle empty `/IPCamera` directories gracefully.
* **`test`**: Comprehensive unit tests covering snapshot linkage, fast cataloging, and storage resolution.

# NodeX Conference Paper Revision Report

**Deliverables produced:**
- [NodeX_Conference_Paper_Revised.docx](file:///home/rexy/Projects/Coding/NodeX/NodeX_Conference_Paper_Revised.docx) — Revised conference paper in Springer LNCS A4 format (`12.2 cm × 19.3 cm` text area, numbered sections 1–9, Tables 1–8, Figs. 1–4, Algorithm 1, References [1]–[13]).
- [REVISION_REPORT.md](file:///home/rexy/Projects/Coding/NodeX/REVISION_REPORT.md) — This verification and revision summary.

*(The original `NodeX_Conference_Paper_LNCS.docx` was not present in the repository directory—its full text was supplied directly in the revision request—and no existing repository files were overwritten or modified.)*

---

## 1. Sections Modified

- **Abstract & Keywords**: Updated to reflect the actual BLE GATT + smoothed RSSI + 3-tick debounce + 15 s grace-period mechanism, FastAPI/Uvicorn/Bleak/psutil/OpenCV/SQLite stack, React/Vite Dashboard 2, and the empirical scope (47 daemon runs, 20 real-hardware runs, 515 local SQLite rows).
- **Section 1 (Introduction)**: Aligned contribution claims with the implemented connection-and-smoothed-RSSI detector, offline SQLite queue, code-audited Supabase schema, dual dashboards, and repository-derived validation.
- **Section 2 (Background and Related Work)**: Updated Section 2.1, Table 1, and Section 2.3 so RSSI literature motivates the implemented 5-sample moving-average + 3-tick debounce + grace-period state machine, and Table 1 accurately describes the ESP32 GATT token and local/cloud actions.
- **Section 3 (System Design — Sections 3.1–3.7)**:
  - **Fig. 1 (Architecture)** regenerated without Telegram or OLED references; updated to show FastAPI/Uvicorn/WebSocket loopback server, SQLite offline queue (`nodex_queue.db`), webcam/location collectors, and React/Vite + Leaflet Dashboard 2.
  - **Section 3.3**: Clarified verified GATT name (`"NodeX"`), MAC (`B4:BF:E9:22:87:62`), UUIDs (`4fafc201-...`, `...26a8` returning `"NodeX ready"`), and noted absence of ESP32 firmware source and unexercised battery characteristic (`...26a9`).
  - **Section 3.4**: Corrected security states to match the actual 7-state `SecurityState` enum (`DISARMED`, `ARMED`, `BLE_LOST`, `GRACE_PERIOD`, `SECURITY_EVENT`, `RECOVERED`, `LOCKED`) and session-only salted SHA-256 PIN.
  - **Section 3.5, Fig. 2, & Algorithm 1**: Rewritten to match `DashBoard1/nodex/ble/manager.py` and `DashBoard1/nodex/monitor/monitor.py` (`signal_ok = ble.connected and rssi_smooth >= rssi_threshold`, `BAD_READING_THRESHOLD = 3`, 15 s grace, exponential BLE reconnect backoff).
  - **Section 3.6**: Corrected offline queue status from "planned/unconfirmed" to **implemented** (`nodex_queue.db`), and documented webcam 20-slot ring buffer, WinRT/OSM/IP location tracking, and the `enable_location` flag bypass in `_camera_loop()`.
  - **Section 3.7**: Added accurate details of Dashboard 1 (FastAPI/WebSocket/Web Audio) and Dashboard 2 (React 18, Vite, Tailwind, Leaflet, 8 routes, strictly read-only queries, and static fallback values in `Token.jsx`).
- **Section 4 (Data Model and Access Control — Table 2)**: Replaced the 8 fictional/draft tables (`devices`, `pairings`, `device_status`, `system_telemetry`, `security_events`, `system_logs`) with the 6 actual SQL tables (`laptops`, `events`, `heartbeats`, `alerts`, `captures`, `locations`) and 2 Storage buckets (`security-images`, `intruder-captures`), plus code-audit findings on `auth.uid()` RLS gaps and `service_role` key misconfiguration.
- **Section 5 (Implementation — Table 3, Figs. 3–4)**: Replaced erroneous `Flask 3.1.2` and unverified patch versions with verified dependencies from `DashBoard1/requirements.txt`, `DashBoard2/package.json`, and `nodex.log` (`Python 3.13`). Added explicit evidence caveat on Fig. 4's counters (`119 / 24 / 22 / 12`). *(Note: since the original bitmap images for Figs. 3–4 were not stored in the repository, clean framed placeholder figures preserve Fig. 3–4 numbering so the original bitmaps can be re-inserted if desired.)*
- **Section 6 (Results and Discussion — Tables 4–7)**: Replaced the pending-only evaluation section with quantitative functional evidence extracted from `nodex.log` and `nodex_queue.db`, stage-by-stage real-hardware lock/reconnect timings, explicit answers to all 8 validation questions, updated pending benchmark matrix (Table 6), and qualitative comparison (Table 7).
- **Section 7 (Threats and Limitations — Table 8)**: Updated with code/config audit findings (`service_role` in `.env`, missing `auth.uid()` in RLS, `asyncio.suppress` bug, unconditional location sync, unauthenticated BLE).
- **Section 8 (Future Work) & Section 9 (Conclusion)**: Prioritised bug/security fixes, controlled measurements, cryptographic BLE bonding, and brief mention of planned remote messaging (Telegram/email) alerts; restrained conclusion matching verified evidence.

---

## 2. Extracted Project Values and Exact Sources

| Metric / Value | Extracted Figure | Exact Source |
|---|---|---|
| Total logged daemon sessions | `47` (`20` `mock=False`, `27` `mock=True`), `3,046` lines | `DashBoard1/data/logs/nodex.log` (4 Oct – 7 Nov 2026) |
| Physical ESP32 BLE connections | `17` connects (`10` post-disconnect reconnects), target MAC `B4:BF:E9:22:87:62` | `nodex.log` (`mock=False` sessions S23, S37, S38, S39, S40, S45, S46) |
| BLE connect latency (`Connecting -> BLE connected`) | `2.0–15.0 s` (mean `4.53 s`, `n = 17`) | `nodex.log` (`mock=False` timestamps) |
| GATT status reads (`"NodeX ready"`) | `14` reads (`0` battery char reads) | `nodex.log` (`ESP32 status/firmware: NodeX ready`) |
| Unexpected BLE disconnections (`mock=False`) | `15` events | `nodex.log` (`BLE device disconnected unexpectedly`) |
| Armed separation sequences (`mock=False`) | `13` `GRACE_PERIOD` entries; `9` `LockWorkStation` calls; `4` manual disarms | `nodex.log` (sessions S33, S36, S37, S38, S40, S42, S44, S45, S46) |
| Real-hardware lock timings (5 connected-then-disconnected runs) | `disconnect -> BLE_LOST`: `2–9 s`; `BLE_LOST -> GRACE_PERIOD`: `1–4 s`; `GRACE_PERIOD -> LockWorkStation`: `15–16 s`; end-to-end: `19–26 s` | `nodex.log` (S37, S38, S40, S45, S46) |
| Real-hardware reconnect intervals | `4–78 s` across `10` reconnects (backoff `1, 2, 4, 8, 16, 32, 60 s`) | `nodex.log` (S23, S37, S38, S40, S45) |
| `asyncio.suppress` `AttributeError` failures | `14` occurrences | `nodex.log` (Oct 30 – Nov 2) & `DashBoard1/nodex/ble/manager.py` L286, L339 |
| Local SQLite `events` rows | `190` total; `190/190 (100%)` synced (`40 BLE_LOST`, `34 ARM`, `30 MANUAL_TEST`, `20 DISARM`, `18 SECURITY_EVENT`, `15 ALERT_TELEGRAM`, `15 GRACE_STARTED`, `10 TOKEN_RECOVERED`, `8 SIMULATED_BLE_LOST`) | `DashBoard1/data/nodex_queue.db` (`events` table) |
| `TOKEN_RECOVERED` provenance | `9` from `_demo_loop()`, `1` (`#21`, `rssi=-72`, `rssi_smooth=-74.8 dBm`) from `mock=True` (S14), `0` from `mock=False` | `nodex_queue.db` correlated with `nodex.log` and `DashBoard1/main.py` |
| Local SQLite `heartbeats` rows | `325` total (`176 HEARTBEAT`, `149 LOC_*` [`147 winrt`, `2 ip-api`]); `324/325 (99.7%)` synced | `DashBoard1/data/nodex_queue.db` (`heartbeats` table) |
| Online sync latency (`synced_at - created_at < 60 s`) | Events median `4.74 s` (`0.21–46.08 s`, `n=148`); Heartbeats median `4.79 s` (`0.37–48.15 s`, `n=255`) | `DashBoard1/data/nodex_queue.db` |
| Offline outage recovery | `11+` queued events persisted across restarts during `[Errno 11001] getaddrinfo failed` (`13:54:51–14:11:32`) and flushed on reconnect | `nodex.log` (2 Nov 2026, S42–S44) |
| Telemetry ranges in SQLite | Laptop battery `27%–80%`; smoothed RSSI `-127.0` to `-41.0 dBm` | `DashBoard1/data/nodex_queue.db` (`heartbeats`) |
| Webcam capture files | `20` files (`3` real frames `18,111–29,002 B`; `17` shuttered/fallback `6,670 B`) | `DashBoard1/data/captures/photo_1..20.jpg` |
| Configuration parameters | `grace_period_seconds=15`, `rssi_threshold=-75`, `rssi_window_size=5`, `heartbeat_interval_seconds=30`, `camera_interval_seconds=30`, `camera_max_photos=20`, `BAD_READING_THRESHOLD=3`, `SYNC_INTERVAL=10` | `DashBoard1/data/nodex_config.json`, `settings.py`, `monitor.py`, `supabase_sync.py` |
| Unit tests in repository | `24` unit tests across `8` files (inspected statically; not executed in Linux environment) | `DashBoard1/tests/test_*.py` |

---

## 3. Verification of Original Fig. 4 Counters

The Dashboard 2 screenshot in the original paper (Fig. 4) shows `TOTAL EVENTS: 119`, `BLE DISCONNECTS: 24`, `RECOVERIES: 22`, and `ALERTS FIRED: 12`. **These figures could NOT be independently confirmed from the repository** (`nodex_queue.db` holds `190` events, `40` `BLE_LOST`, `10` `TOKEN_RECOVERED` [9 demo, 1 mock], and `0` rows in `alerts`; additionally, `scripts/seed_demo.py` inserts demo `TOKEN_RECOVERED` and `alerts` rows into Supabase). Consequently, Fig. 4 is presented strictly as **functional evidence of cloud UI retrieval**, and its counters are explicitly excluded from verified experimental measurements.

---

## 4. Incomplete Features and Code/Configuration Defects Identified

1. **ESP32 firmware source absent**: No `.ino`/`.cpp`/ESP-IDF source exists in the repository; firmware behaviour is only observable via BLE GATT reads (`"NodeX ready"`).
2. **BLE security & battery GATT incomplete**: `BLEManager` notes `BLE bonding / challenge-response is NOT yet implemented`; `ESP32_CHAR_BATTERY` (`...26a9`) is a TODO placeholder never read in logs.
3. **`asyncio.suppress` bug (`DashBoard1/nodex/ble/manager.py` L286, L339)**: Raises `AttributeError` when stopping `_rssi_watcher_loop()` (14 log occurrences), killing live RSSI streaming after reconnects (`rssi: null` in Nov 2 events).
4. **Duplicate event inserts (`DashBoard1/nodex/monitor/monitor.py`)**: `_trigger_security_event()` enqueues two `SECURITY_EVENT` rows per lock (L359 & L369); `_on_ble_disconnected()` enqueues `BLE_LOST` even when `DISARMED` and duplicates `BLE_LOST` when `ARMED`.
5. **Access-control / key-handling gaps**:
   - `DashBoard1/.env`, `DashBoard2/.env`, `DashBoard1/.env.example`, and `scripts/seed_demo.py` assign a `service_role` JWT to `SUPABASE_ANON_KEY` / `VITE_SUPABASE_ANON_KEY`, bypassing RLS if deployed as configured.
   - `DashBoard1/supabase/schema.sql` and `DashBoard2/supabase/dashboard2_read.sql` check `auth.role() = 'authenticated'` or `true` rather than per-user `auth.uid()` ownership.
6. **Hardcoded UI fields (`DashBoard2/src/pages/Token.jsx`)**: Displays static `24:6F:28:••:••:••`, `NodeX-ESP32-v1.2.0`, and `88%` battery instead of live beacon telemetry.
7. **Location privacy toggle ignored (`DashBoard1/main.py` L318)**: `_camera_loop()` calls `sync_location()` every 30 s regardless of `settings.enable_location` (`false` in `nodex_config.json`).

---

## 5. Telegram Removal Summary

- Confirmed in `nodex.log` (all 47 runs: `TELEGRAM_BOT_TOKEN not set — Telegram alerts disabled`), `nodex_config.json` (`telegram_chat_id: null`), `requirements.txt` (`python-telegram-bot` absent), and `nodex_queue.db` (`alerts` table has `0` rows; `15` `ALERT_TELEGRAM` rows in `events` came from `_demo_loop()`).
- Excluded Telegram from the current architecture (Fig. 1), workflow (Fig. 2), implementation, data model/results claims, and Dashboard 1/2 active alerting descriptions.
- Preserved implemented local alerts (Dashboard 1 WebSocket visual alert + `AudioContext` alarm with session-PIN silence, `pystray` system tray state indicator, and `LockWorkStation()`).
- Mentioned external messaging alerts (Telegram/email) briefly only in **Section 8 (Future Work)** as a planned non-operational enhancement.

---

## 6. Key Inconsistencies Between Original Paper and Actual Implementation

1. **Detection signal**: Original paper claimed presence-over-time *without* signal strength (`RSSI`); actual code uses persistent `BleakClient` GATT connection **plus** 5-sample moving-average RSSI (`rssi_smooth >= -75 dBm`) and 3-tick debounce.
2. **Web framework**: Original paper Table 3 listed `Flask 3.1.2`; actual code uses `FastAPI`, `Uvicorn`, and `WebSockets` (and Dashboard 2 uses `React 18`, `Vite 5`, `Tailwind CSS`, and `Leaflet`).
3. **Offline queue**: Original paper Section 3.6 called the SQLite queue an unconfirmed enhancement; it is **implemented and verified** (`DashBoard1/nodex/sync/queue.py`, `nodex_queue.db`).
4. **Supabase tables**: Original paper Table 2 listed 8 tables (`devices`, `pairings`, `device_status`, `system_telemetry`, `security_events`, `system_logs`, `laptops`, `alerts`); actual SQL uses 6 tables (`laptops`, `events`, `heartbeats`, `alerts`, `captures`, `locations`) plus 2 Storage buckets.
5. **Security states**: Original paper Section 3.4 listed informal state names (`Connected`, `Disconnected`, `Armed`, `Threat detected`, `Recovered`, `Offline`); actual `SecurityState` enum has 7 states (`DISARMED`, `ARMED`, `BLE_LOST`, `GRACE_PERIOD`, `SECURITY_EVENT`, `RECOVERED`, `LOCKED`).
6. **Hardware OLED**: Original Fig. 1 listed `OLED` on the ESP32; no OLED exists in code or Fig. 3.
7. **Key handling**: Original paper claimed browser/client used only the publishable key with RLS isolation; actual `.env` files held `service_role` tokens and SQL policies lack `auth.uid()`.

---

## 7. Experiments Still Needed

1. Fix `asyncio.suppress`, duplicate `SECURITY_EVENT`/`BLE_LOST` logging, and `enable_location` gating, then run **controlled short-interruption / false-alert trials** on physical ESP32 hardware (`GRACE_PERIOD -> RECOVERED -> ARMED`) across indoor distances (1–10 m) and obstacles.
2. Measure **RSSI vs. distance** and **detection delay distributions** across configurable grace periods (e.g., 5 s, 10 s, 15 s, 30 s).
3. Measure **Python daemon CPU (%) and RAM (MB) overhead** and **ESP32 battery runtime (hours)** at a fixed advertising/connection interval.
4. Execute **BLE spoofing/copy-name tests** (after implementing bonding/challenge-response).
5. Replace `service_role` keys with true `anon` keys, add `auth.uid()` RLS policies, and perform **two-account cross-user access denial tests**.
6. Execute the **24 unit tests** in `DashBoard1/tests/` on the target Windows 10/11 Python 3.13 environment and record the test output.

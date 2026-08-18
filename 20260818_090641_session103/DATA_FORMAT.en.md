# RoboCap Data Format Guide

[中文](DATA_FORMAT.zh.md)

How to parse a recording session: file names, the two clocks, MP4 / SQLite metadata, and how to turn video-relative PTS into **Linux monotonic** time on the same axis as IMU / magnetometer samples.

This document describes the **latest** firmware (sample `version=1.2.16`, `structure_version=V4G`). If your files have fewer metadata fields, the recorder is older: parse the keys that exist. Missing keys do not mean the file is corrupt.

**Every data file carries metadata**: each MP4 → container format tags; each `.db` → a `metadata` table. Read metadata before parsing sample rows.

You need `ffprobe` (preferably with `ffmpeg`) and Python 3. The `sqlite3` CLI is optional; the Python stdlib works without it.

- [Quick start](#quick-start)
- [1. Files](#1-files)
- [2. Clocks and units](#2-clocks-and-units)
- [3. Video](#3-video)
- [4. SQLite](#4-sqlite)
- [5. Align video and sensors](#5-align-video-and-sensors)
- [6. FAQ](#6-faq)
- [Appendix: this sample](#appendix-this-sample)

---

## Quick start

Alignment is this formula:

```text
t_mono_ns = int(comment) * 1000 + pts * 1_000_000_000 // 90000
```

| You have | Unit | Use |
|----------|------|-----|
| Folder name `YYYYMMDD_HHMMSS` | UTC wall clock | Archive the session; **not** a frame time |
| MP4 `comment` | **microseconds (µs)** | Absolute monotonic time of PTS=0 on that camera |
| MP4 `pts` | `time_base=1/90000`, from 0 | Offset from the first frame |
| DB `timestamp` | **nanoseconds (ns)** | Already absolute monotonic; compare to `t_mono_ns` |

1. Check `key_version`: `0` means you can play the file; `> 0` means encrypted — handle `encryption_key` first.
2. Read **that MP4’s** `comment` (cameras differ by tens of µs; **do not share** one value).
3. Apply the formula to get `t_mono_ns` per frame.
4. Nearest-neighbor or interpolate in the IMU / magnetometer DBs on `timestamp`.
5. Older firmware may omit `comment`. Without it you cannot recover absolute monotonic time this way.

```bash
# encryption + basetime (numeric)
ffprobe -v quiet -show_entries format_tags=key_version,comment -of csv=p=0 video.mp4

# relative PTS: no header; columns pts,pts_time
ffprobe -v quiet -select_streams v:0 -show_entries packet=pts,pts_time -of csv=p=0 video.mp4

# sensor metadata + time range (see section 5 if you have no sqlite3 CLI)
sqlite3 imu_left.db "SELECT key, value FROM metadata ORDER BY key;"
sqlite3 imu_left.db "SELECT MIN(timestamp), MAX(timestamp), COUNT(*) FROM acc_data;"
```

On PowerShell, write each command on one line; do not use bash `\` continuations.

---

## 1. Files

```text
YYYYMMDD_HHMMSS_sessionN/          # session start in UTC, e.g. 20260818_090641 = 2026-08-18 09:06:41
  robocap_segmentK_<stream>.<ext>  # split by segment
```

| File | Contents | Metadata |
|------|----------|----------|
| `robocap_segment1_video_{left,left_eye,left_front,right,right_eye,right_front}.mp4` | Six cameras, HEVC 1920×1080, nominal 30 fps | MP4 format tags |
| `robocap_segment1_imu_left.db` | Left IMU: `acc_data` + `gyro_data` | table `metadata` |
| `robocap_segment1_imu_right.db` | Right IMU: same | table `metadata` |
| `robocap_segment1_mag_middle.db` | Middle magnetometer: `mag_data` | table `metadata` |

If no RoboWrist is bound, `subdevices` is empty; file names stay the same.

---

## 2. Clocks and units

The two clocks **cannot** be converted into a precise wall-clock time per frame. `release_date` (this sample `20260816-103823`) is the firmware date, not the session time.

```mermaid
flowchart LR
  folderName["folder name UTC"] --> archive["archive only"]
  commentUs["comment microseconds"] --> absNs["t_mono_ns"]
  ptsRel["pts from 0"] --> absNs
  absNs --> join["align with DB timestamp"]
  dbNs["DB timestamp nanoseconds"] --> join
```

| Stream | Nominal rate | Time |
|--------|--------------|------|
| IMU accel / gyro | 200 Hz | DB `timestamp`, ns |
| Magnetometer | 100 Hz | same |
| Video | 30 fps | `comment` (µs) + relative PTS |

Verified on this sample: acc / gyro median interval about `5_008_800 ns` (~199.65 Hz); magnetometer about `10_000_000 ns` (100 Hz). Estimate rate from the **median** (gyro startup can sit near ~5.4 ms). Sensors span ~20.9 s, video ~18.97 s; the video window sits inside the sensor window.

Without a paired `(utc, monotonic)` anchor you **cannot** map a frame’s monotonic time to UTC. Monotonic time resets across reboot; do not compare values from different boots.

---

## 3. Video

```bash
ffprobe -v quiet -print_format json -show_format -show_streams robocap_segment1_video_left.mp4
```

Number only (no `TAG:` prefix):

```bash
ffprobe -v quiet -show_entries format_tags=comment -of csv=p=0 robocap_segment1_video_left.mp4
```

`-of default=nw=1` prints `TAG:comment=23923486948`; parse the integer after `=`.

### 3.1 Format tags

The table is the **latest** field set. Older builds may omit some keys. `encryption_key` appears only when the file is encrypted.

In scripts use `tags.get("comment")`; do not assume every key exists.

#### Alignment and encryption (read these first)

| Field | This sample | Meaning |
|-------|-------------|---------|
| **`comment`** | see [appendix](#appendix-this-sample) | **Monotonic baseline of PTS=0, in µs**. Each camera is independent; values differ by tens of µs |
| `key_version` | `0` | `0` = not encrypted, play as-is; `> 0` = encrypted, and `encryption_key` must be present |
| `encryption_key` | absent | Only when `key_version > 0`. Public-key-encrypted **Base64**. **MP4 only**; not in the DB |

#### Device

| Field | This sample | Meaning |
|-------|-------------|---------|
| `deviceid` | `467dd6105f2642fd` | RoboCap host ID |
| `subdevices` | 4 IDs, comma-separated | **RoboWrist** device IDs. Unbound wrist = empty string, not an error |
| `host` | `NONE` | Host identifier |
| `imu` | `icm42688p` | IMU part |
| `mag` | `mmc5983ma` | Magnetometer part |
| `camera` | `sc233hgs` | Camera sensor part |

#### Product and version

| Field | This sample | Meaning |
|-------|-------------|---------|
| `product` | `robocap` | Product name |
| `version` | `1.2.16` | Firmware / software version |
| `structure_version` | `V4G` | Data layout version |
| `pcb_version` | `V1.1.1` | PCB version |
| `release_date` | `20260816-103823` | Firmware release datetime |
| `username` / `author` | `frodobots` | User / organization |

#### Container (usually ignorable)

`major_brand=isom`, `minor_version=512`, `compatible_brands=isomiso2mp41`, `encoder=Lavf60.16.100`.

### 3.2 Encryption

```bash
ffprobe -v quiet -show_entries format_tags=key_version,encryption_key -of default=nw=1 video.mp4
```

An unencrypted sample prints only `TAG:key_version=0`. An encrypted file also has `TAG:encryption_key=<Base64>`. That value is ciphertext, not a plaintext content key. Decrypt it with the matching private key using the scheme selected by `key_version`, then decrypt the bitstream.

### 3.3 Bitstream (needed for PTS)

HEVC Main `hvc1`, 1920×1080, `yuvj420p` (full range), `time_base=1/90000`, `start_pts=0`. Nominal `r_frame_rate=30/1`; `avg_frame_rate` is about 30.05. This sample is ~18.97 s and ~570 frames (`left_front` is 569).

PTS **starts at 0**. The second packet is about `pts=2988` (`0.033200` s = `2988/90000`).

### 3.4 Relative PTS → absolute monotonic

```text
t_mono_ns = int(comment) * 1000 + pts * 1_000_000_000 // 90000
```

Or with `pts_time` in seconds: `int(comment)*1000 + pts_time*1e9`. Prefer integer `pts` when matching sensors.

```bash
ffprobe -v quiet -select_streams v:0 \
  -show_entries packet=pts,pts_time,duration,duration_time,flags \
  -of csv=p=0 \
  robocap_segment1_video_left.mp4
```

`csv=p=0` prints **no header**. Column order matches `-show_entries`. First packets:

```text
0,0.000000,2988,0.033200,K__
2988,0.033200,3013,0.033478,___
6001,0.066678,2991,0.033233,___
```

Extract the picture at relative `0.033200` s (absolute time still comes from the formula, not file mtime):

```bash
ffmpeg -ss 0.033200 -i robocap_segment1_video_left.mp4 -frames:v 1 frame.png
```

Emit every frame:

```python
import json
import subprocess

video = "robocap_segment1_video_left.mp4"

def ffprobe_json(*args):
    return json.loads(subprocess.check_output(["ffprobe", "-v", "quiet", *args], text=True))

fmt = ffprobe_json("-print_format", "json", "-show_format", "-show_streams", video)
tags = fmt["format"].get("tags") or {}
comment = tags.get("comment")
if not comment:
    raise SystemExit("missing comment: firmware too old or file incomplete; cannot recover absolute monotonic time")
if int(tags.get("key_version", "0")) > 0:
    raise SystemExit("video is encrypted; handle encryption_key first")

comment_us = int(comment)
num, den = map(int, fmt["streams"][0]["time_base"].split("/"))
assert num == 1

pkts = ffprobe_json(
    "-select_streams", "v:0",
    "-show_entries", "packet=pts,pts_time",
    "-print_format", "json",
    video,
)["packets"]

frames = []
for i, p in enumerate(pkts):
    pts = int(p["pts"])
    t_mono_ns = comment_us * 1000 + pts * 1_000_000_000 // den
    frames.append((i, pts, float(p["pts_time"]), t_mono_ns))

print(frames[:3])  # (index, pts, pts_time_s, t_mono_ns)
```

---

## 4. SQLite

Every `.db` **has** a `metadata` table, plus one or more sample tables. `timestamp` is **ns**.

If you have no `sqlite3` CLI, use the Python in section 5.

```bash
sqlite3 robocap_segment1_imu_left.db ".schema"
sqlite3 robocap_segment1_imu_left.db "SELECT key, value FROM metadata ORDER BY key;"
```

### 4.1 Table `metadata`

Present on every IMU / magnetometer file; not optional. Older versions may have fewer than 14 rows.

```sql
CREATE TABLE metadata (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
);
```

Key meanings match [3.1](#31-format-tags) (`deviceid`, `subdevices`, `key_version`, `version`, …). In this sample the three databases share the same `metadata`.

MP4-only: `comment`, `encryption_key`, and container tags such as `major_brand` / `encoder`. DB `key_version` only tells you whether the session used encryption; decrypting video still needs that camera’s MP4 `encryption_key`.

When reading, use `dict(...).get("subdevices", "")` so older firmware and an unbound wrist both work.

### 4.2 IMU: `acc_data` / `gyro_data`

```sql
CREATE TABLE acc_data (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  imuid_ INTEGER, x INTEGER, y INTEGER, z INTEGER, timestamp INTEGER
);
CREATE TABLE gyro_data (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  imuid_ INTEGER, x INTEGER, y INTEGER, z INTEGER, timestamp INTEGER
);
```

| Column | Meaning |
|--------|---------|
| `id` | Auto-increment row id |
| `imuid_` | Instance ID. This sample: right IMU = `1`, left IMU = `2`. Each DB has one ID; confirm filename + `imuid_` |
| `x,y,z` | Raw counts, near signed 16-bit. **No full-scale field; do not convert to g / dps.** Accel values near ±32767 may be saturated |
| `timestamp` | monotonic **nanoseconds** |

### 4.3 Magnetometer: `mag_data`

```sql
CREATE TABLE mag_data (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  imuid_ INTEGER, mag_x INTEGER, mag_y INTEGER, mag_z INTEGER, timestamp INTEGER
);
```

`imuid_` is `3` (middle) in this sample. `mag_*` are raw counts; **do not convert to µT**.

---

## 5. Align video and sensors

```python
import sqlite3

con = sqlite3.connect("robocap_segment1_imu_left.db")
con.row_factory = sqlite3.Row
meta = dict(con.execute("SELECT key, value FROM metadata"))
print(meta.get("deviceid"), meta.get("version"), meta.get("subdevices", ""))

rows = con.execute(
    "SELECT id, imuid_, x, y, z, timestamp FROM acc_data ORDER BY timestamp"
).fetchall()
print(len(rows), rows[0]["timestamp"], rows[-1]["timestamp"])
con.close()
```

Given a frame `t_mono_ns` (section 3.4), nearest-neighbor error is typically under 2.5 ms at 200 Hz:

```python
import sqlite3

def nearest(con, table, t_mono_ns, cols="x, y, z, timestamp"):
    q = f"""
    SELECT {cols}, ABS(timestamp - ?) AS dt
    FROM {table}
    ORDER BY dt
    LIMIT 1
    """
    return con.execute(q, (t_mono_ns,)).fetchone()

t_mono_ns = 23923520134666  # example: second frame of left video

con = sqlite3.connect("robocap_segment1_imu_left.db")
print("acc", nearest(con, "acc_data", t_mono_ns))
print("gyro", nearest(con, "gyro_data", t_mono_ns))
con.close()

con = sqlite3.connect("robocap_segment1_mag_middle.db")
print("mag", nearest(con, "mag_data", t_mono_ns, "mag_x, mag_y, mag_z, timestamp"))
con.close()
```

A full-table `ORDER BY ABS(...)` is fine for a short segment. Time window:

```sql
-- t0 = comment_us * 1000
-- t1 = t0 + duration_s * 1e9
SELECT timestamp, x, y, z FROM acc_data
WHERE timestamp BETWEEN 23923486948000 AND 23942453492000
ORDER BY timestamp;
```

For smoother series, linearly interpolate between adjacent IMU samples; nearest-neighbor is usually enough at 200 Hz.

---

## 6. FAQ

| Situation | What to do |
|-----------|------------|
| Fewer metadata fields than this doc | Older firmware. Use `.get()`. You need `comment` for time alignment |
| `key_version > 0` | Encrypted. Unwrap `encryption_key` first; it is not a plaintext key, and ffmpeg will not decode as-is |
| Empty `subdevices` | No RoboWrist bound; that is normal |
| Using the folder time as a frame time | Wrong. That is UTC for archiving; frames are monotonic |
| Sharing one `comment` across six cameras | Wrong. Each file differs by tens of µs |
| Forgetting to multiply `comment` by 1000 | Wrong. `comment` is **µs**, the DB is **ns** |
| Treating `x,y,z` as g / dps / µT | Wrong. No sensitivity is stored |
| Gyro mean interval is not 5 ms | Use the median; startup can be ~5.4 ms |
| Comparing timestamps across reboots | Don’t. Monotonic time restarts |
| `sqlite3` is not a command on Windows | Use Python `sqlite3`; do not break ffprobe lines with `\` |

---

## Appendix: this sample

Session `20260818_090641_session103` (UTC `2026-08-18 09:06:41`), `deviceid=467dd6105f2642fd`.

| Video | `comment` (µs) | basetime (ns) |
|-------|----------------|---------------|
| `video_left` | `23923486948` | `23923486948000` |
| `video_left_eye` | `23923486905` | `23923486905000` |
| `video_left_front` | `23923486929` | `23923486929000` |
| `video_right` | `23923486887` | `23923486887000` |
| `video_right_eye` | `23923486857` | `23923486857000` |
| `video_right_front` | `23923486966` | `23923486966000` |

| DB | `imuid_` | Rows | timestamp range (ns) |
|----|----------|------|----------------------|
| `imu_left` acc / gyro | 2 | 4176 / 4169 | acc `[23922380318021, 23943292294513]` |
| `imu_right` acc / gyro | 1 | 4203 / 4195 | same magnitude, ~1–2 ms earlier |
| `mag_middle` | 3 | 2101 | `[23922461263823, 23943461264458]` |

All video basetimes fall inside the left IMU range, so they can be joined directly.

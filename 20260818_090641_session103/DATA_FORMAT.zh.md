# RoboCap 数据解析说明

[English](DATA_FORMAT.en.md)

怎么读一次录制会话里的视频和传感器：文件怎么命名、两套时钟、MP4 / SQLite 的 metadata、以及如何把视频相对 PTS 还原成和 IMU / 磁力计同一条 **Linux monotonic** 时间轴。

本文按**当前最新**固件编写（样本 `version=1.2.16`，`structure_version=V4G`）。你拿到的文件若 metadata 更少，是录制端版本较旧，按实际存在的字段解析即可，不是文件损坏。

**每一份数据都带 metadata**：每路 MP4 → 容器 format tags；每个 `.db` → `metadata` 表。解析帧数据前先读 metadata。

需要：`ffprobe`（建议连同 `ffmpeg`）、Python 3。`sqlite3` CLI 可选，没有就用 Python 标准库。

- [最快上手](#最快上手)
- [1. 文件清单](#1-文件清单)
- [2. 时钟与单位](#2-时钟与单位)
- [3. 视频](#3-视频)
- [4. SQLite](#4-sqlite)
- [5. 把视频和传感器对齐](#5-把视频和传感器对齐)
- [6. 常见问题](#6-常见问题)
- [附录：本样本数字](#附录本样本数字)

---

## 最快上手

对齐只用这件事：

```text
t_mono_ns = int(comment) * 1000 + pts * 1_000_000_000 // 90000
```

| 你有什么 | 单位 | 用法 |
|----------|------|------|
| 文件夹名 `YYYYMMDD_HHMMSS` | UTC 墙钟 | 归档会话，**不要**当帧时间 |
| MP4 `comment` | **微秒 (µs)** | 该路视频 PTS=0 的绝对 monotonic |
| MP4 `pts` | `time_base=1/90000`，从 0 起 | 相对第一帧的偏移 |
| DB `timestamp` | **纳秒 (ns)** | 已是绝对 monotonic，直接和 `t_mono_ns` 比 |

1. 看 `key_version`：`0` 才能直接播；`> 0` 表示已加密，先处理 `encryption_key`。
2. 读该路 MP4 自己的 `comment`（各相机差几十 µs，**不要共用**）。
3. 用上面公式得到每一帧的 `t_mono_ns`。
4. 在 IMU / 磁力计库里按 `timestamp` 最近邻或插值。
5. 旧固件可能没有 `comment`：没有它就无法用本方法还原绝对时间。

```bash
# 是否加密、basetime（数字）
ffprobe -v quiet -show_entries format_tags=key_version,comment -of csv=p=0 video.mp4

# 相对 PTS：无表头，列为 pts,pts_time
ffprobe -v quiet -select_streams v:0 -show_entries packet=pts,pts_time -of csv=p=0 video.mp4

# 传感器 metadata + 时间范围（无 sqlite3 CLI 时见第 5 节 Python）
sqlite3 imu_left.db "SELECT key, value FROM metadata ORDER BY key;"
sqlite3 imu_left.db "SELECT MIN(timestamp), MAX(timestamp), COUNT(*) FROM acc_data;"
```

PowerShell 请写成一行，不要用 bash 的 `\` 续行。

---

## 1. 文件清单

```text
YYYYMMDD_HHMMSS_sessionN/          # 会话开始的 UTC，例如 20260818_090641 = 2026-08-18 09:06:41
  robocap_segmentK_<stream>.<ext>  # 按 segment 切分
```

| 文件 | 内容 | metadata 在哪 |
|------|------|----------------|
| `robocap_segment1_video_{left,left_eye,left_front,right,right_eye,right_front}.mp4` | 六路相机，HEVC 1920×1080，标称 30 fps | MP4 format tags |
| `robocap_segment1_imu_left.db` | 左 IMU：`acc_data` + `gyro_data` | 表 `metadata` |
| `robocap_segment1_imu_right.db` | 右 IMU：同上 | 表 `metadata` |
| `robocap_segment1_mag_middle.db` | 中置磁力计：`mag_data` | 表 `metadata` |

未绑定 RoboWrist 时 `subdevices` 为空，文件集合仍按上面命名。

---

## 2. 时钟与单位

两套时钟**不能**互推精确墙钟。`release_date`（本样本 `20260816-103823`）是固件发布日，不是会话时间。

```mermaid
flowchart LR
  folderName["文件夹名 UTC"] --> archive["只用于归档"]
  commentUs["comment 微秒"] --> absNs["t_mono_ns"]
  ptsRel["pts 从 0 起"] --> absNs
  absNs --> join["与 DB timestamp 对齐"]
  dbNs["DB timestamp 纳秒"] --> join
```

| 流 | 标称采样率 | 时间 |
|----|------------|------|
| IMU 加速度计 / 陀螺仪 | 200 Hz | DB `timestamp`，ns |
| 磁力计 | 100 Hz | 同上 |
| 视频 | 30 fps | `comment`（µs）+ 相对 PTS |

本样本核实：acc / gyro 中位间隔约 `5_008_800 ns`（~199.65 Hz）；磁力计约 `10_000_000 ns`（100 Hz）。估采样率用**中位数**（gyro 启动段可能到 ~5.4 ms）。本段传感器约 20.9 s，视频约 18.97 s，视频落在传感器时间窗内。

没有成对的 `(utc, monotonic)` 锚点时，**无法**把某一帧 monotonic 映射到 UTC。关机后 monotonic 重计，不能跨开机比较。

---

## 3. 视频

```bash
ffprobe -v quiet -print_format json -show_format -show_streams robocap_segment1_video_left.mp4
```

只取数字（无 `TAG:` 前缀）：

```bash
ffprobe -v quiet -show_entries format_tags=comment -of csv=p=0 robocap_segment1_video_left.mp4
```

`-of default=nw=1` 会打出 `TAG:comment=23923486948`，解析时取 `=` 右边。

### 3.1 Format tags

下表是**最新版本**字段。旧版本可能缺若干项；`encryption_key` 仅在加密时出现。

脚本请用 `tags.get("comment")` 这类写法，不要假定每个键都在。

#### 对齐与加密（解析时先看这些）

| 字段 | 本样本 | 含义 |
|------|--------|------|
| **`comment`** | 见[附录](#附录本样本数字) | **PTS=0 的 monotonic 基线，单位 µs**。各路相机独立，相差几十 µs |
| `key_version` | `0` | `0` = 未加密，可直接打开；`> 0` = 已加密，且必有 `encryption_key` |
| `encryption_key` | 无 | 仅 `key_version > 0`。公钥加密后的 **Base64**。**只在 MP4**，DB 里没有 |

#### 设备

| 字段 | 本样本 | 含义 |
|------|--------|------|
| `deviceid` | `467dd6105f2642fd` | RoboCap 主机 ID |
| `subdevices` | 4 个 ID，逗号分隔 | **RoboWrist** 设备 ID。未绑定手腕 = 空字符串，不是错误 |
| `host` | `NONE` | 宿主标识 |
| `imu` | `icm42688p` | IMU 型号 |
| `mag` | `mmc5983ma` | 磁力计型号 |
| `camera` | `sc233hgs` | 相机传感器型号 |

#### 产品与版本

| 字段 | 本样本 | 含义 |
|------|--------|------|
| `product` | `robocap` | 产品名 |
| `version` | `1.2.16` | 固件/软件版本 |
| `structure_version` | `V4G` | 数据结构版本 |
| `pcb_version` | `V1.1.1` | PCB 版本 |
| `release_date` | `20260816-103823` | 固件发布日期时间 |
| `username` / `author` | `frodobots` | 用户 / 组织 |

#### 容器（一般可忽略）

`major_brand=isom`，`minor_version=512`，`compatible_brands=isomiso2mp41`，`encoder=Lavf60.16.100`。

### 3.2 加密

```bash
ffprobe -v quiet -show_entries format_tags=key_version,encryption_key -of default=nw=1 video.mp4
```

未加密样本只有 `TAG:key_version=0`。加密文件还有 `TAG:encryption_key=<Base64>`。那是密文，不是内容密钥明文；用对应私钥按 `key_version` 的方案解开后，才能解视频。

### 3.3 码流（换算 PTS 需要）

HEVC Main `hvc1`，1920×1080，`yuvj420p`（full range），`time_base=1/90000`，`start_pts=0`。标称 `r_frame_rate=30/1`，实际 `avg_frame_rate` 约 30.05。本样本约 18.97 s、约 570 帧（`left_front` 为 569）。

PTS **从 0 开始**。第二包约为 `pts=2988`（`0.033200` s = `2988/90000`）。

### 3.4 相对 PTS → 绝对 monotonic

```text
t_mono_ns = int(comment) * 1000 + pts * 1_000_000_000 // 90000
```

也可用 `pts_time`（秒）：`int(comment)*1000 + pts_time*1e9`。对齐传感器时优先整数 `pts` 整除，避免浮点误差。

```bash
ffprobe -v quiet -select_streams v:0 \
  -show_entries packet=pts,pts_time,duration,duration_time,flags \
  -of csv=p=0 \
  robocap_segment1_video_left.mp4
```

`csv=p=0` **没有表头**。列顺序即 `-show_entries` 的顺序。前几包：

```text
0,0.000000,2988,0.033200,K__
2988,0.033200,3013,0.033478,___
6001,0.066678,2991,0.033233,___
```

抽相对时刻 `0.033200` s 的画面（绝对时间仍用公式，不用文件修改时间）：

```bash
ffmpeg -ss 0.033200 -i robocap_segment1_video_left.mp4 -frames:v 1 frame.png
```

列出每一帧：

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
    raise SystemExit("缺少 comment：固件过旧或文件不完整，无法还原绝对 monotonic 时间")
if int(tags.get("key_version", "0")) > 0:
    raise SystemExit("视频已加密，先处理 encryption_key")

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

每个 `.db` **都有** `metadata` 表，再加一张或多张帧表。`timestamp` 单位是 **ns**。

没有 `sqlite3` CLI 时用第 5 节的 Python。

```bash
sqlite3 robocap_segment1_imu_left.db ".schema"
sqlite3 robocap_segment1_imu_left.db "SELECT key, value FROM metadata ORDER BY key;"
```

### 4.1 表 `metadata`

每份 IMU / 磁力计数据都带，不是可选项。旧版本行数可能少于 14。

```sql
CREATE TABLE metadata (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
);
```

键的含义与 [3.1](#31-format-tags) 相同（`deviceid`、`subdevices`、`key_version`、`version` 等）。三个库在本样本中内容相同。

MP4 才有：`comment`、`encryption_key`、以及 `major_brand` / `encoder` 等容器字段。DB 的 `key_version` 只表示会话是否走加密方案，解视频仍看该路 MP4 的 `encryption_key`。

读取时用 `dict(...).get("subdevices", "")`，兼容旧固件缺键、以及未绑定手腕的空字符串。

### 4.2 IMU：`acc_data` / `gyro_data`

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

| 列 | 含义 |
|----|------|
| `id` | 自增行号 |
| `imuid_` | 实例 ID。本样本：右 IMU = `1`，左 IMU = `2`。每个库只有一个 ID，对齐时文件名 + `imuid_` 一起看 |
| `x,y,z` | 原始计数，接近有符号 16-bit。**没有满量程字段，不要擅自换成 g / dps**。acc 可见接近 ±32767，可能饱和 |
| `timestamp` | monotonic **纳秒** |

### 4.3 磁力计：`mag_data`

```sql
CREATE TABLE mag_data (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  imuid_ INTEGER, mag_x INTEGER, mag_y INTEGER, mag_z INTEGER, timestamp INTEGER
);
```

`imuid_` 本样本中置 = `3`。`mag_*` 同样是原始计数，**不换算成 µT**。

---

## 5. 把视频和传感器对齐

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

给定某帧 `t_mono_ns`（第 3.4 节），200 Hz 下最近邻误差通常小于 2.5 ms：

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

t_mono_ns = 23923520134666  # 示例：left 视频第二帧

con = sqlite3.connect("robocap_segment1_imu_left.db")
print("acc", nearest(con, "acc_data", t_mono_ns))
print("gyro", nearest(con, "gyro_data", t_mono_ns))
con.close()

con = sqlite3.connect("robocap_segment1_mag_middle.db")
print("mag", nearest(con, "mag_data", t_mono_ns, "mag_x, mag_y, mag_z, timestamp"))
con.close()
```

短 segment 全表 `ORDER BY ABS(...)` 即可。按时间窗：

```sql
-- t0 = comment_us * 1000
-- t1 = t0 + duration_s * 1e9
SELECT timestamp, x, y, z FROM acc_data
WHERE timestamp BETWEEN 23923486948000 AND 23942453492000
ORDER BY timestamp;
```

需要更平滑时，对相邻两笔 IMU 做线性插值；200 Hz 下最近邻通常够用。

---

## 6. 常见问题

| 情况 | 怎么处理 |
|------|----------|
| metadata 比本文少 | 旧固件。缺键用 `.get()`，有 `comment` 才能做时间对齐 |
| `key_version > 0` | 已加密。先解 `encryption_key`，不要当明文密钥，也不要直接 ffmpeg 解码 |
| `subdevices` 为空 | 未绑定 RoboWrist，正常 |
| 用文件夹时间当帧时间 | 错。那是 UTC 归档；帧时间是 monotonic |
| 六路视频共用一个 `comment` | 错。每路差几十 µs，必须用该文件自己的 |
| `comment` 忘了 ×1000 | 错。comment 是 **µs**，DB 是 **ns** |
| `x,y,z` 当 g / dps / µT | 错。文件里没有灵敏度 |
| gyro 平均间隔看起来不是 5 ms | 看中位数；启动段可能偏到 ~5.4 ms |
| 跨两次开机比 timestamp | 不行。monotonic 会重计 |
| Windows 上 `sqlite3` 不是命令 | 用 Python `sqlite3`；ffprobe 命令不要用 `\` 续行 |

---

## 附录：本样本数字

会话 `20260818_090641_session103`（UTC `2026-08-18 09:06:41`），`deviceid=467dd6105f2642fd`。

| 视频 | `comment` (µs) | basetime (ns) |
|------|----------------|---------------|
| `video_left` | `23923486948` | `23923486948000` |
| `video_left_eye` | `23923486905` | `23923486905000` |
| `video_left_front` | `23923486929` | `23923486929000` |
| `video_right` | `23923486887` | `23923486887000` |
| `video_right_eye` | `23923486857` | `23923486857000` |
| `video_right_front` | `23923486966` | `23923486966000` |

| 库 | `imuid_` | 行数 | timestamp 范围 (ns) |
|----|----------|------|---------------------|
| `imu_left` acc / gyro | 2 | 4176 / 4169 | acc `[23922380318021, 23943292294513]` |
| `imu_right` acc / gyro | 1 | 4203 / 4195 | 同量级，略早约 1–2 ms |
| `mag_middle` | 3 | 2101 | `[23922461263823, 23943461264458]` |

这些视频 basetime 都落在 left IMU 范围内，可以直接对齐。

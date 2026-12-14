# MiBeeCam — ESP32-S3-A10 Smart Camera

<p align="center">
  <img src="https://img.shields.io/github/actions/workflow/status/Mi-Bee-Studio/luatos-esp32s3-a10-camera/build.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white" alt="Build Status">
  <img src="https://img.shields.io/github/license/Mi-Bee-Studio/luatos-esp32s3-a10-camera?style=for-the-badge&color=blue" alt="License">
  <img src="https://img.shields.io/badge/ESP--IDF-v5.5.4-00A3E0?style=for-the-badge" alt="ESP-IDF">
  <img src="https://img.shields.io/badge/platform-ESP32--S3-EA6726?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="Language">
  <img src="https://img.shields.io/github/v/release/Mi-Bee-Studio/luatos-esp32s3-a10-camera?style=for-the-badge&color=brightgreen" alt="Release">
</p>

<p align="center">
  <em>Compact, WiFi-enabled smart camera with real-time MJPEG streaming, motion detection, and web-based configuration — all running on a single ESP32-S3 chip.</em>
</p>

<p align="center">
  <a href="README_CN.md">中文文档</a> · <a href="https://github.com/Mi-Bee-Studio/luatos-esp32s3-a10-camera/issues">Report Bug</a> · <a href="https://github.com/Mi-Bee-Studio/luatos-esp32s3-a10-camera/issues">Request Feature</a>
</p>

---

## 📋 Overview

<p align="center">
  <img src="docs/images/luatos-esp32s3-a10.png" alt="MiBeeCam ESP32-S3-A10" width="480">
</p>

MiBeeCam is an open-source smart camera firmware for the **LuatOS ESP32-S3-A10** development board with an **OV2640 (8225N)** image sensor. Built entirely on **ESP-IDF v5.5.4**, it packs a complete surveillance system into a single firmware image:

- 🖥️ **Built-in web UI** for live viewing and configuration
- 📡 **MJPEG video streaming** at up to 15 FPS
- 🚨 **Motion detection** with automatic image upload
- ⚙️ **NVS-persisted settings** managed via browser or REST API
- 📊 **Prometheus-compatible metrics** for health monitoring
- 📶 **WiFi scan** for network discovery
- 🔄 **WebSocket event push** for real-time UI updates
- 🔗 **Webhook client** for external event forwarding
- 🌐 **mDNS** access via `http://mibee.local`
- 📡 **ONVIF Profile S** discovery + SOAP service
- 🔀 **Backup SSID** auto-fallback
- 💻 **AT command interface** for headless WiFi configuration

No cloud dependencies. No subscription. Just a WiFi camera that works on your LAN.

---

## ✨ Features

| Icon | Feature | Description |
|------|---------|-------------|
| 📷 | **Camera Capture** | OV2640 sensor (8225N), VGA (640×480) only — larger sizes exhaust the PSRAM-less DRAM frame budget (PIT-012/021), firmware rejects them |
| 🌐 | **WiFi Management** | STA mode with auto-reconnect, AP hotspot fallback for first-time setup |
| 🎨 | **Web Interface** | Dashboard, live MJPEG preview, and configuration pages served from SPIFFS |
| 📺 | **MJPEG Streaming** | Real-time video at up to 15 FPS via independent TCP server (port 81), up to 2 concurrent clients |
| 🌐 | **mDNS Discovery** | Access device via `http://mibee.local`, configurable hostname, _http._tcp service advertisement |
| 📶 | **WiFi Scan** | Scan nearby networks via REST API and setup wizard |
| 🔄 | **WebSocket Push** | Real-time event push to web UI, 9 event types, max 5 clients |
| 🔗 | **Webhook Client** | Forward events to external HTTP endpoint, JSON payload, queue-based async send |
| 🔀 | **Backup SSID** | Auto-fallback to secondary WiFi on primary failure (3 retries) |

<p align="center">
  <img src="docs/images/index-dashboard.png" alt="MiBeeCam Dashboard" width="640">
</p>

| Icon | Feature | Description |
|------|---------|-------------|
| 🚨 | **Motion Detection** | Frame-difference algorithm with configurable threshold and cooldown |
| ☁️ | **Remote Upload** | Automatic JPEG upload on motion trigger, 3 retries with 2 s interval |
| ⚙️ | **Configuration** | NVS-persisted settings managed through web UI or REST API |
| ❤️ | **Health Monitoring** | Prometheus-compatible `/metrics` endpoint, 60 s collection interval |
| 💡 | **Status LED** | GPIO 10 LED indicates startup / WiFi connecting / running / error / AP mode |
| 🕐 | **Time Sync** | NTP via `pool.ntp.org`, configurable timezone with POSIX format |
| 📡 | **ONVIF Profile S** | WS-Discovery + SOAP device/media service (default disabled) |
| 🔄 | **Event Bus** | In-memory pub/sub for inter-module communication, 9 event types |
| 🖼️ | **Frame Broadcaster** | DRAM frame cache with reference counting (motion + stream) |
| 💻 | **AT Commands** | UART0 serial AT command interface, 20 commands for WiFi config, system info, camera control |

---

## 🚀 Quick Start

### Prerequisites

- **ESP-IDF v5.5.4** (do not use v6.0 — known PSRAM issues with this board)
- **Python 3.8+**
- **esptool.py**
- Dependency: `espressif/esp32-camera ^2.0.0` (resolved via `idf_component.yml`)

### 1. Build

```bash
idf.py set-target esp32s3
idf.py build
```

### 2. Flash Firmware

```bash
idf.py -p COMx flash monitor
```

Replace `COMx` with your serial port (e.g. `COM3` on Windows, `/dev/ttyUSB0` on Linux).

### 3. Flash SPIFFS (Web UI)

The web UI files must be flashed separately on first setup:

```bash
# Generate SPIFFS image
python $IDF_PATH/components/spiffs/spiffsgen.py 0x3CE000 main/web_ui build/spiffs.bin

# Flash to SPIFFS partition
python -m esptool --chip esp32s3 -p COMx write_flash 0x392000 build/spiffs.bin
```

### 4. First-Time Setup (AP Mode)

On first boot the device enters AP mode because no WiFi credentials are stored:

1. Connect to WiFi network **MiBeeCam** (password: `mibeecam2026`) — change this default before deploying beyond a trusted LAN
2. Open **http://192.168.4.1** in a browser
3. Go to the configuration page and enter your WiFi SSID and password
4. Save — the device reboots and connects in STA mode

### 5. Factory Reset

Hold the **BOOT** button (GPIO 0) for **5 seconds**. This clears NVS config and reboots into AP mode.

---

## 🏗️ Project Structure

```
luatos-esp32s3-a10-camera/
├── main/
│   ├── main.c              # System entry, 15-step startup sequence
│   ├── at_command.c/h      # UART0 AT command interface (20 commands)
│   ├── camera_driver.c/h   # OV2640 init, frame capture, resolution control
│   ├── config_manager.c/h  # NVS config storage, v1→v2 auto-migration
│   ├── event_bus.c/h       # In-memory pub/sub for inter-module communication
│   ├── frame_broadcaster.c/h # DRAM frame cache with reference counting
│   ├── health_monitor.c/h  # Heap/task monitoring, Prometheus metrics
│   ├── mjpeg_streamer.c/h  # MJPEG multipart/x-mixed-replace stream
│   ├── motion_detect.c/h   # Frame-difference detection + upload
│   ├── onvif_discovery.c/h # WS-Discovery (conditional compile)
│   ├── onvif_service.c/h   # SOAP device/media service
│   ├── status_led.c/h      # GPIO 10 LED status indicator
│   ├── time_sync.c/h       # NTP time synchronization
│   ├── web_server.c/h      # HTTP server (port 80), REST API, SPIFFS
│   ├── webhook.c/h         # HTTP event forwarding (conditional compile)
│   ├── wifi_manager.c/h    # WiFi STA/AP management
│   ├── cJSON.c/h           # JSON parser
│   └── web_ui/             # SPIFFS static files
│       ├── index.html      # Dashboard
│       ├── preview.html    # Live preview
│       └── config.html     # Configuration
├── .github/workflows/
│   └── build.yml           # CI/CD — build + auto-release on tag push
├── CMakeLists.txt
├── sdkconfig.defaults
├── partitions.csv
└── docs/
    ├── en/                 # English documentation
    └── zh-CN/              # Chinese documentation

---

## 🔌 Hardware Specifications

### Board Overview

| Item | Specification |
|------|---------------|
| **Board** | LuatOS ESP32-S3-A10 |
| **Camera** | OV2640 (8225N module) |
| **Flash** | 16 MB |
| **PSRAM** | 8 MB Octal (physically present, **disabled** in firmware — timing tuning failed) |
| **CPU** | ESP32-S3 dual-core 240 MHz |
| **Connectivity** | WiFi 2.4 GHz (802.11 b/g/n) |
| **USB** | USB Type-C (USB-Serial-JTAG; power + console + flashing) |
| **Power** | 5 V / 2 A via USB-C |
| **Frame buffers** | DRAM only, `fb_count=1` (PSRAM disabled — see AGENTS.md) |

### GPIO Pin Mapping

| Pin | GPIO | Function |
|-----|------|----------|
| XCLK | 39 | Master clock |
| SIOD | 21 | I2C data |
| SIOC | 46 | I2C clock |
| D0–D7 | 34, 47, 48, 33, 35, 37, 38, 40 | Parallel data |
| VSYNC | 42 | Vertical sync |
| HREF | 41 | Horizontal reference |
| PCLK | 36 | Pixel clock |
| PWDN | −1 | Disabled |
| RESET | −1 | Disabled |

> **Note** — These pins use the `CAMERA_MODEL_Air_ESP32S3` definition from the `esp32-camera` component, **not** the LuatOS documentation pinout.

### Pinout Diagram (USB-C pointing up, front/component-side view; functional pin map)

```
                 ┌─ USB-C ─┐
                 │  OV2640  │
                 │ ESP32-S3 │   16 MB flash · PSRAM off (DRAM fb_count=1)
                 │   A10    │
                 └──────────┘
  Camera (SCCB) → SIOD=IO21 · SIOC=IO46        XCLK=IO39
  Camera bus    → D0=IO34 · D1=IO47 · D2=IO48 · D3=IO33
                  D4=IO35 · D5=IO37 · D6=IO38 · D7=IO40
  Camera timing → VSYNC=IO42 · HREF=IO41 · PCLK=IO36
  PWDN/RESET    → disabled (-1)
```

### Firmware Baseline Norms

Two baselines are mandatory fleet-wide for every MiBee firmware repo:

1. **Watchdog: mandatory.** ✅ This firmware: ESP-IDF task watchdog
   (`CONFIG_ESP_TASK_WDT_INIT=y`, TWDT 30 s, panic on timeout).
2. **Web/API firmware upgrade (OTA): mandatory where the hardware allows.**
   ⚠️ **GAP — not yet compliant.** The hardware clearly allows it (WiFi onboard +
   16 MB flash with only a single 3.5 MB factory slot used today), but this
   firmware ships **no OTA data path**: upgrades are wired-only (esptool via
   serialtap/USB). Roadmap: re-plan the partition table into dual OTA slots and
   port the family `/api/ota` endpoints (see the sister repos). Until then,
   treat every field upgrade as a bench operation.

### Memory Partition

| Partition | Type | Offset | Size | Content |
|-----------|------|--------|------|---------|
| nvs | data/nvs | 0x9000 | 24 KB | Device config (`device_cfg/config`) |
| phy_init | data/phy | 0xf000 | 4 KB | WiFi PHY calibration |
| factory | app/factory | 0x10000 | 3.5 MB | Application firmware |
| otadata | data/ota | 0x390000 | 8 KB | OTA metadata |
| spiffs | data/spiffs | 0x392000 | ~3.94 MB | Web UI files |

---

## 📡 REST API Reference

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Dashboard (SPIFFS index.html) |
| GET | `/preview.html` | Live MJPEG preview |
| GET | `/config.html` | Configuration page |
| GET | `:81/stream` | MJPEG video stream (independent TCP server, multipart/x-mixed-replace) |
| GET | `/capture` | Single JPEG capture + upload |
| GET | `/api/status` | JSON system status (WiFi, camera, uptime, chip temp) |
| GET | `/api/config` | JSON current configuration (password masked) |
| POST | `/api/config` | Partial JSON update |
| POST | `/api/reboot` | Reboot device |
| GET | `/api/wifi/scan` | WiFi network scan results (JSON) |
| WS | `/ws` | WebSocket endpoint for real-time event push |
| POST | `/onvif/device_service` | ONVIF device SOAP service |
| POST | `/onvif/media_service` | ONVIF media SOAP service |

### Examples

```bash
# Get system status
curl http://192.168.1.100/api/status

# Update WiFi configuration
curl -X POST http://192.168.1.100/api/config \
  -H "Content-Type: application/json" \
  -d '{"wifi_ssid":"MyNetwork","wifi_pass":"MyPassword"}'

# Reboot the device
curl -X POST http://192.168.1.100/api/reboot
```

### WebSocket Example
```javascript
const ws = new WebSocket('ws://192.168.1.100/ws');
ws.onmessage = (e) => {
    const evt = JSON.parse(e.data);
    console.log('Event:', evt.type, 'at', evt.timestamp);
};
```


---

## ⚙️ Configuration Parameters

All settings are stored in NVS and managed via the web UI or REST API:

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| Resolution | VGA (0) | 0=VGA (this board is locked to VGA; larger sizes return 400) | Camera output resolution |
| FPS | 15 | 1–30 | Target frames per second |
| JPEG Quality | 12 | 1–63 (lower = better) | JPEG compression quality |
| Motion Threshold | 5 | 1–255 | Sensitivity of motion detection |
| Motion Cooldown | 10 s | 1–255 | Min seconds between triggers |
| Device Name | MiBeeCam | string (32 chars) | Device display name |
| Timezone | CST-8 | POSIX timezone string | Timezone for NTP sync |

---

## 🔄 Boot Sequence

The firmware follows a carefully ordered 15-step initialization:

```
 NVS Init  →  Config Load  →  LED Init  →  SPIFFS Mount  →  Camera Init
     ↓
 WiFi Init  →  Health Monitor  →  Mode Selection
     ↓
 [STA Mode] WiFi Connect → Streamer → Web Server → NTP → Motion → Button → AT Command
 [AP Mode]  Web Server Only
```

> **Camera must initialize before WiFi** — the I2C bus conflicts if WiFi subsystem grabs it first.

## 🔍 Reviewing the code? Start here

- [docs/en/architecture.md](docs/en/architecture.md) — module map, dependencies, boot sequence, data flow, board constraints
- `main/web_server.c` — the complete HTTP surface in one `s_uris[]` route table near the top of the file (reading map in the file header)
- `docs/api-contract.md` · `docs/config-contract.md` · `docs/at-command.md` — versioned behavior contracts shared across the MiBee Cam family
- `docs/PITFALLS.md` — the family incident library behind every defensive workaround in this codebase (sanitized public edition)

Detailed steps:

| # | Step | Description |
|---|------|-------------|
| 1 | NVS flash init | Initialize Non-Volatile Storage |
| 2 | Config load | Load with v1→v2 auto-migration |
| 3 | LED init | GPIO 10 status LED |
| 4 | SPIFFS mount | Mount web UI filesystem |
| 5 | Camera init | **Before WiFi** (I2C conflict avoidance) |
| 6 | WiFi subsystem init | Initialize WiFi driver |
| 7 | Health monitor init | Start health monitoring |
| 8 | Mode selection | STA if WiFi configured, AP otherwise |
| 9 | WiFi connect / AP start | Connect to router or start hotspot |
| 10 | MJPEG streamer init | Start streaming (STA only) |
| 11 | Web server start | HTTP server on port 80 |
| 12 | NTP time sync | Time synchronization (STA only) |
| 13 | Motion detection start | Frame-difference monitoring (STA only) |
| 14 | BOOT button monitor | 5 s hold = factory reset |
| 15 | AT command interface | UART0 AT command interface (20 commands) |

---

## 🐛 Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Camera init fails | Wrong pin mapping | Verify 8225N module pins match `camera_driver.c` |
| Boot loop | PSRAM timing failure | PSRAM must stay disabled in `sdkconfig` |
| WiFi won't connect | 5 GHz network | ESP32-S3 only supports 2.4 GHz |
| Preview shows no video | Stream moved to port 81 | Ensure preview.html uses `http://host:81/stream` |
| SPIFFS mount fails | Partition mismatch | Ensure SPIFFS offset (0x392000) matches `partitions.csv` |
| Web UI shows garbled text | Unicode escapes in HTML | Replace `\uXXXX` with actual UTF-8 characters |
| False motion triggers | Threshold too low | Increase motion threshold in web UI config |
| Preview freezes <1 s | Frame buffer contention (`fb_count=1`) | Use sample-and-release pattern; pause motion detection during streaming |

See [docs/en/troubleshooting.md](docs/en/troubleshooting.md) for detailed solutions.

---

## 📄 License

Distributed under **GPL-3.0-or-later**. See [LICENSE](LICENSE) for more information.

Copyright © 2026 [Mi&Bee Studio](https://github.com/Mi-Bee-Studio)

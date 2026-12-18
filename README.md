# XIAO ESP32-S3 Sense Camera

**Status:** In progress · **Category:** Cameras

Seeed XIAO ESP32-S3 Sense set up as a Wi-Fi streaming camera with optional SD-card recording.

## Hardware
- Seeed Studio XIAO ESP32-S3 Sense (OV2640/OV3660)
- microSD card

## Software
- Arduino IDE / ESP32 core
- Based on ESP32-CAM_MJPEG2SD (forked in this account)

## Features
- Wi-Fi MJPEG stream
- SD-card recording

## Next steps
- [ ] Add stream to MediaMTX and the camera page

## Code
Source runs on: **Arduino sketchbook on the PC**. Push updates from that machine with [`sync-to-github.sh`](https://github.com/sagescolorado/sagescolorado.github.io/blob/main/tools/sync-to-github.sh):

```bash
./sync-to-github.sh esp32s3-camera /path/to/project
```

## Secrets
Wi-Fi, MQTT, API keys and tokens live in a git-ignored `.env` (see `.env.example`) — never in committed code.

---
Part of the [Sages Colorado project portfolio](https://sagescolorado.github.io/).

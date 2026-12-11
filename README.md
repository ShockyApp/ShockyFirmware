# Shocky firmware

Generic ESP32 firmware for [ShockyHub](https://github.com/ShockyApp/ShockyHub). It connects out to the server over a WebSocket and sends CaiXianlin 433 MHz frames to the shockers. It runs on the ESP32, ESP32-S2, ESP32-S3 and ESP32-C3, with one build per chip in `platformio.ini`.

Setup guides are in the [Shocky wiki](https://wiki.shocky.app/). You normally don't build this yourself. ShockyHub's web UI flashes the right build over USB, from any released version, straight from https://firmware.shocky.app/.

The ESP32 checks the server's certificate against the roots in `src/roots.h`. Those are the roots Cloudflare's certificates chain to. The WebSocket, serial and local-control (UDP) protocols are described at the top of `src/main.cpp`.

## Flash without the browser

```sh
uvx platformio run -e esp32 -t upload -t monitor   # or -e esp32s2 / esp32s3 / esp32c3
```

Then type these JSON lines into the serial monitor:
- `{"cmd":"info"}`
- `{"cmd":"scan"}`
- `{"cmd":"set","ssid":"..","pass":"..","host":"..","port":443,"tls":true,"token":"..","pin":4,"ap_pass":".."}`

Get a token and the hotspot password (`ap_pass`) from the server with `POST /api/devices/{id}/token`.

## Releasing

1. Bump `FW_VERSION` in `src/main.cpp` (for example `0.1.11`).
2. Commit, then push a matching tag: `git tag v0.1.11 && git push origin v0.1.11`.

The **Release** workflow builds every chip, publishes `firmware.zip` (`manifest.json`, `boot_app0.bin` and a folder per chip) as a GitHub release, and adds the same files to the `gh-pages` branch as `<version>/`, listed in `versions.json`. It fails if the tag and `FW_VERSION` don't match. Every ShockyHub offers the new version in its flasher within about 10 minutes (GitHub Pages' cache); nothing needs rebuilding.

GitHub Pages serves the `gh-pages` branch (Settings → Pages → Deploy from a branch → `gh-pages`, `/`). The site is https://firmware.shocky.app/. Pages is needed because release downloads don't allow cross-origin requests, so a browser can't flash from them.

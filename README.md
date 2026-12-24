# HotWire SDR — 1.84–2.79 GHz RF Spectrum Analyzer

[![Deploy to GitHub Pages](https://github.com/hotwire-lab/sdr/actions/workflows/deploy.yml/badge.svg)](https://github.com/hotwire-lab/sdr/actions/workflows/deploy.yml)
[![Live Web App](https://img.shields.io/badge/Live_Web_App-GitHub_Pages-0ea5e9?logo=googlechrome&logoColor=white)](https://hotwire-lab.github.io/sdr/)
[![Hardware](https://img.shields.io/badge/Hardware-XIAO_ESP32--S3_%2F_C6-10b981)](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html)
[![Web Serial & WebUSB](https://img.shields.io/badge/USB-Web_Serial_%2F_WebUSB-8b5cf6)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API)
[![Rust + WASM](https://img.shields.io/badge/Stack-Rust_%2B_Leptos_WASM-f97316?logo=rust&logoColor=white)](https://leptos.dev/)

Turn a **Seeed Studio XIAO ESP32-S3** or **XIAO ESP32-C6** into a real-time **1.84–2.79 GHz RF Spectrum Analyzer**, **Wideband Scanner**, **scrolling Waterfall**, and **Raw Baseband I/Q Receiver** directly in your browser — **zero drivers, zero desktop install**.

> **Try it in 1 click (no hardware required):** Open **[https://hotwire-lab.github.io/sdr/](https://hotwire-lab.github.io/sdr/)** and click **Demo** → **Start RF** (or **Scanner**) to explore the live RF simulator.

![HotWire SDR live spectrum and waterfall at 1884 MHz (DECT EU, 40 MHz span, 5/6 LO divider)](docs/sdr-dect-example.jpg)

## Quick Start (XIAO ESP32-S3 / XIAO ESP32-C6)

1. Plug your **Seeed Studio XIAO ESP32-S3** or **XIAO ESP32-C6** (with external U.FL antenna connected) into USB.
2. Open **[https://hotwire-lab.github.io/sdr/](https://hotwire-lab.github.io/sdr/)** in **Chrome**, **Edge**, or **Opera** (Desktop or Android).
3. Click **⚡ Flasher** (top right), choose your board (`XIAO ESP32-S3 (8MB)` or `XIAO ESP32-C6 (4MB)`), and click **Flash Firmware** to program the bundled SDR firmware (`v2.1.1+`) directly from your browser via **`esptool-js`**.
   * If a board running another HotWire firmware (e.g., Oscilloscope or Logic Analyzer) or an outdated version is connected, the app automatically disconnects and shows a one-click **Flash Firmware** prompt.
4. Click **Start RF** — or open **Scanner** to sweep the entire **1.84–2.79 GHz** band at once.

## Supported Boards

| Board | Tuning Range | Antenna | RF Dump SRAM | Span Presets |
| :--- | :--- | :--- | :--- | :--- |
| **Seeed Studio XIAO ESP32-S3** | `1842–2790 MHz` (`5/6` LO `< 2210 MHz`) | External U.FL | `0x3FCD0000` (Dual-Core + PSRAM) | `80`, `40`, `20`, `16 MHz` |
| **Seeed Studio XIAO ESP32-C6** | `1842–2790 MHz` (`5/6` LO `< 2210 MHz`) | External U.FL default (`GPIO3=LOW`, `GPIO14=HIGH`; console `ant ext`/`ant int`) | `0x40840000` (SRAM Bank 2 pinned) | `80`, `40`, `26.7 (20)`, `16 MHz` |

## Features

- **Unified HotWire Shell (`hotwire-core`):**
  - Top toolbar with instant **Logic / Scope / Bench / SDR / Serial / Gen** tool switcher, automatic `0x83` target software & version verification (`v2.1.1+`), swipeable mobile **BottomSheet** Web Flasher, and Web Serial (Desktop) / WebUSB (Android) auto-reconnect.
- **1.84–2.79 GHz Wideband RF Receiver (`RF Dump Engine`):**
  - Direct baseband I/Q capture via internal SRAM (`0x3FCD0000` on ESP32-S3, `0x40840000` on ESP32-C6).
  - Continuous RFPLL tuning (`2210–2790 MHz` direct VCO, plus `1842–2209 MHz` via `5/6` LO divider in I2C block `0x63` on S3 / `0x62` on C6).
  - Selectable span (`40 MHz` default matching the hardware analog baseband LPF, plus `80`, `20`, and `16 MHz`) and manual RX gain with real-time `ADC CLIP` alerting.
- **1.84–2.79 GHz Wideband Scanner (`Scanner` Modal):**
  - Sweeps across the full `948 MHz` range in `40 MHz` steps with a live scanning cursor, stitched **Live** + **Peak-Hold** traces, and **click-to-tune** directly into any active signal.
- **Full-Width Tuner & Dual-Canvas High-DPI RF Plotter:**
  - Full-width frequency slider with `−`/`+` step buttons (`±1 MHz`, `Shift` for `±10 MHz`) and one-tap band pills (`DECT`, `13cm`, `Wi-Fi`, `LTE B7`).
  - Live / Average / Peak-Hold spectrum traces (in-place zero-alloc DSP pipeline + `O(n)` noise-floor estimation) with DECT EU, 13cm Ham, Wi-Fi, BLE, and LTE B7 band overlays, crosshair readout, and draggable `M1`/`M2` delta markers.
  - `requestAnimationFrame`-coalesced scrolling heatmap waterfall with `Turbo`, `Viridis`, and `Inferno` colormaps and interactive `Min / Max dBFS` range sliders.
  - Host & hardware DSP options (`DSP` drawer): `FFT` (`256–2048`), `Rate` (`10–60 FPS`), `Mean` vs `Peak` detector, `DC Notch`, `Spur Blanker`, and `0x32` Sweep.
- **Raw Baseband I/Q Inspector (`0x85`):**
  - Captures single-shot or continuous signed 8-bit I/Q streams for time-domain envelope analysis and 2D constellation visualization.
  - Snapshot depth is selectable up to `8,192` samples on XIAO ESP32-S3 and `4,096` samples on XIAO ESP32-C6 (firmware limit).

## HotWire Ecosystem

- **[`hotwire-core`](https://github.com/hotwire-lab/hotwire-core)** — Shared Rust/WASM hardware transport, framing, firmware verification, Web Flasher & UI shell
- **[HotWire SDR](https://github.com/hotwire-lab/sdr)** ([Live App](https://hotwire-lab.github.io/sdr/)) — 1.84–2.79 GHz RF Spectrum Analyzer, Wideband Scanner & Waterfall for XIAO ESP32-S3 & XIAO ESP32-C6
- **[HotWire Oscilloscope](https://github.com/hotwire-lab/scope)** ([Live App](https://hotwire-lab.github.io/scope/)) — 4-Channel 12-bit GDMA ADC Oscilloscope & FFT Spectrum Analyzer
- **[HotWire Logic Analyzer](https://github.com/hotwire-lab/logic)** ([Live App](https://hotwire-lab.github.io/logic/)) — 8-Channel Logic Analyzer & Tri-State Force I/O with UART/SPI/I²C decoders
- **[HotWire Serial Terminal](https://github.com/hotwire-lab/serial)** ([Live App](https://hotwire-lab.github.io/serial/)) — Cross-platform Web Serial & WebUSB terminal for desktop and Android

## Development & Firmware

Built with **Rust + WebAssembly** ([Leptos](https://leptos.dev/) CSR + [Trunk](https://trunkrs.dev/) + `hotwire-core v0.7.1`).

```bash
rustup target add wasm32-unknown-unknown
cargo clippy --all-targets -- -D warnings
cargo test
trunk serve          # local dev server (http://127.0.0.1:8080)
trunk build --release
```

- **XIAO ESP32-S3 Sketch:** [`firmware/HotWire_SDR_XIAO_ESP32S3/HotWire_SDR_XIAO_ESP32S3.ino`](firmware/HotWire_SDR_XIAO_ESP32S3/HotWire_SDR_XIAO_ESP32S3.ino)
  - FQBN: `esp32:esp32:XIAO_ESP32S3:USBMode=hwcdc,CDCOnBoot=default,PSRAM=opi`
- **XIAO ESP32-C6 Sketch:** [`firmware/HotWire_SDR_XIAO_ESP32C6/HotWire_SDR_XIAO_ESP32C6.ino`](firmware/HotWire_SDR_XIAO_ESP32C6/HotWire_SDR_XIAO_ESP32C6.ino)
  - FQBN: `esp32:esp32:XIAO_ESP32C6`
- Compiled binaries for both boards are bundled in [`public/firmware/`](public/firmware/) for zero-install Web Flasher deployment.

## Credits

- [esp-sdr](https://github.com/ESPARGOS/esp-sdr) (ESPARGOS / Florian Euchner) — foundational ESP32-S3 / ESP32-C6 raw RF dump & LO divider research
- [esptool-js](https://github.com/espressif/esptool-js) (Espressif) — browser-based Web Serial flashing
- [arduino-esp32](https://github.com/espressif/arduino-esp32) / [ESP-IDF](https://github.com/espressif/esp-idf) (Espressif) — ESP32 firmware foundation
- [Leptos](https://leptos.dev/) & [Trunk](https://trunkrs.dev/) — Rust/WebAssembly web application UI and build tooling

## License

Copyright © 2026 Kari Vierimaa, Kempele

- **Web Application** (`src/`, `index.html`, and frontend assets): Licensed under the [Apache License 2.0](LICENSE).
- **ESP32-S3 / ESP32-C6 Firmware & Bundled Binaries** (`firmware/` and `public/firmware/`): Licensed under the [GNU General Public License v3.0 or later (`GPL-3.0-or-later`)](firmware/LICENSE), incorporating hardware RF dump and LO divider implementations derived from [ESPARGOS/esp-sdr](https://github.com/ESPARGOS/esp-sdr).

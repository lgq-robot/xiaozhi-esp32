# Waveshare ESP32-P4-WIFI6-DEV-KIT (Jarvis)

Minimal audio-only board adaptation for the first Jarvis firmware:

- ESP32-P4NRW32, revision v3.x, 32 MB PSRAM, 16 MB flash
- ESP32-C6 Wi-Fi 6 over SDIO (ESP-Hosted)
- ES8311 codec with onboard microphone and NS4150B speaker amplifier
- BOOT button on GPIO35; do not use Ethernet on this build
- No display, touch, camera, SD, or Ethernet initialization
- XiaozhiWake v1 `small` model with the two first-phase wake phrases:
  `Hello Jarvis` and `你好，贾维斯`

## Assets

- `assets/xzwk-v1-small.xzwk` comes from
  [`78/xiaozhi-wake`](https://github.com/78/xiaozhi-wake) (MIT), model
  `xzwk-v1-small.xzwk`, SHA-256
  `B0DFAA78AC1193D5DC64C0DB5FFFD8B0E2BEFC9D269057DB2739A2F5D0CCC7B2`.
- Build with `--wake-word disabled` for this board. That disables the
  ESP-SR WakeNet fallback; the real wake engine is selected from the
  BundleFS `wake` bundle built by `assets/xiaozhi_wake_defaults.json`.
- The matching ESP32-C6 ESP-Hosted slave firmware is `2.13.1`.

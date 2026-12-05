# awesome-espressif-devkit

EspHub projects and firmware examples for Espressif DevKit series.

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards.

- **Board pages:** [Espressif ESP32-DevKitC-32E 4MB](https://esphub.ai/boards/espressif/esp32-devkitc-32e-4mb) · [Espressif ESP32-DevKitC-32E 8MB](https://esphub.ai/boards/espressif/esp32-devkitc-32e-8mb) · [Espressif ESP32-S3-DevKitC-1 N4](https://esphub.ai/boards/espressif/esp32-s3-devkitc-1-n4) · [Espressif ESP32-S3-DevKitC-1 N8R8](https://esphub.ai/boards/espressif/esp32-s3-devkitc-1-n8r8) · [Espressif ESP32-S3-DevKitC-1 N16R8](https://esphub.ai/boards/espressif/esp32-s3-devkitc-1-n16r8) · [Espressif ESP32-C3-DevKitM-1](https://esphub.ai/boards/espressif/esp32-c3-devkitm-1) · [Espressif ESP32-C3-DevKitC-02](https://esphub.ai/boards/espressif/esp32-c3-devkitc-02) · [Espressif ESP32-C6-DevKitM-1](https://esphub.ai/boards/espressif/esp32-c6-devkitm-1) · [Espressif ESP32-C6-DevKitC-1](https://esphub.ai/boards/espressif/esp32-c6-devkitc-1)
- **Compare:** [Wi-Fi 6 / Thread / Zigbee boards](https://esphub.ai/boards/best/esp32-wifi6-thread)
- **Browse:** [All Espressif boards](https://esphub.ai/boards/espressif) · [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

## Supported Boards

- `espressif/esp32-devkitc-32e-4mb`
- `espressif/esp32-devkitc-32e-8mb`
- `espressif/esp32-s3-devkitc-1-n4`
- `espressif/esp32-s3-devkitc-1-n8r8`
- `espressif/esp32-s3-devkitc-1-n16r8`
- `espressif/esp32-c3-devkitm-1`
- `espressif/esp32-c3-devkitc-02`
- `espressif/esp32-c6-devkitm-1`
- `espressif/esp32-c6-devkitc-1`

## Projects

| Slug | Name | Boards |
| --- | --- | --- |

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.

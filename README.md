# awesome-espressif-devkit

EspHub projects and firmware examples for Espressif DevKit series.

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

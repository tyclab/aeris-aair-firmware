# Aeris AAIR Firmware v2 Architecture

## Module Map
- `src/app/main.cpp`: Particle firmware entrypoint and startup hooks.
- `src/app/app_controller.*`: scheduler, module orchestration, command queue.
- `src/app/command_router.*`: centralized state transitions from commands.
- `src/core/device_state.h`: runtime source of truth for all mutable state.
- `src/core/settings_store.*`: EEPROM SettingsV2, validation, defaults, CRC.
- `src/drivers/*`: fan, display, button, sensor hardware drivers.
- `src/net/*`: Wi-Fi lifecycle, MQTT v2 transport, Web API config endpoints.
- `src/util/*`: shared utilities (CRC32, moving average).

## Scheduler order

`AppController::tick()` in `src/app/app_controller.cpp` services these in order:

1. USB serial provisioning in setup mode, then the display.
2. Pending commands, button input and any command the button enqueues.
3. Sensor samples, then network services (web, OTA when ready, Wi-Fi and MQTT).
4. Report aggregation, health publication and filter lifetime.
5. A pending state publication when its minimum interval has elapsed, then hardware outputs.

## SettingsV2 Lifecycle
- Boot: `load -> validate crc/magic/version/length`.
- If invalid: apply defaults.
- On success: sanitize and use settings in-memory (no per-boot EEPROM write).

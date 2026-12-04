# Aeris AAIR firmware architecture

The Particle Photon runs one `AppController` (`src/app/app_controller.cpp`). Buttons, MQTT and the
local web API submit commands to its queue; `DeviceState` (`src/core/device_state.h`) holds the
operating state the drivers and the reports read.

| Path | Holds |
| --- | --- |
| `src/app/` | entry point `src/app/main.cpp`, `AppController`, `CommandRouter` |
| `src/core/` | `DeviceState`, `SettingsStore` (EEPROM settings), version |
| `src/drivers/` | fan, display, buttons, key lights, PM sensor |
| `src/net/` | Wi-Fi, MQTT, web API and UI, OTA listener |
| `src/util/` | CRC32, SHA-256, moving average, parsing and topic checks |

## From EEPROM to operating mode

```mermaid
flowchart TD
    Boot["Initialise runtime state"] --> Read["Read EEPROM settings"]
    Read --> Valid{"Settings record"}
    Valid -->|Current| Load["Sanitise in RAM"]
    Valid -->|Schema 4| Upgrade["Upgrade, sanitise and save"]
    Valid -->|Invalid| Defaults["Apply and save defaults"]
    Load --> SSID{"Wi-Fi SSID configured?"}
    Upgrade --> SSID
    Defaults --> SSID
    SSID -->|No| Setup["Setup mode: SoftAP and USB provisioning"]
    SSID -->|Yes| Run["Station mode: web API and MQTT"]
```

A current record needs no boot-time write. It is valid when magic, schema version, length, string
terminators, topic-safe `device_id` and `mqtt_topic_root`, `mqtt_enabled` and the CRC32 all check.
The filter lifetime and the OTA-denial count are separate EEPROM records.

## Commands and reports

```mermaid
flowchart TD
    Inputs["Button, web or MQTT command"] --> Queue{"Queue has room?"}
    Queue -->|Yes| Apply["Apply queued commands"]
    Queue -->|No| Drop["Count the drop by source"]
    Apply --> State["DeviceState"]
    Sensor["PM sensor samples"] --> State
    State --> Outputs["Fan, display and key lights"]
    State --> Publish["Queue state reports"]
    Drop --> Health["Health report every 30 s"]
    Publish --> Broker["MQTT broker"]
    Health --> Broker
```

- The command queue holds 15 commands. A web batch enters only if every command fits.
- The controller applies key-light, status LED, screen light, filter, OTA arming and Wi-Fi commands
  itself; `CommandRouter` applies fan, lights, power, reboot and DFU.
- A state report goes out when state changed and at least 400 ms passed since the last one; the
  PM averages refresh every 5 s. The MQTT publish queue holds 23 messages.

## One scheduler pass

```mermaid
flowchart TD
    Start["Setup mode: USB provisioning; then display"] --> Input["Drain commands and poll buttons"]
    Input --> Sensor["Read sensor"]
    Sensor --> Net["Web and OTA, Wi-Fi, then MQTT"]
    Net --> Report["Reports, health, filter timer"]
    Report --> Dirty{"State report due?"}
    Dirty -->|Yes| Enqueue["Queue state"]
    Dirty -->|No| Drive["Apply outputs"]
    Enqueue --> Drive
```

- The web service runs while Wi-Fi is enabled, OTA while Wi-Fi is ready, MQTT in station mode with
  Wi-Fi enabled.
- Network commands arrive after the input phase and are applied on the next pass. A button command
  is applied in the same pass.
- The key-light PWM runs on its own timer, independent of the loop.

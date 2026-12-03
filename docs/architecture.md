# Aeris AAIR firmware architecture

The Particle Photon runs one `AppController`. Buttons, MQTT and the local web API submit commands;
`DeviceState` holds the operating state used by the drivers and telemetry.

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
    SSID -->|No| Setup["Setup mode: SoftAP and USB"]
    SSID -->|Yes| Run["Station mode: web and MQTT"]
```

A valid current record needs no boot-time EEPROM write. Validation checks magic, version, length,
field bounds and CRC. Filter lifetime and OTA-denial counts use separate records.
[Settings store](../src/core/settings_store.cpp) · [Startup](../src/app/app_controller.cpp)

## Commands and feedback

```mermaid
flowchart TD
    Inputs["Button, web or MQTT command"] --> Queue{"Queue has room?"}
    Queue -->|Yes| Apply["Apply queued commands"]
    Queue -->|No| Drop["Count drops by source"]
    Apply --> State["DeviceState"]
    Sensor["Air sensor samples"] --> State
    State --> Outputs["Fan, display and indicators"]
    State --> Publish["Queue state reports"]
    Drop --> Health["Periodic health report"]
    Publish --> Broker["MQTT broker"]
    Health --> Broker
```

A web command batch enters the queue only if every command fits. The controller handles settings,
filter and Wi-Fi commands directly; the command router applies ordinary state changes.
[Command routing](../src/app/command_router.cpp) · [Runtime state](../src/core/device_state.h) · [MQTT transport](../src/net/mqtt_client.cpp)

## One scheduler pass

```mermaid
flowchart TD
    Start["Setup USB, then display"] --> Input["Drain commands and poll buttons"]
    Input --> Sensor["Read sensor"]
    Sensor --> Net["Web and OTA, Wi-Fi, then MQTT"]
    Net --> Report["Reports, health, filter timer"]
    Report --> Dirty{"State report due?"}
    Dirty -->|Yes| Enqueue["Queue state"]
    Dirty -->|No| Drive["Apply outputs"]
    Enqueue --> Drive
```

| Boundary | Behaviour |
| --- | --- |
| Network | The web service runs when Wi-Fi is enabled, OTA is serviced when Wi-Fi is ready, and MQTT runs in configured station mode with Wi-Fi enabled. |
| Timing | Each pass starts with USB provisioning only in setup mode, then handles the display. A state report is due when state is dirty and at least 400 ms have elapsed since the previous one. Network commands arrive after the input phase and are normally applied on the next pass. |
| Drivers | The controller updates outputs from state. The key-light PWM has its own timer, independent of the application loop. |

[Particle entry point](../src/app/main.cpp) · [Scheduler](../src/app/app_controller.cpp) · [Hardware drivers](../src/drivers)

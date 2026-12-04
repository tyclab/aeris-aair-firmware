# Aeris AAIR hardware and interfaces

The controller is a Particle Photon (build target `photon`) on the purifier's round UI board,
running Device OS 2.3.1 in `SEMI_AUTOMATIC` mode with the system thread enabled. Section 3 is a
first-party teardown of one unit; section 4 is an external teardown not checked on our hardware.

## 1. Pins

| Function | Pin | Interface | Driver |
| --- | --- | --- | --- |
| Fan PWM (`0..100 %` → `0..255`) | `D0` | PWM | `FanDriver` |
| Button up · down · AirQ · power | `D1` · `D2` · `D3` · `D4` | GPIO in, pull-down | `ButtonDriver` |
| Key-light register data · clock · latch | `D5` · `D6` · `D7` | GPIO out | `KeyLightDriver` |
| Key-light boot handshake (high-low-high, then released) | `A4` | GPIO out, then input | `KeyLightDriver` |
| TFT DC · backlight · CS | `A0` · `A1` · `A2` | SPI control, GPIO | `DisplayDriver` |
| TFT data · clock (8 MHz, no reset line) | `MOSI` · `SCK` | SPI | `DisplayDriver` |
| PM sensor transmit, bit-banged | `A6` (`DAC`) | GPIO out | `SensorDriver` |
| PM sensor receive, 9600 baud | `Serial1` RX | UART | `SensorDriver` |

## 2. Components

- **Display:** ST7789, 320 × 240, behind a portrait oval aperture that clips the corners. The panel
  is wired BGR; the driver sets MADCTL for it. Layout constants are at the top of
  `src/drivers/display_driver.cpp`; fan and PM positions are also runtime settings.
- **Buttons:** debounce 40 ms. Up and down step the fan 5 % on press and, while held, repeat after
  500 ms every 150 ms. AirQ and Power act on release before their long press: AirQ toggles the
  display, Power the purifier. Held 3 s, AirQ toggles Wi-Fi; held 8 s, Power erases Wi-Fi and
  reboots into setup mode. Both long presses act while held, and their release does nothing.
- **Key lights:** a shift register, LSB first; two LEDs per button: `0x03` power, `0x0C` AirQ,
  `0x30` down, `0xC0` up (verified on hardware). Software PWM on a 1 ms timer gives five duty
  levels at 250 Hz. Left unclocked, the register powers up with random contents.
- **PM sensor:** 32-byte frames starting `0x32 0x3D`; the checksum is the sum of the first 30
  bytes against the last two; PM2.5 is bytes 12–13, PM10 bytes 14–15. With no data for 10 s the
  driver sends three wake commands 60 ms apart (`CMD_HPMA_START`, `CMD_PMS_WAKE`, `CMD_PMS_ACTIVE`).
- **Perimeter LED ring:** separate emitters, not on the key-light register. It is lit under the
  stock firmware and stays dark under this one; which line drives it is not known (candidates:
  the `A4` handshake, the harness `EN` line). The glow around the keys is light from the four key
  LEDs through the light guide.

## 3. First-party teardown: EC_UI board

Photographed powered on 2026-09-04 and stripped on 2026-09-06.

![EC_UI board, front, powered](img/ui-board-front.jpg)
![EC_UI board, harness connector](img/ui-board-harness.jpg)
![EC_UI board, back, Particle section](img/ui-board-back.jpg)
![EC_UI board, front, display removed](img/ui-board-front-bare.jpg)

- **Board:** silkscreen `Aair EC UI MB 110-220V V6`, QC sticker `220V` `EU`. One board carries the
  user interface and the Particle section.
- **TFT:** marked `FLR-T156-V0` / `JS24013D-2` / `2022/05/03`, on a flex ribbon to a small
  secondary PCB. The stock firmware boots it with the `aair` wordmark and three dots: a sign the
  panel works before any reflash.
- **LEDs:** a perimeter ring of small white emitters (designators to at least `LED57`) and four
  large lens LEDs behind the keys.
- **Particle section (back):** micro-USB, USI module `U9` `BM-09` with u.FL antenna, tact switches
  `RESET` and `SETUP`, pads `3V3`, `RST`, `GND`, `D0`–`D7`, `DAC`, `RX`, `TX`, `+5V`, `EN`. The
  unit enumerates as a Photon: `2b04:c006` running, `2b04:d006` in DFU.

Harness header `P2` to the mainboard:

| Pin | Silkscreen | Firmware use |
| --- | --- | --- |
| 1 | `+5V` | supply |
| 2 | `GND` | supply |
| 3 | `EN` | none; its Photon pin is not traced (unused candidates: `A3`, `A5`, `WKP`, `TX`) |
| 4 | `DO` | `D0`, fan PWM |
| 5 | `RX` | `Serial1` receive, PM sensor |
| 6 | `DAC` | `A6`, bit-banged sensor transmit (the harness has no UART transmit line) |

Device OS handles the two buttons:

| Action | Result |
| --- | --- |
| Tap `RESET` | reboot |
| Hold `SETUP` about 3 s (LED blinks dark blue) | listening mode: serial console and provisioning |
| Hold `SETUP` about 10 s longer (fast blue) | erase stored Wi-Fi credentials |
| Hold `SETUP`, tap `RESET`, release at blinking magenta | safe mode, without this application |
| Hold `SETUP`, tap `RESET`, release at blinking yellow | DFU mode, works with a hung application |
| Hold `SETUP`, tap `RESET`, hold past yellow to white | factory reset: never; the factory image on an OEM unit is not ours |

## 4. External teardown (not checked)

From <https://gist.github.com/martinszelcel/0afaadd5701700c9c62d966b6a8ecd08>: mainboard MCU
`Silan SC92F8623B`; fan driver IC `JY01`; Honeywell particulate sensor (`HPMA115S0`); a 2.4" TFT
(`ST7789`, older notes `ILI9341`); a separate top control board `P0A-01 V1.0` with a `CY8CKIT-059`,
which does not describe the board in section 3.

## 5. MQTT

Root `aeris/v2/<device_id>`, or the configured `mqtt_topic_root` in its place. Payloads are
plain strings.

| Command topic | Payload | State topic |
| --- | --- | --- |
| `cmd/fan_percent` | `0..100` | `state/fan_percent`, `state/fan_pwm` |
| `cmd/lights` | `0` or `1` | `state/lights` |
| `cmd/screen_light` | `0` or `1` (TFT backlight only) | none |
| `cmd/ring` | key-light pattern byte `0..255` | `state/ring` |
| `cmd/ring_brightness` | percent `0..100`, five levels | `state/ring_brightness` (`0`, `25`, `50`, `75`, `100`) |
| `cmd/ring_blink` | half period in ms, `0` solid | `state/ring_blink` |
| `cmd/status_led` | `0` or `1` | `state/status_led` |
| `cmd/filter_days` | days remaining | `sensor/filter_minutes` |

Also `sensor/pm25` and `sensor/pm10` (5 s averages), and every 30 s `health/uptime_s`,
`health/wifi_reconnect_count`, `health/mqtt_reconnect_count`, `health/sensor_parse_errors`,
`health/command_drop_{button,mqtt,web}_count`, `health/mqtt_publish_drop_count`,
`health/ota_denied_count`.

## 6. USB serial provisioning

In setup mode, at any baud rate except 14400 and 28800 (Device OS uses those for DFU and listening
mode), the application reads one line:

```
PROV\t<ssid>\t<wifi_pass>\t<mqtt_host>\t<mqtt_port>\t<mqtt_user>\t<mqtt_pass>\t<topic_root>\t<device_id>[\t<ota_pass>]
```

It saves and answers `PROV OK rebooting`, or `PROV ERR <reason>`: `fields` (fewer than eight
values), `ota_pass` (under 16 characters), `port`, `ssid` or `host` (empty), `too long`,
`device_id` or `topic_root` (not topic-safe), `save` (EEPROM write failed). Fields are never
truncated or normalised; a line without `ota_pass` clears it. `IP?` prints the address. While
listening mode runs, Device OS owns the port: leave it with `x` first (`w` starts the Wi-Fi wizard).

## 7. Web API (port 80, no login)

Anyone on the network can call it; keep the unit on a trusted network.

| Request | Does |
| --- | --- |
| `GET /` | built-in web UI |
| `GET /api/v2/settings` | settings as JSON, without `wifi_pass`, `mqtt_pass` and `ota_pass` |
| `POST /api/v2/settings` | form fields `wifi_ssid`, `wifi_pass`, `mqtt_host`, `mqtt_port`, `mqtt_user`, `mqtt_pass`, `mqtt_enabled`, `device_id`, `mqtt_topic_root` and display fields; never `ota_pass` |
| `GET /api/v2/state` | live state, `firmware_version`, `firmware_build` |
| `POST /api/v2/control` | form fields `fan_percent`, `lights`, `screen_light` |
| `POST /api/v2/system/reboot` · `dfu` | reboot · enter DFU |
| `POST /api/v2/system/update` | opens the OTA listener on TCP 3232 for 60 s |

A validation failure answers HTTP 400 with JSON. The OTA listener sends `nonce=<32 hex>` and takes
`<cnonce 32 hex> <sha256(ota_pass + nonce + cnonce) hex>`; after `ok` the socket is Device OS's
YMODEM receiver. Without `ota_pass` the POST answers 409. Three well-formed wrong answers lock it
(423) until reboot; `health/ota_denied_count` counts every wrong answer across reboots. A connection
silent for 500 ms or sending a malformed line is dropped uncounted.

In setup mode the SoftAP page (`softap_http`) takes `GET /save?s=<ssid>&p=<pass>`, stores the
Wi-Fi credentials and reboots.

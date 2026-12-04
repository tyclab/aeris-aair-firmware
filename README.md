# Aeris aair firmware, tyclab flavour

Cloud-free firmware for the Particle Photon inside an Aeris aair 3-in-1 (Pro) air purifier: local
web API, MQTT, Home Assistant friendly, and a panel whose fan gauge is the tycstation squid. A fork
of [CliffLin/aeris-aair-air-purifier](https://github.com/CliffLin/aeris-aair-air-purifier), which
builds on [mjaymeyer/aeris-aair-home-assistant](https://github.com/mjaymeyer/aeris-aair-home-assistant);
the control core, web API and MQTT namespace come from those. Licence: GPL-3, see `LICENSE`.

Pins, parts, MQTT topics, the serial protocol and the web API:
[docs/hardware-components-and-interfaces.md](docs/hardware-components-and-interfaces.md). Code
structure: [docs/architecture.md](docs/architecture.md). Changes: [CHANGELOG.md](CHANGELOG.md).

## Warnings

- Back up the stock firmware first (a full 1 MiB flash dump over DFU) and keep it with the board
  revision notes.
- Never flash the bootloader over DFU or with a mismatched image: a wrong bootloader needs SWD to
  recover.
- Never hold `SETUP` past yellow to white: that factory reset restores the OEM's factory image.
- Custom firmware can brick the unit and voids the warranty; electrical safety and local
  compliance are yours.

## Hardware notes

- Stock units ship bootloader v7; Device OS 2.3.1 needs v1003 or newer, and DFU cannot write the
  bootloader. Update it once in listening mode over the serial console (`f`, YMODEM) with
  `photon-bootloader@2.3.1+lto.bin` from the Device OS release, then flash `system-part1`,
  `system-part2` and the application over DFU.
- DFU without a working application: hold `SETUP`, tap `RESET`, release when the LED blinks yellow.
  Holding `SETUP` about 3 s gives listening mode (serial console).
- Settings and the filter record live in emulated EEPROM and survive application flashes.

## Build

Needs `gcc-arm-none-eabi` 9.x on `PATH` and a Device OS v2.3.1 checkout. The Particle libraries
are submodules under `lib/`.

```bash
git clone --recurse-submodules https://github.com/tyclab/aeris-aair-firmware
git clone --branch v2.3.1 https://github.com/particle-iot/device-os.git
git -C device-os submodule update --init --recursive
make -C aeris-aair-firmware DEVICE_OS=$PWD/device-os
```

The image is `aeris-aair-firmware/target/aeris-aair-firmware.bin`: Device OS names it after the
checkout's folder.

`make` stamps each build (`firmware_build` in `/api/v2/state`), so two units running unreleased
work can be told apart. The `Firmware` workflow builds every pull request and push to `main` with
the pinned Device OS and toolchain; no workflow flashes a device.

## Flash

The commands run in `aeris-aair-firmware/`. Over USB (DFU):

```bash
stty -F /dev/ttyACM0 14400            # opening at 14400 baud enters DFU
dfu-util -d 2b04:d006 -a 0 -s 0x080A0000:leave -D target/aeris-aair-firmware.bin
```

Flash map: `0x08020000` system-part1, `0x08060000` system-part2, `0x080A0000` application.

Over Wi-Fi, once the unit runs a build with the update listener and has an `ota_pass`:

```bash
OTA_PASS=… tools/ota.py <unit-ip> target/aeris-aair-firmware.bin
```

The secret never crosses the wire (challenge and response), and Device OS checks the image before
it boots it. The same listener accepts system parts and a bootloader: treat `ota_pass` like a
flashing cable. The fan keeps running during the few seconds of transfer.

In the browser: <https://tyclab.github.io/aeris-aair-firmware/flasher/> (desktop Chrome, Edge or
Opera). It puts the unit into DFU, writes the application and optionally the Device OS 2.3.1 system
parts, and sends the provisioning line; it never writes the bootloader. WebUSB asks once more for
the DFU product id (`2b04:d006`). On Linux the browser needs access to USB vendor `2b04` (a udev
rule); Windows binds WinUSB by itself. Locally: `python3 -m http.server` in `docs/`, then open
`/flasher/`.

## Provision

In setup mode (no Wi-Fi configured, or after an 8 s press of Power), send the provisioning line
over USB serial:

```bash
WIFI_PASS=… MQTT_USER=… MQTT_PASS=… OTA_PASS=… tools/serial_provision.py <device_id> <topic_root> <ssid> <mqtt_host> [port] [tty]
```

`OTA_PASS` (16+ characters) is the unit's secret for Wi-Fi updates. It is set over USB only, never
over the network and never read back; without it Wi-Fi updates stay off (409). The tool leaves
listening mode (`x`) first and retries. The SoftAP setup page (`Aeris-XXXX`, `192.168.0.1`) also
works.

## Operate

| Control | Does |
| --- | --- |
| Up · Down | fan ±5 %; hold to repeat |
| AirQ | short: display on or off; 3 s: Wi-Fi on or off |
| Power | short: purifier on or off; 8 s: erase Wi-Fi and reboot into setup mode |
| `cmd/filter_days` (MQTT) | set the filter's remaining life in days; it counts down in minutes |
| `http://<unit-ip>/` | web UI and API (no login: keep the unit on a trusted network) |

The panel shows the fan as the squid's eight tentacles, PM2.5 and PM10 coloured by European AQI
band, and the Wi-Fi icon blue when connected, red when not.

## Regenerate the gauge

```bash
python3 tools/gen_gauge.py tools/squid.svg src/assets/gauge_logo.h 176
```

It renders the SVG with `rsvg-convert` from `nix shell nixpkgs#librsvg`. Never edit
`src/assets/gauge_logo.h` by hand.

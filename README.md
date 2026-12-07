# ZYC Simpo 5000 — Home Assistant integration

[![Marketplace][marketplace-badge]][marketplace]
[![Validate][validate-badge]][validate]
[![License: MIT][license-badge]](LICENSE)

Local, cloud-free monitoring of a **ZYC Simpo 5000** energy-storage bank over the
WiFi dongle's TCP protocol. Every battery module is read individually and exposed
as its own device, with whole-bank aggregates on top.

- **No cloud** — talks to the dongle directly on your LAN (port 8888).
- **No RS485 conflict** — leaves the battery's RS485 bus free for a Victron
  Cerbo GX (or any other) controller; the dongle uses its own BMS link.
- **Per-module + whole-bank** sensors, auto-discovering the number of modules.

> ⚠️ **Unofficial.** The protocol was reverse-engineered; this project is not
> affiliated with or endorsed by ZYC Energy. Use at your own risk. Read-only —
> the integration never writes to the battery.

## Features

Per module (device *ZYC Module N*):
voltage · current · power · temperature · **state of charge** ·
**state of health** · **cell imbalance** (max−min mV) with cell voltage max/min
and **individual `Cell 1`…`Cell 16` voltages** · remaining & full capacity ·
charge/discharge voltage & current limits · **cycle count** · firmware · a
**BMS warning** binary sensor.

Whole bank (device *ZYC Simpo Bank*):
total current & power (summed) · average voltage & temperature · pack **state of
charge** and **charge/discharge voltage & current limits** (the values the BMS
reports to the inverter) · average & minimum state of
health · **worst cell imbalance** across the bank · total remaining & full
capacity · cumulative **energy charged / discharged** (kWh, for the Energy
dashboard) · a bank-wide BMS warning.

Current uses the **Victron convention**: positive = charging, negative =
discharging.

## Installation

### Marketplace (one click)
[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=formiification&repository=ha-zyc-simpo&category=integration)

ZYC Simpo 5000 is in the default Marketplace catalog (Home Assistant 2026.11+).
The button opens it in **Settings → Marketplace**; click **Download**. No restart
is needed for a first install.

Prefer to search? **Settings → Marketplace**, search for **ZYC Simpo 5000**.
On Home Assistant older than 2026.11, find it the same way in **HACS**.

### Manual
Copy `custom_components/zyc_simpo/` into your HA `config/custom_components/`
folder and restart.

## Setup
[![Open your Home Assistant instance and start setting up ZYC Simpo 5000.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=zyc_simpo)

**Settings → Devices & services → Add integration → “ZYC Simpo 5000”**, then
enter the dongle's **IP address**. The number of battery modules is detected
automatically. The polling interval (default **60 s**) is configurable under the
integration's **Configure** (options).

## Energy dashboard
Add the bank's `energy charged` / `energy discharged` sensors under
**Settings → Dashboards → Energy → Battery systems**.

## Adding / removing modules
The bank is re-scanned on every startup, so expanding the bank or removing a dead
module is handled without reconfiguring. A removed module's entities go
*unavailable* (not broken) and its leftover device can be deleted from the UI.

## Troubleshooting

### Port 8888 refuses connections on the LAN
Sometimes the dongle stays reachable on the LAN (it answers ping and its
web page on port 80 opens) but **refuses TCP connections on port 8888**. The
integration then shows every module as *unavailable*. We saw this after expanding the bank with new modules:
the port stayed closed through power-cycles of the dongle and with its internet
access blocked.

**Workaround:** connect a phone (or any Wi-Fi device) to the dongle's own
access point (`ZYCA_<serial>`). The LAN listener on port 8888 came back right after that,
without a restart, and the integration recovered by itself. You can disconnect the
phone afterwards.

Also keep in mind:
- The dongle serves **one TCP client at a time**. Close ZYC Assist (or any
  other local tool using port 8888) while the integration is running.
- For large banks (e.g. 16 modules), a longer polling interval (120–300 s) keeps
  the dongle and the BMS bus less busy. Change it under the integration's **Configure** (options).

### Firmware version looks wrong after adding or updating modules
Each module reports **two** firmware versions in one register (the 0x04 block),
plus a build byte. Which of the two is in use is not tied to a fixed slot. On a
bank with old (M05) and new (M07) modules the raw values were:

| Module | Slot 1 | Slot 2 | Build | ZYC portal |
|---|---|---|---|---|
| master (old) | 2.32 | 2.32 | 0x12 | 2.32 |
| old slaves | 2.32 | 2.31 | 0x12 | 2.32 |
| new modules | 2.31 | 2.32 | 0x23 | 2.32 |

The portal value was always the **higher** of the two, which looks like a
dual-bank (A/B) firmware layout: an update goes to the inactive bank and the
module switches to it. We did not find a register that tells which bank is active, so
since v1.0.5 the *Firmware* sensor shows the newer version. Both raw slots and the build
byte are available as attributes (`bank_1`, `bank_2`, `build`). Up to v1.0.4 the
integration always read slot 1, which showed new modules as 2.31.0.

The firmware is re-read on every periodic module scan (about every 20 polls), and the
module's device page follows it without a reload.

## How it works
Reverse-engineered from the ZYC Assist Android app. The dongle runs a framed TCP
server on port 8888 (`F2 03 <addr> <cmd> 00 01 <len>` + CRC16/Modbus), reachable
both on its soft-AP and on your LAN. Each module is addressed 1..N; separate
commands return the realtime block, the pack aggregate, the per-cell voltages,
the serial and the firmware. Field scaling was calibrated against a Victron Cerbo
GX and the ZYC portal.

## Credits
Protocol reverse-engineering and integration by formiification. Built with the
help of Claude Code.

## License
[MIT](LICENSE)

[marketplace]: https://my.home-assistant.io/redirect/marketplace_repository/?owner=formiification&repository=ha-zyc-simpo&category=integration
[marketplace-badge]: https://img.shields.io/badge/Marketplace-Default-41BDF5.svg
[validate]: https://github.com/formiification/ha-zyc-simpo/actions/workflows/validate.yml
[validate-badge]: https://github.com/formiification/ha-zyc-simpo/actions/workflows/validate.yml/badge.svg
[license-badge]: https://img.shields.io/badge/License-MIT-green.svg

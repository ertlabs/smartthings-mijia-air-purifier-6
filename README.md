# Mijia Smart Air Purifier 6 — SmartThings Edge Driver

A SmartThings Edge driver for the **Mijia Smart Air Purifier 6** (`AC-M25-SC`, Xiaomi model `xiaomi.airp.mb5`), controlled **entirely over your local network** with the MIoT protocol.

| | Without this driver | With this driver |
|---|---|---|
| In SmartThings at all | **no** | yes |
| Where control happens | Xiaomi's cloud, via the Xiaomi Home app | **your LAN, UDP port 54321** |
| Works if your internet is down | no | **yes** |
| Readings in SmartThings | **none** | temperature, humidity, PM1 / PM2.5 / PM10, air quality, filter life |
| Control from SmartThings | **none** | power, mode, fan level, anion, UV, buzzer, child lock, display |

## The problem this solves

The Air Purifier 6 speaks Wi-Fi only. It is **not a Matter device** and it is not a Zigbee device, so SmartThings has no native support for it — it simply does not appear. The Xiaomi Home app talks to it through Xiaomi's cloud, which means your purifier is unreachable from your own automations and stops responding when your connection does.

The device does accept commands on the local network, using Xiaomi's MIoT protocol over UDP. That path needs two things SmartThings cannot discover on its own: the device's **IP address** and its **token**. Give the driver those and everything runs on your LAN, with the cloud out of the loop.

## Supported device

```
Product      : Mijia Smart Air Purifier 6
Sales model  : AC-M25-SC
Xiaomi model : xiaomi.airp.mb5
MIoT URN     : urn:miot-spec-v2:device:air-purifier:0000A007:xiaomi-mb5:1:0000D050
Protocol     : MIoT over miIO transport, UDP/54321, AES-128-CBC
```

**Check the model id before installing.** Xiaomi reuses product names across different hardware. `xiaomi.airp.rma6` is sold as "Mijia Smart Air Purifier 6C" and `zhimi.airp.mb5` is a different machine entirely. The Xiaomi Cloud Tokens Extractor prints the model id next to the token; if yours is not `xiaomi.airp.mb5`, this driver is the wrong one.

## Installation

1. Accept the channel invitation with the Samsung account that owns your hub:

   <https://bestow-regional.api.smartthings.com/invite/QG2o0wPxEl67>

2. Enroll your hub in the channel.
3. Under the enrolled hub, open **Available Drivers** and install *Mijia Smart Air Purifier 6*.
4. Get the device's IP and token with [Xiaomi Cloud Tokens Extractor](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor). Pick the same Xiaomi server region your Xiaomi Home app uses.
5. In the SmartThings app: **Add device → Scan nearby**. The driver creates one LAN device.
6. Open the new device's settings and fill in **IP Address** and **Token**.
7. Reserve the purifier's IP in your router's DHCP. If the address changes the driver goes quiet without reporting an error.

### Building it yourself instead

```
smartthings edge:drivers:package .
smartthings edge:channels:assign <driver-id> --channel <your-channel-id>
smartthings edge:drivers:install <driver-id> --hub <your-hub-id> --channel <your-channel-id>
```

## Getting the token

The token is a 32-character hex string that grants full local control of the device. Treat it as a password.

The extractor signs in to your Xiaomi account and lists every device on it with its IP, model id and token. Two notes from using it:

- **The QR login does not work with the Xiaomi Home app.** Its `+ → Scan` is a device scanner; shown a login code it answers *"cannot recognise this QR code, adding the device manually is recommended"*. Use the password login instead.
- **The tool serves its captcha and QR images on `http://127.0.0.1:31415`.** If an earlier run is still alive, both processes bind that port and the old one answers — you get a stale QR where the captcha should be. Kill the previous run before starting another.

## Settings

| Preference | What it does |
|---|---|
| `IP Address` | The purifier's address on your LAN. Reserve it in DHCP. |
| `Token` | The 32-character Xiaomi device token. |
| `Polling interval (seconds)` | How often the driver reads device state. 30–300, default 60. |
| `Create another device` | Creates a second device of the same model. Leave off unless you have two. |

## What it exposes

| Feature | Access | MIoT | SmartThings capability |
|---|---:|---|---|
| Power | RW | `siid 2` / `piid 1` | `switch` |
| Mode | RW | `siid 2` / `piid 4` — auto, sleep, favorite, idle | custom |
| Fan level | RW | `siid 2` / `piid 5` — levels 1–3 | custom |
| Favourite fan level | RW | `siid 9` / `piid 1` — 0–11 | custom |
| Humidity | R | `siid 3` / `piid 1` | `relativeHumidityMeasurement` |
| Temperature | R | `siid 3` / `piid 7` | `temperatureMeasurement` |
| Air quality grade | R | `siid 3` / `piid 3` — excellent to hazardous | custom |
| PM2.5 | R | `siid 3` / `piid 4` | `dustSensor.fineDustLevel` |
| PM10 | R | `siid 3` / `piid 5` | `dustSensor.dustLevel` |
| PM1 | R | `siid 3` / `piid 9` | `veryFineDustSensor` |
| Filter life | R | `siid 4` / `piid 1` | `filterState.filterLifeRemaining` |
| Reset filter | Action | `siid 4` / `aiid 1` | `filterState.resetFilter` |
| Anion | RW | `siid 2` / `piid 6` | custom |
| UV | RW | `siid 2` / `piid 7` | custom |
| Buzzer | RW | `siid 6` / `piid 1` | custom |
| Child lock | RW | `siid 8` / `piid 1` | custom |
| Display | RW | `siid 7` / `piid 1` | custom |
| Display brightness | RW | `siid 7` / `piid 2` — dim, normal | custom |

Not exposed: fault diagnostics, filter hour counters, AQI heartbeat, country code, motor RPM, reboot cause and device events.

## Network notes

The driver runs on the hub and sends UDP to the purifier directly, so **both have to be able to reach each other**. If your IoT devices sit on their own VLAN, the hub needs to be on that VLAN too, or inter-VLAN traffic to UDP/54321 must be allowed.

A warning from measuring this: Xiaomi devices answer the MIoT handshake reliably only from their **own subnet**. Probing a purifier from a different VLAN can return nothing at all while the device is perfectly healthy — ICMP gets through, the MIoT probe does not. Do not read that silence as "local control is disabled". Test from a host on the same subnet as the device.

## Credits

- **Transport** (`src/miot.lua`) is an independent implementation of Xiaomi's miIO/MIoT local protocol — the hello handshake, the 32-byte binary header, and the token-derived AES-128-CBC payload. The protocol is public and documented by projects such as [python-miio](https://github.com/rytilahti/python-miio); none of their code is used here.
- **`src/md5.lua`** is the MD5 core from [pure_lua_SHA](https://github.com/Egor-Skriptunoff/pure_lua_SHA) by Egor-Skriptunoff, MIT-licensed. The MIT notice is kept in the file header.
- The **device profile, the custom capabilities and `src/init.lua`** were written here from the published `xiaomi.airp.mb5` MIoT specification.

Thanks to [wonjj6768/smartthings-miot-edge-driver](https://github.com/wonjj6768/smartthings-miot-edge-driver), which first showed that Xiaomi MIoT devices can be driven locally from a SmartThings Edge driver. The code in this repository is an independent work and does not use theirs.

## Licence

MIT — see [LICENSE](LICENSE). `src/md5.lua` is MIT-licensed upstream (pure_lua_SHA) and keeps its own header notice.

Provided as is, with no warranty. The device token grants full local control of your purifier — keep it as private as a password.

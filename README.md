# Teltonika FMC125 + DualCam for Node-RED Dashboard 2

A single-tab Node-RED flow for a car tracked by a Teltonika **FMC125**, optionally with a **DualCam** camera and **Eye** Bluetooth sensors. The tracker connects straight to your Node-RED: no cloud platform, no subscription, and the data stays on your own server.

![FMC125 + DualCam demo](fmc125-dualcam.gif)

▶ Demo video: [youtu.be/AdZ4MLGVN54](https://youtu.be/AdZ4MLGVN54) · Short: [youtube.com/shorts/hBB1BfhafHY](https://youtube.com/shorts/hBB1BfhafHY)

![Car and sensors](screenshot-live.png)

## Features

- **Live dashboard:** speed, ignition, car battery voltage, driver, GPS, mobile signal, odometer and a live map. It works on a phone too (over VPN, for example).
- **Route archive:** trips of any day on a map, coloured by speed, with stops, parking times, events and camera photos. Trips are split automatically (15 minutes standing = new trip).
- **Events:** harsh braking / acceleration / cornering, crash, towing (parked car moved), tracker power loss and GSM jamming. They go to a daily log, the dashboard and Telegram.
- **DualCam:** photos and videos are downloaded over the Teltonika camera protocol (TCP 5028), linked to their events and shown on the map. Late photos get their real time from the route. Interrupted video downloads resume. If a transfer gets out of sync (e.g. after a CRC error), the connection is reset and the camera reconnects on its own.
- **Video on request:** pick any time on the map or in the archive, and the flow asks the camera for that clip (it goes out when the ignition is on).
- **Geofence zones:** draw them on the map, get Telegram messages on entry / exit.
- **Telegram control panel:** buttons for photo now, cabin photo, periodic photos on/off, camera status, and optionally camera power.
- **Parking mode:** a wiring example with a Victron BatteryProtect and a relay, so the camera records while parked without draining the battery.
- **Theft alarm:** ignition on, but none of the known drivers' Eye key tags is in the car → Telegram alarm, cabin photo and position updates.
  - **Key tag left at home:** if the tracker could still hear the tag from your flat when the car started, the alarm fires once the car leaves the zone where it was parked (90 s without the tag), or after the tag has been missing while driving for longer than the learned limit.
  - **Learning limit:** every trip measures how long the tracker misses the tag while it *is* in the car. After 5 trips the limit becomes 1.5 × the longest gap (2–10 minutes). The values are shown under the State node.
  - **Camera check:** during an alarm every position update comes with a fresh cabin photo; if a requested photo does not arrive within 5 minutes, Telegram tells you the camera may have been disconnected.
- **Eye sensors:** temperature, humidity and battery of the sensor in the car and the driver's key tag, received by the FMC125 and optionally by your routers at home (MQTT).
- **Watchdogs:** tracker silent while driving, camera frozen (automatic restart), low car battery while parked, low Eye sensor battery.
- **English and Hungarian UI**, switchable on the dashboard.
- **Demo mode:** a fictional car drives around central Helsinki, so you can try everything without any hardware.

| Route archive | Event with photo | Mobile |
|---|---|---|
| ![Archive](screenshot-archive.png) | ![Event](screenshot-event.png) | ![Mobile](screenshot-mobile.png) |

## Tested with

| Component | Status |
|---|---|
| Teltonika FMC125 + DualCam + Eye Sensor / Eye Beacon | Tested on real hardware, in daily use |
| Node-RED 4.x / 5.x + Dashboard 2 (`@flowfuse/node-red-dashboard` 1.36+) | Tested |
| Node-RED on a Synology NAS | Tested |
| Other Teltonika trackers (FMB / FMC / FMM series) with Codec 8 Extended | Not tested. The tracker part should work, the camera part needs DualCam support. Feedback is welcome. |

## Requirements

- Node-RED 4.x or later (3.1+ at the very least: the DualCam reset uses `msg.reset` on the TCP reply node), with `functionExternalModules` enabled (the default in new installs; the flow uses the built-in `fs` and `child_process` modules)
- [`@flowfuse/node-red-dashboard`](https://flows.nodered.org/node/@flowfuse/node-red-dashboard) (Dashboard 2)
- [`node-red-contrib-telegrambot`](https://flows.nodered.org/node/node-red-contrib-telegrambot) (install it even if you don't use Telegram; without a chat ID nothing is sent)
- The tracker must reach Node-RED on **TCP 5027** (and **5028** for the camera): a public IP with port forwarding, or a VPN. In Docker, publish both ports.
- Internet access in the browser for the maps (OpenStreetMap tiles, Leaflet from unpkg.com)
- Optional: `ffmpeg` to convert camera videos to MP4 (without it the raw `.h265` files are kept)

## Installation

1. Install the two packages above (Menu → **Manage palette**).
2. Menu → **Import** → paste `node-red-teltonika-fmc125-dualcam.json` → **Import** → **Deploy**.
3. Open `http://<node-red>:1880/dashboard/fmc-live`. Demo mode is on, so the demo car appears within a few seconds. The archive is at `/dashboard/fmc-archive`.

The flow contains its own Dashboard 2 pages, groups, base and theme. If you already have a dashboard, open the two imported pages, select your existing base and theme, and delete the extra ones.

## Configuration

Double-click the **Teltonika FMC125 + DualCam** tab → **Environment Variables**.

| Variable | Example | Meaning |
|---|---|---|
| `FMC_DEMO` | `true` | Demo mode. Set it to `false` when your tracker is connected. Demo data is kept in a separate `demo/` folder. |
| `FMC_LANG` | `en` | Default language (`en` / `hu`) for the dashboard, Telegram and node status texts. |
| `FMC_DATA_DIR` | `/data/fmc125` | Folder for the logs, photos and videos. `/data` is Node-RED's folder in the official Docker image. |
| `FMC_IMEI` | `350000000000000` | Your tracker's IMEI (comma-separated list for several). Other IMEIs are rejected. While empty, every IMEI is accepted and shown on the Debug tab, so you can copy it. |
| `TELEGRAM_CHAT_ID` | `123456789` | Your Telegram chat ID. Messages only go here, and commands are only accepted from here. Empty = no Telegram. |
| `FMC_DRIVERS` | `[{"slot":2,"name":"Anna"}]` | Drivers: the slot of their Eye key tag in the tracker's EYE list → name. Used for the driver display and the theft alarm. Empty (`[]`, the default) = no driver detection and no theft alarm. |
| `FMC_EYE_TAGS` | `{"car":{"name":"Car sensor","mac":"AA:BB:CC:DD:EE:FF"},"key":{"name":"Key tag","mac":"AA:BB:CC:DD:EE:FF"}}` | Names, and MAC addresses for the optional router (MQTT) reception. |
| `FMC_ROUTER_SITES` | `{"home":"Home"}` | Optional: if the MQTT topic contains `home`, the sensor is at "Home". |
| `FMC_MAP_CENTER` | `47.4979,19.0402` | Where the archive map starts when there is no data. Empty = the first zone. |
| `FMC_TZ` | `Europe/Budapest` | Time zone for messages. Empty = the server's time zone. Daily files use the server's time zone, so set `TZ` in Docker too. |
| `FMC_BATTERY_ALERT` | `12.25,12.10` | Car battery warning and urgent levels while parked (V). Empty = off. |
| `FMC_CAM_RELAY` | `false` | `true` only if you wired the camera power through a relay on DOUT1 (see below). |
| `FMC_CAM_OFF_V` | `12.3` | With `FMC_CAM_RELAY`: switch the camera off below this voltage while parked. `0` = never. |
| `FMC_FFMPEG` | `/usr/bin/ffmpeg` | Path of ffmpeg if it is not found automatically. |

### Telegram

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy the token.
2. Open the **FMC125 bot** configuration node (in any Telegram node) and paste the token.
3. Send any message to your bot, find your chat ID (e.g. with [@userinfobot](https://t.me/userinfobot)), and put it in `TELEGRAM_CHAT_ID`.
4. Deploy, then send `/start` or anything to the bot: it answers with the button keyboard.

All Telegram messages pass through the **Telegram filter** node. Nothing is sent in demo mode or while `TELEGRAM_CHAT_ID` is empty.

## Tracker configuration (Teltonika Configurator)

These are the settings I use. Check them against Teltonika's documentation for your firmware.

**System / GPRS**
- Data protocol: **Codec 8 Extended** (the flow only decodes Codec 8 Extended).
- Server: your public IP or domain, port **5027**, protocol **TCP**.
- Open Link Timeout: **300 s**. The flow sends commands (photo now, video request, camera power) through this open link.

**Data acquisition** (Home / Roaming / Unknown)
- On Moving: min distance 30 m, min angle 15°.
- On Stop: min period and send period **240 s**. This keeps the link open while parked, so Telegram commands go out within minutes. It costs more mobile data than the default.

**Features**
- Green Driving, Crash Detection, Towing Detection, Unplug Detection and Jamming: enable the ones you want, with a priority that sends a record when they happen. The flow recognises them by their event IO IDs (253/254, 247, 246, 252, 249).

**Bluetooth 4.0 → EYE sensors**
- Slot **1**: the Eye sensor that stays in the car (temperature, humidity, battery).
- Slot **2** (or as set in `FMC_DRIVERS`): the driver's Eye key tag.
- Enable the EYE temperature, humidity and battery voltage I/O elements.

**DualCam** (optional)
- RS232 mode: DualCam, 115200 baud.
- Camera server: your public IP or domain, port **5028**.
- Pick the photo / video triggers you want (crash, towing, unplug, Green Driving) and the periodic photo interval. Camera metadata version 3.

## Optional: Eye sensors seen by your routers

If a router at home (or anywhere) publishes the Eye sensors it sees over MQTT, the dashboard also knows that the car or the key tag is at home, even when the tracker is asleep.

1. Set your MQTT broker in the **MQTT broker** configuration node and switch on **Connect automatically**.
2. Make the router publish to a topic like `ble/home/...`. The payload may be `{ "name", "mac", "rssi", "data" }`, or an object holding one such value. `data` may be a JSON string or object with `temperature`, `humidity`, `voltage(mV)`, `moving state`, `move count`.
3. Fill in the MAC addresses in `FMC_EYE_TAGS` and the site names in `FMC_ROUTER_SITES`.

## Hardware example: parking mode (Victron BatteryProtect + relay)

Out of the box the DualCam usually runs on ignition power, so it records nothing while the car is parked. On permanent power it keeps recording, but it slowly drains the car battery. This is how I solved it in my own car. It is one working example, not the only way: check Teltonika's DualCam installation guide and your car's wiring before you copy it.

**Two protection layers**
1. The flow switches the camera off while parked below `FMC_CAM_OFF_V` (12.3 V by default), and back on with the ignition.
2. A Victron BatteryProtect cuts the camera's power below 12.0 V in hardware, even if the flow, the server or the internet is down.

**Parts I used**
- Victron BatteryProtect 65 (BP-65, the plain, non-Smart version)
- 12 V relay module with a normally closed contact (terminals: coil +, coil −, C, NC, NO)
- 2 A blade fuse with an inline holder
- Wago 221 lever connectors, ferrules, 0.75–1 mm² wire, two M6 ring lugs for the BatteryProtect

**Wiring**

```
permanent +12 V ──[2 A fuse]──► BatteryProtect IN
BatteryProtect OUT ───────────► DualCam red (+)
BatteryProtect GND pin ───────► common ground (with the tracker and the camera)

relay coil + ◄── permanent +12 V
relay coil − ◄── FMC125 DOUT1
relay C + NC ──► BatteryProtect REMOTE (instead of the factory wire bridge)
relay NO: not used
```

- **DOUT1 off** → relay released → NC closed → BatteryProtect on → **camera on**. If the tracker, the relay or the wiring fails, the camera stays powered.
- **DOUT1 on** → relay pulled → NC open → BatteryProtect off → camera off.
- The BatteryProtect GND pin is the middle one of the PROG / GND / ALARM pins. ALARM is not used.
- The camera's serial lines (in my install): tracker green/white (TX) → camera green, tracker white (RX) → camera yellow, common ground. Check the DualCam manual for your cable.
- Then set `FMC_CAM_RELAY = true`. The Telegram / dashboard **Camera OFF / ON** buttons and the automatic low-voltage switch-off start working.

**Programming the BatteryProtect** (setting 8 = off at 12.0 V, back on at 13.0 V, mode A)
1. Connect IN (+) and GND (−) firmly (not hand-held), and pull out the REMOTE plug (unit off).
2. Wait 15–20 seconds, then bridge PROG to GND. The display steps through the settings: release at **8**.
3. The display confirms 8 and then A. Put the REMOTE plug back.
4. A dot flashing every 5 seconds means the output is on. E1 = short circuit, E3 = under-voltage.

13.0 V is only the level where it switches back on after a cut-off. A parked car at around 12.6–12.7 V stays powered.

**What to expect** (my numbers, 62 Ah battery): camera about 220 mA, camera + tracker + car about 0.25–0.3 A, so 6–7 Ah a day. That is roughly 3.5–4.5 days of parking before the cut-off, a normal weekend uses 16–18 Ah. If your car stands for weeks, switch the camera off from Telegram.

**Lessons from my install**
- The thin camera wire broke strand by strand at a lever connector because of vibration, and the camera kept freezing. Crimp ferrules on thin wires (or strip longer, twist and fold double), and zip-tie the connectors for strain relief.
- Never remove the SD card while the camera is powered.
- Test with a multimeter: BatteryProtect IN and OUT, both sides of each connector, and camera red–black.

> **Warning:** you do this at your own risk. Work on car electrics only if you know how, fuse every new supply line, and follow Teltonika's and Victron's installation guides. **Never set `FMC_CAM_RELAY = true` if DOUT1 drives anything else** (a starter-cut relay, for example): the flow would switch it.

Without the relay and the BatteryProtect everything else works, and the camera runs on whatever power you gave it.

## Security notes

- Ports 5027 / 5028 are open to the internet. Set `FMC_IMEI`, so only your tracker is accepted. Connecting IPs are logged in `incoming_ips.txt`.
- Like every Node-RED `http in` endpoint, the photos and videos (`/fmc125/media/...`) have no password by default. Keep Node-RED behind a VPN, or set `httpNodeAuth` in `settings.js`.
- Telegram commands are only accepted from `TELEGRAM_CHAT_ID`.
- The logs contain exact positions. Keep `FMC_DATA_DIR` private, and if other people drive the car, tell them it is tracked (in the EU this is also a GDPR question).

## Files

| File | Content |
|---|---|
| `track_YYYY-MM-DD.ndjson` | GPS points of the day. |
| `events_YYYY-MM-DD.ndjson` | Events of the day. |
| `media_YYYY-MM-DD.ndjson`, `media/YYYY-MM-DD/` | Camera photos and videos, and their index. |
| `geofences.json` | The zones drawn on the map. |
| `state_cache.json` | Last dashboard state (survives restarts and re-imports). |
| `dualcam_YYYY-MM-DD.log`, `incoming_ips.txt` | Camera session log, connecting IPs. |
| `demo/` | The same files for demo mode. |

Nothing is deleted automatically: clean up old photos and videos when the disk gets full.

## Support

This is a free hobby project, and support is **best effort**. Bug reports and questions are welcome as GitHub issues or on the Node-RED forum, but I can't promise a quick answer or a fix. Please include your tracker model and firmware, your Node-RED and Dashboard 2 versions, and what the Debug tab shows.

## About this project

The flow was designed and tested by me on my own car and equipment. Most of the code was written with AI assistance (Claude by Anthropic).

The demo route uses road data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL). Map tiles: © OpenStreetMap contributors.

## Magyarul röviden

Node-RED (Dashboard 2) flow Teltonika FMC125 trackerhez, DualCam kamerához és Eye érzékelőkhöz: élő műszerfal, útvonal archívum térképen, események, kamera képek és videók, geofence, Telegram vezérlőpult és lopásriasztás (otthon felejtett kulcstartónál is: a zónából kihajtva riaszt, a küszöb útonként tanul, és szól, ha a kamera nem küld képet). A parkolás közbeni kamerához (Victron BatteryProtect + relé) bekötési példa is van a fenti angol leírásban. A felület magyarul is elérhető: az `FMC_LANG` változó legyen `hu`, vagy használd a műszerfal HU/EN kapcsolóját. A beállítás lépései megegyeznek a fenti angol leírással. Ingyenes hobbiprojekt, a támogatás „best effort” alapon működik: a kérdéseket és hibajelentéseket szívesen fogadom, de gyors választ nem tudok ígérni.

## License

MIT, see [LICENSE](LICENSE). Provided "as is", without warranty of any kind.

Teltonika, FMC125 and DualCam are trademarks of Teltonika. This project is not affiliated with or endorsed by Teltonika.

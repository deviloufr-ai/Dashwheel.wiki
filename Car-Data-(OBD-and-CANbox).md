# Car data (OBD and CAN box)

![Live car data](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/02_live_car_data.jpg)

Dashwheel reads the car two ways: a **Bluetooth OBD adapter**, and the **head unit's own CAN box** where the firmware shares it.

## OBD (ELM327 Bluetooth)

- **Readings:** speed, revs, coolant and intake temperature, throttle, engine load, fuel level, module voltage, polled twice a second.
- **Fault codes:** read and clear (modes 03 / 04 / 07), engine lamp state, a raw-replies view for debugging. Works with CAN cars whose computers all answer a broadcast (headers on or off).
- **Connects by itself** when the ignition comes on and recovers from drops; it stays connected while the [second screen](Second-Screen-%28Raspberry-Pi%29-%E2%80%90-experimental) shows readings.
- **Advanced readings (experimental):** Settings → Car → *Advanced readings* tries standard PIDs, then requests proposed by the AI for your car (e.g. DPF soot load), keeping only those that answer plausibly and steadily.

Setup: pair the adapter in Android's Bluetooth settings first; its name should contain `OBD`, `ELM` or `327`. Generic OBD only sees engine / emissions faults: ABS, airbag and body faults need the maker's tool.

**Status:** daily use (C4 Picasso, generic ELM327).

## The head unit's CAN box (QF firmware)

Doors, bonnet, tailgate, fuel level, lights, mileage, trip and consumption, range, reversing, ignition (ACC), seat belt, tyre pressures, steering angle, parking radar, climate: whatever your CAN box and car provide.

- Doors and car status need the one-time `WRITE_SECURE_SETTINGS` grant or root; the **CAN monitor** (raw frames) needs root. See [[Root and PMPatch3]].
- The fuel level can be **learnt** for cars whose OBD reports none.
- The ignition signal drives OBD reconnects, the start-up briefing and saving the parking spot.

**Status:** car-tested on the K706 with an RZC Peugeot-protocol CAN box.

## Car signals: teach Dashwheel your car

Settings → Car → **Car signals** shows what Dashwheel reads from the car and where it comes from.

- **Find** teaches it a missing signal: open and close a door three times as the voice asks (from outside the car if you like), then pick what changed. Works for **doors, reverse gear, headlights and the driver's seat belt**; learned signals feed the door alert, the reverse view, the dark look and the belt reminder.
- **Raw sniffer:** every CAN box frame, head-unit flag, setting and message as it changes, with marks, and a recording you can send to the phone (handy for a bug report on another car).
- Pick which **camera** the reverse view opens.

**Status:** emulator-tested; new on 2026-10-04.

## Derived data

- **Gear** widget: estimates the gear from revs per km/h and learns your gearbox's ratios; R from the reverse signal.
- **Eco driving** score, trip computer, break reminder, fuel to destination, **fuel log** with real consumption.
- **Drive log** sent to the phone: see [[Phone Link and Companion]].

## Demo

No adapter? [[Demo Mode]] fakes a drive through every feed.

# Car data (OBD and CAN box)

![Live car data](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/02_live_car_data.jpg)

Dashwheel reads the car two ways: an **ELM327 OBD adapter** (Bluetooth or USB cable), and the **head unit's own CAN box** where the firmware shares it.

## OBD (ELM327 adapter)

- **Readings:** speed, revs, coolant and intake temperature, throttle, engine load, fuel level, module voltage. Speed and revs are read about every 0.7 s, in one combined request on CAN cars (back to one each if the car or adapter refuses it), the rest in turn. When the engine computer never answers, or goes quiet while moving, the **GPS speed** shows instead of a stuck 0.
- **Fault codes:** read and erase (modes 03 / 04 / 07), engine lamp state, a raw-replies view for debugging. Works with CAN cars whose computers all answer a broadcast (headers on or off). The answers of two computers are no longer mixed up, the scan isn't re-run on a reconnect within 10 minutes, and *Clear* only reports done when the car confirmed it. Codes are spoken by name, and a fault the car already reported only counts as new again after 3 days unseen or once the codes are erased.
- **Older (K-line) cars:** the adapter gets up to 12 s to find the protocol; an adapter that never answers is given up in about 10 s.
- **Connects by itself** when the ignition comes on and recovers from drops; it stays connected while the [second screen](Second-Screen-%28Raspberry-Pi%29-%E2%80%90-experimental) shows readings. Turn **Connect by itself** off (Settings → Car data → OBD adapter) to keep the adapter paired but connect only when you tap OBD in the bar.
- **Leaves CarPlay and Android Auto alone:** while either starts, and for 45 s after it connects, Dashwheel doesn't call the adapter.
- **My readings:** Settings → Car data → **My readings**: type any OBD request with the formula that turns its answer into a value, and *Test* shows the car's raw answer and the result. Readings can use the others by name (speed, rpm, coolant, load, LPG level, your own) with + - * /, min, max, abs, round, if and comparisons. **Running totals** add a value up over time, so litres an hour become litres used, each with a Reset. The **My readings** tile shows them; *Add examples* sets up LPG use from the air flow; on a VW diesel it offers boost, boost target, oil temperature, torque and power. **Any reading can stand for a car element** (speed, revs, temperatures, fuel level, range, volts, consumption, parking brake, reverse, headlights, indicators, belt, each door): the gauges, car status and door alert then show it ahead of the built-in value. Only read requests and safe diagnostic sessions are accepted: nothing can write to the car or clear codes. **Status:** emulator only.
- **Advanced readings (experimental):** Settings → Car data → *Advanced readings* tries standard PIDs, then requests proposed by the AI for your car (e.g. DPF soot load), keeping only those that answer plausibly and steadily.

Generic OBD only sees engine / emissions faults: ABS, airbag and body faults need the maker's tool.

**Status:** daily use over Bluetooth (C4 Picasso, generic ELM327).

### How Dashwheel reaches the adapter

Everything about the adapter is in **Settings → Car data → OBD adapter**: which adapter, *Forget*, and *OBD reached through*.

| Way | Setup | Status |
|---|---|---|
| **Bluetooth** on the head unit | Pair the adapter in Android's Bluetooth settings (PIN 1234 or 0000), then tap the OBD button or the adapter row and pick it. A tap on OBD switches Bluetooth on and redoes a lost pairing | Daily use |
| **USB cable** | Plug the adapter into a USB port of the head unit, then tap OBD and pick it at the top of the adapter list: it then connects by itself at every start | New on 2026-10-10, not tried with a real adapter yet |
| **Through the phone** | In the companion, *OBD through this phone* → *Choose the adapter*: the phone holds the Bluetooth adapter and passes it on over the phone link, so calls and Android Auto on the head unit's Bluetooth no longer get in the way | Experimental |

**No more freezes (2026-10-10):** the adapter's name and the way it is reached are looked up off the screen's thread and kept ready, and picking or dialling an adapter runs off it too. On a unit whose Bluetooth was half asleep, those calls used to stall the whole screen. When the phone starts offering the adapter while the unit is already connecting on its own Bluetooth, the link moves to the right side once it is up.

*OBD reached through* offers **Automatic**, **Bluetooth**, **USB** or **Phone**. Automatic uses a USB adapter first when one is plugged in, then the phone when its companion holds the adapter, else the head unit's Bluetooth; pull the cable out and it goes back to Bluetooth.

**USB adapters:** ELM327 cables with FTDI, CH340, PL2303 or CP210x chips, and adapters that show up as a plain USB serial port (STN-based ones such as OBDLink or OBDX). Dashwheel finds the adapter's speed by itself (38400, 115200, 500000 baud and others) and remembers it. Handy on head units that refuse Bluetooth devices other than their own (reported on Joying units). A USB device is only used once it answered like an adapter or you picked it: Dashwheel never opens a **TPMS receiver** (same chip as many OBD cables), a network adapter, a GPS or camera dongle on its own, and no longer asks Android to open it when something is plugged in, so the tyre app keeps its receiver.

### When the unit's Bluetooth gets in the way (K706 / QF)

- A phone whose **wireless Android Auto** keeps connecting and dropping jams the unit's Bluetooth module, and the adapter stops answering, even after the phone leaves. The OBD message says so: turn wireless Android Auto off on the phone. Calls and music over Bluetooth keep working beside the adapter. The voice warning is only spoken when the unit's log shows Android Auto really took the link, and never for an iPhone.
- After the unit sleeps, its module can hand the adapter's link to Android Auto. Dashwheel sees it and restarts the module (root or the unit's ADB, never during a call); the adapter is back about a minute later.
- A unit that starts with Bluetooth off gets it switched on while the ignition is on.

**Deep OBD instead of an adapter (experimental):** where the Deep OBD app (BMW / VAG) is installed, *OBD readings from* picks **Adapter** or **Deep OBD**. With Deep OBD, Dashwheel leaves the adapter alone and takes the readings Deep OBD broadcasts (turn on its data broadcast); tap a line to change what it counts as. Fault codes and advanced readings still need the adapter. Tried with simulated broadcasts only.

## The head unit's CAN box (QF firmware)

Doors, bonnet, tailgate, fuel level, lights, mileage, trip and consumption, range, reversing, ignition (ACC), seat belt, tyre pressures, steering angle, parking radar, climate, **outside temperature**: whatever your CAN box and car provide.

- **The unit's MCU without root:** on ROCO K706 / QF units Dashwheel listens to the unit's MCU directly. Doors, learned fuel and range, supply voltage, headlights, the CAN monitor and steering-wheel learning work without root where this works.
- **Outside temperature** comes from the car's own sensor (through the head unit, else the OBD adapter's outside air reading), without internet, and replaces the weather's temperature wherever one is shown; there is an *Outside* bar readout too.
- **Radio:** the station's RDS name and radio text reach the radio tile even with the radio screen closed.
- Without the MCU feed, doors and car status need the one-time `WRITE_SECURE_SETTINGS` grant or root. See [[Root and PMPatch3]].
- **FYT units need no root at all:** Dashwheel binds the firmware's own CAN service (`com.syu.ms`), as any app may. Speed and revs come from it, the doors and other signals from what you teach in the Signal Finder (which also listens to the main module, where some cars give reverse, the parking sensors and the doors), and the CAN monitor lists its codes live. Waiting for testers.
- The fuel level can be **learnt** for cars whose OBD reports none.
- The ignition signal drives OBD reconnects, the start-up briefing and saving the parking spot.

**Status:** car-tested on the K706 with an RZC Peugeot-protocol CAN box.

### Peugeot, Citroën and DS: the car's own computer

- **Trip computer** in the **Car status** tile (was *Car lights and odometer*): instant consumption, range, trip 1 and trip 2 (distance, average consumption, average speed), mileage, lights and parking brake. The car's range feeds the range readouts.
- **Every warning the car reports**, as the car's own info app shows them ("Left rear brake light bulb out", "Engine fault, have it repaired"), in your language. Dashwheel asks for them when the ignition comes on and every few minutes while driving, no tile needed. Serious ones and broken bulbs come up on the Now tile and are spoken with *Warnings and tips* on; all of them are in Car status and in **Car problems** (was *Fault codes*), which also works without an OBD adapter. See [[Widgets and Designs]].
- On the K706 the questions go the way the car's own app sends them, through the unit's MCU.

**Status:** car-tested (C4 Picasso).

Cars whose head unit sends no body data no longer show made-up lights, mileage, range or parking brake: those tiles wait for real data.

## Tyres from a USB TPMS receiver

The Tyres tile and the tyre warnings also work with a **433 MHz USB TPMS receiver** (CH340 chip, 19200 baud) and its four sensors, on any head unit.

- Settings → Car → **USB tyre sensors**: pick the receiver, see what it is doing and each tyre's pressure and temperature as read, choose bar, kPa or psi. Once chosen, Android can let Dashwheel keep it when it is plugged in again, without asking at each start.
- Set your own **low pressure, high pressure and hot tyre** limits there. The tyre warning and its voice follow them, whatever reports the tyres; a car with known tyre pressures still takes 80 % of those as its low limit.
- The Tyres tile and its *Tyre map* design show each tyre's **temperature** under its pressure and a mark when a sensor's **battery** is low.

**The unit's own TPMS box stuck on "device error":** with root, when no tyre has been heard for 3 minutes above 20 km/h, Dashwheel switches the box's USB port off for two seconds and on again, as a hand on the plug would, and says so. At most once in 30 minutes, only on a unit whose tyres were heard once, and only when the box is the one USB serial device besides the saved OBD cable.

**Status:** USB receiver new on 2026-10-20 (a tester's request, [issue #65](https://github.com/deviloufr-ai/Dashwheel/issues/65)); box reset new on 2026-10-16. Not yet confirmed in a car.

## USB CAN adapter (CANable, slcan or candleLight)

Settings → Car → **USB CAN adapter**: a CANable or other adapter on **slcan** or **candleLight** (gs_usb) firmware, wired to the car's CAN bus, at 125k, 250k, 500k or 1M. Dashwheel only listens: the adapter is opened listen-only, and one that can't be is left closed. Its page lists every frame id heard with its last bytes and how often they change, to find the one that moves with a pedal, a door or the fuel gauge. In My readings, **From the CAN bus** takes a frame id and a formula over its bytes A to H (`bit(A, 1)`, `C * 100 / 250`); such readings show the moment their frame arrives. **Status:** new on 2026-11-14, not tried with a real adapter yet.

## Car signals: teach Dashwheel your car

Settings → Car data → **Car signals** shows what Dashwheel reads from the car and where it comes from.

- A learned door's new state counts once it has held for about a second, so a flickering door no longer jumps between Closed and Open. The **Doors** tile is offered as soon as a door is taught, with no root.
- **Find** teaches it a missing signal: open and close a door three times as the voice asks (from outside the car if you like), then pick what changed. Works for **doors, reverse gear, headlights and the driver's seat belt**; learned signals feed the door alert, the reverse view, the dark look and the belt reminder.
- **Raw sniffer:** every CAN box frame, head-unit flag, setting and message as it changes, with marks, and a recording you can send to the phone (handy for a bug report on another car).
- Pick which **camera** the reverse view opens.

**Status:** emulator-tested; new on 2026-10-04.

## Derived data

- **Speed correction** also applies to the GPS speed on cars without OBD, above 15 km/h.
- **Gear** widget: estimates the gear from revs per km/h and learns your gearbox's ratios; R from the reverse signal.
- **Eco driving** score, trip computer, break reminder, fuel to destination, **fuel log** with real consumption.
- **Drive log** sent to the phone: see [[Phone Link and Companion]].

## Demo

No adapter? [[Demo Mode]] fakes a drive through every feed.

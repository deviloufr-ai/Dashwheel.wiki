# Widgets and designs

![Widget designs](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/05_widget_designs.jpg)

## Built-in widgets (55+)

| Category | Widgets |
|---|---|
| **At a glance** | **Now**: one tile with the one thing that matters right now: a fault or a car warning (a bulb out, low oil; a tap opens Car problems), a turn within 1 km, low fuel, the parking timer ending, a break, rain or a weather warning, an appointment within 2 hours, servicing due; else a calm line with the time, weather and range. While driving it changes card only when something more pressing comes up; parked, it pages through what is active. A tap does the useful thing (that tile's dashboard, the cheapest fuel nearby, guidance to the appointment, said first with a few seconds to cancel) |
| **Driving** | Speed, compass, trip computer (*This drive* and *Since fill-up* side by side: distance, time, average speed, fuel and its cost), **drive history** (this week's distance, drives and cost, then your latest drives), g-force, eco driving, break reminder, **gear** (R / 1–6 / N, estimated from revs and speed), **speed limit** (OpenStreetMap; can say "Over the limit, 80" once per limit, off until you turn it on), **GPS** (satellites, accuracy, altitude), **performance timer** (0–50, 0–100 km/h, 400 m, best times kept) |
| **Navigation** | Built-in map, Google Maps / Waze directions, Maps window, Google Maps inside, parking spot, **parking timer** (30 min / 1 h / 2 h, the phone reminds you), fuel to destination, fuel prices (France, and Germany with a Tankerkönig key), **home and work** (drive time, one tap guides), **commute** (average and best times), **speed cameras** (next fixed camera from OpenStreetMap; spoken warnings off by default, as they are illegal in some countries, France included) |
| **Vehicle** | Telemetry, **Consumption** (fuel burned now, since the last fill-up and on average), **Car problems** (was *Fault codes*, see below), all OBD data, fuel & range, **fuel log** (refuels, real consumption, cost of 100 km), doors, **Car status** (was *Car lights and odometer*: range, consumption, both trips, mileage, lights, parking brake, and the car's own messages first on a Peugeot, Citroën or DS), **tyres** (pressure, temperature and low sensor battery, from the CAN box or a [USB TPMS receiver](Car-Data-%28OBD-and-CANbox%29#tyres-from-a-usb-tpms-receiver)), **My readings** (your own OBD requests, see [[Car Data (OBD and CANbox)]]), **3D Car status** (the 3D car alone, see below), **engine temperatures** (20-minute graph), CAN monitor, particle filter, engine warm-up, battery, my car, servicing, **LPG tank** (see [[Car Care and Servicing]]) |
| **Info & comms** | Clock, weather (with hourly rain; the car's own outside temperature when the car sends one; says *no internet* in plain words when the unit is offline), **weather alerts** (official warnings here and at your destination; orange and red spoken), agenda, quick dial / phone favourites, **share my arrival** (texts a favourite your ETA through the phone), notifications, audio, **voice notes** |
| **Media & apps** | Music player (any app, plus the unit's BT music and radio; a DAB+ or web radio's station takes the line above the song for as long as it plays, with the artist under it, in every design; a factory music player that names no title shows its display title, its notification or its name instead of *Nothing playing*), **radio presets** (your stored FM stations from every FM band; a tap tunes directly, switching back from AM first; names the radio announces are remembered and shown first), app launch bar, dashboard bar |
| **System** | **Head unit monitor**: CPU, RAM, temperature, busiest apps with *Stop* (CPU and apps need root), and the [second screen](Second-Screen-%28Raspberry-Pi%29-%E2%80%90-experimental)'s board while linked: its load, temperature, clock and memory, with a warning when it is under-powered or too hot |
| **Switches** | **Wi-Fi** and **Bluetooth** on / off, **Wi-Fi networks** and **Bluetooth devices** (your connected phone on top; join or connect with a tap where the unit allows it), **screen light** (day and night levels that follow the headlights, or sunset and your set times on units that hear nothing of the headlights; never below 5 %), Wi-Fi and mobile data with their signal bars, **Report a problem** (see [[Troubleshooting]]), **quick switches** (only the ones you pick in the tile's settings: mute, day / night look, do not disturb, Wi-Fi, Bluetooth, **Screen off** where the firmware has the screen-off key, a touch wakes it, and **Mobile data** on units with a SIM; those two need root, Shizuku or the unit's ADB, Mobile data opens the data settings otherwise), **second screen light** |

Plus real **Android widgets**, **app shortcuts** and app icons.

**Made for driving:**
- Tiles never call, text or re-route on one tap: a 3 s *Cancel* step comes first, in the standard tiles and the designed ones alike.
- Entry tiles (fuel log, Wi-Fi, Bluetooth, voice notes) wait until parked; every widget has a sensible minimum size.
- The add sheet marks what needs an adapter, the phone or internet, and what is already on a dashboard.
- Small buttons answer a finger slightly off target: every control reacts to a 76 dp area, the size car makers use, without anything moving on screen.

**Status of Now, drive history and the per-tank trip computer:** emulator-tested, new on 2026-10-10.

**Readable on a head unit:** small labels never go under 12 px (14 px in capitals), button text is dark on bright buttons and white on deep ones, and a tile title is never cut by the chip beside it.

## Car problems

One tile for everything wrong with the car, the car's own warnings (Peugeot, Citroën, DS, even without OBD) and the engine's fault codes:

- A **verdict** at the top answers "can I drive?": stop as soon as it's safe, drive but get it repaired soon, or nothing to report, with the count and whether the engine lamp is lit.
- Each problem has a **number** that glows on its part of **your car's picture**: a dead left brake bulb on the left rear lamp. Add rear and front views in [[My Car Picture]] (the rear lamps are found by themselves); without them, problems go on the view from above. Engine codes go to their system: exhaust, gearbox, brakes, airbags. With problems on two views, both show side by side.
- With a car pack that brings a 3D model, the car is **live in 3D**, turns to the most serious problem and lights it up; tap a problem to swing round to it.
- One list, each line saying where it comes from (the car, or an engine code explained by the AI). The car's "Engine fault, have it repaired" message is left out once the codes are read, as the codes say more.
- Small tiles show the verdict, the count and a mini car with the marks.
- **3D Car status** is the 3D car on its own tile: it turns to the most serious problem, chips switch between problems, a finger turns it while parked, and the verdict pill opens Car problems. Numbers match the Car problems tile. Without a 3D model it falls back to the car pictures. **Status:** emulator only, new on 2026-11-14.

**Status:** car-tested (C4 Picasso, a bulb out).

## Designs (60+)

Each tile can wear its own design, picked from the design shelf in the tile panel with live previews: flip clock, twin dials, shift lights, LCD, neon, fuel tank, car top view, radar, road sign, gauge bank, printout, traffic light, gear gate, odometer, warning lamp…

The **Cabins** family (navy & gold, sage, crimson carbon, graphite) adds *Lane view*, *Trend* (a live area chart), *Pulse*, *Contour*, and the *Tyre map* / *Car outline* signatures, which can show [your own car](My-Car-Picture).

Designs never make up a reading: with no data they show `--` instead of a needle at zero or a flat line, and designs keep the tile's buttons (*Scan*, *Erase*, *Connect*...). Decorative designs are listed as **Parked looks** for driving widgets. Designs follow the theme's palette and day / night mode. See [[Themes and Skins]].

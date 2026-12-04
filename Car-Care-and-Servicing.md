# Car care and servicing

## Car profile

The first setup asks for your car (make, model, year, fuel, gearbox, or *Later*). Settings → Car → **My car** (or tap the *My car* tile) holds the rest: name, engine, gearbox, tank size, fuel, usual consumption, fuel price, driver's side. The AI can fetch the specs (see [[AI Mechanic and Gemini]]). Thresholds below adapt to it.

## Registration document

The phone scans the car's **registration document** (French *carte grise*): Companion → **Tools** tab → scan it or pick a photo. The plate, first registration date, VIN, make, model and power are read **on the phone**, checked, then sent to the car; the photo never leaves the phone.

- **My car → Registration**: plate, first registration date and VIN, filled by the scan or typed.
- The **Crit'Air** sticker, in its colour, from the fuel and the Euro standard or the first registration date.
- **Roadworthiness test** (*contrôle technique*): the deadline printed on the document (*visite avant le*, field X.1) is read, else the first test four years after the first registration. My car shows it and Servicing reminds you before it.

**Status:** a real document photo read correctly on the emulator (2026-10-10); not yet tried on a phone in the car.

## Care tiles (spoken when it matters)

| Tile | What it does |
|---|---|
| **Particle filter** | Counts short trips that don't let a diesel DPF regenerate and suggests a longer drive; shows soot load if [advanced readings](Car-Data-%28OBD-and-CANbox%29#obd-elm327-adapter) found it. Asks you to set your car when none is set |
| **Engine warm-up** | Coolant progress and a rev limit while cold |
| **Battery** | Voltage while running and parked |
| **Eco driving** | Score, relaxed rev band, hard accelerations / brakings |
| **Break reminder** | 2 h timer |
| **Fuel to destination** | Fuel left on arrival from the route |
| **My car** | Your car with its key figures (and [your own picture](My-Car-Picture)) |

## Servicing planner

Settings → Car → **Servicing**. Type the mileage once; it then follows the kilometres driven: OBD or the CAN box, else the **GPS**, which also takes over when OBD drops out mid-drive. GPS reads slightly less than the odometer, so type the real figure now and then (at a service, for example). Items keep their order while the sheet is open, so typing a mileage never jumps to another item. Intervals come from the AI's plan for your car; reminders are spoken in the start-up briefing when an item is *soon* (1000 km / 30 days) or *due*. A photo of the service booklet can fill it from the companion: see [Ask about a photo](AI-Mechanic-and-Gemini#ask-about-a-photo-companion).

## LPG tank

For cars with a second, LPG tank, whose level the car's gauge doesn't know. Settings → Car → **LPG**: tank size, consumption, price per litre, and when the car runs on LPG: *Once warm* (from the switch temperature read over OBD, 40 °C by default, or after the first kilometre without an adapter), *Always*, or *When I switch it*.

- The **LPG tank** tile shows the level, litres left and distance to go, worked out from the kilometres driven on LPG, and always says what it counts: *On LPG*, petrol while warming up, *On petrol*, or LPG off. Tap that mark to count petrol until you tap it back or fill up.
- Tap **Full** after each fill (on the tile, a steering-wheel button or in Settings) and give the litres pumped: one fill is enough to set the consumption, and each later one corrects it from the last few fills. Your typed figure is only the starting point. The question waits on the tile until answered or skipped, even across a restart.
- With an OBD adapter it can count from the fuel the engine asks for, times a factor (LPG litres per petrol litre), so city and motorway driving count as they are; without one, or on engines that don't report it, the average is used.
- Says when the LPG runs low (Settings → Alerts → *Low LPG*); steering-wheel buttons for *LPG tank full* and *LPG or petrol*.

**Status:** emulator-tested, new on 2026-10-07.

## Fuel price paid

Each fill-up keeps the price paid that day: the pump's price where the feed below knows it, else the last price paid, flagged as a guess. Set the real one on the car's Fuel tile (parked) or in the Companion's month report; drive costs and the eco cards count at the last price paid, with the *My car* figure only until the first fill-up.

## Fuel prices (France, Germany, Spain)

The **Fuel prices** tile lists the cheapest stations within 15 km for your fuel (Settings → Driving → *Fuel stations nearest first* sorts them by distance; the cheapest keeps its green price). Tap one to navigate there. The feed follows the country you are in:

- **France:** the government's free open data, no key.
- **Germany:** paste a free [Tankerkönig](https://creativecommons.tankerkoenig.de/) key in Settings → Phone and screens → **Your API keys**; the tile then shows open stations around you, named, with the credit in its header. Without a key it says where to paste one.
- **Spain:** the government's free official feed, no key; stations show their brand.

**Status:** emulator-tested; thresholds are first guesses, tuned as the car gives feedback.

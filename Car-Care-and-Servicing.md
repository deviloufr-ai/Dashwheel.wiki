# Car care and servicing

## Car profile

Settings → Car (or tap the *My car* tile): name, engine, gearbox, tank size, fuel, usual consumption, fuel price, driver's side. The AI can fetch the specs (see [[AI Mechanic and Gemini]]). Thresholds below adapt to it.

## Care tiles (spoken when it matters)

| Tile | What it does |
|---|---|
| **Particle filter** | Counts short trips that don't let a diesel DPF regenerate and suggests a longer drive; shows soot load if [advanced readings](Car-Data-%28OBD-and-CANbox%29#obd-elm327-bluetooth) found it |
| **Engine warm-up** | Coolant progress and a rev limit while cold |
| **Battery** | Voltage while running and parked |
| **Eco driving** | Score, relaxed rev band, hard accelerations / brakings |
| **Break reminder** | 2 h timer |
| **Fuel to destination** | Fuel left on arrival from the route |
| **My car** | Your car with its key figures (and [your own picture](My-Car-Picture)) |

## Servicing planner

Settings → Car → **Servicing**. Type the mileage once; it then follows the kilometres driven (OBD or CAN box). Intervals come from the AI's plan for your car; reminders are spoken in the start-up briefing when an item is *soon* (1000 km / 30 days) or *due*.

## Fuel prices (France)

The **Fuel prices** tile lists the cheapest stations within 15 km for your fuel, from the government's free open data. Tap one to navigate there.

**Status:** emulator-tested; thresholds are first guesses, tuned as the car gives feedback.

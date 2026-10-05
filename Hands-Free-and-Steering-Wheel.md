# Hands-free and steering wheel

Tapping a head unit while driving is a hassle, so Dashwheel tries to do things by itself or from the wheel.

## Spoken

- **Alerts** (calls, doors, tyres, belt, radar, climate, engine faults, coolant, battery, servicing) can be spoken. Speech ducks under navigation guidance and waits while reversing.
- **Start-up briefing**: see [[AI Mechanic and Gemini]].
- **Messages** from the phone read aloud, with quick or voice replies.
- **Speed limit** said when you stay over it; **weather warnings** (orange, red) spoken.
- Turn instructions go ahead of other sentences; old ones are never said after a call or a reverse. *Quiet* stops the voice at once.

## Steering-wheel buttons

Settings → Driving → **Steering wheel buttons** opens a button map:

- While it's open, every press adds a button or lights a known one green; nothing runs.
- Place buttons (left / right of the wheel, behind it, beside the screen) and give each one an action: next / previous dashboard, Gemini Live, media, voice, mute, the second screen's next page…
- Buttons that send nothing to apps: add them by hand and *Listen for it*. Dashwheel listens on several layers (Android keys, the unit's key service, raw input and CAN with root) and keeps the best one.

**Status:** emulator-tested; some K706 buttons don't reach apps at all.

## Head-unit keys (QF, root)

Settings → Driving → *Head unit keys*: choose which app the unit's Maps / voice / custom keys open.

## Volume

- A wheel button set to **volume up / down** keeps going while held.
- **Volume follows speed**: a switch plus *Starts at*, *Most added* and *Loudest at*, in single volume steps (default 60 → 120 km/h, +2 steps).
- **Volume keys** handled by Dashwheel where the unit allows.
- **Quiet** button to mute spoken alerts for a while.

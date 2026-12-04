# Hands-free and steering wheel

Tapping a head unit while driving is a hassle, so Dashwheel tries to do things by itself or from the wheel.

## Spoken

- **Alerts** (calls, doors, tyres, belt, radar, climate, engine faults, coolant, battery, servicing) can be spoken. Speech ducks under navigation guidance and waits while reversing. Fault codes are said by name, not letter by letter.
- **One switch per event:** Settings → **Alerts** lists everything the car says or shows by itself in one grid, each event with *Say*, *Show* and *Try*.
- **Start-up briefing**: shorter, says a servicing appointment first, and no longer greets. See [[AI Mechanic and Gemini]].
- **Messages** from the phone read aloud, with quick or voice replies.
- **Speed limit** said once per limit, as "Over the limit, 80"; off until you turn it on. **Weather warnings** (orange, red) spoken.
- Turn instructions go ahead of other sentences; old ones are never said after a call or a reverse.
- **Quiet** (a quick switch in the menu button's quick panel, and on the wheel) stops the voice at once and keeps every unasked sentence quiet for the drive; the wheel's *Dismiss* also stops the voice.
- One voice language for everything; spoken lines use full words (kilometres, revs, kilometres an hour).

## Steering-wheel buttons

Settings → Driving → **Steering wheel buttons** opens a button map:

- While it's open, every press adds a button or lights a known one green; nothing runs.
- Place buttons (left / right of the wheel, behind it, beside the screen) and give each one an action: next / previous dashboard, Gemini Live, media, voice, mute, the second screen's next page, *LPG tank full*, *LPG or petrol*…
- **Peugeot, Citroën and DS with a Raise CAN box:** wheel buttons the unit gives the same key, like Voice and Phone or the two thumb wheels, are told apart, so each can do its own thing. A button learned before keeps its name, place and action.
- **The unit does nothing with it:** a CAN box button can be set so only Dashwheel acts on it (switch on the button's page; root on a QF unit). What you set in the unit's own steering wheel study stays as it was.
- The second screen's **next page** and **previous page** are actions too, and so are **Play** and **Pause** on their own (bind mute on to pause, mute off to play), stop the music or radio, screen off, brighter / dimmer screen, fast forward and rewind. Play/pause goes straight to the current player.
- **Keys beside the screen** (Home, Back, volume, screen light) land on the same map. On a K706 with root, *The unit does nothing with it* moves that key in the firmware's touch key file to a spare code, so only Dashwheel acts on it; switch it off or remove the button and the key gets its own job back. **Status:** tried on the unit (Vol− as Play/pause).
- **Mode 2:** the *Mode 1 / 2* button switches the whole wheel between two modes. Under *In mode 2* in the button map each button gets a second action (or launches an app); a button with none does its own thing.
- **Switch screen focus:** with a second screen, this wheel action sends the dashboard buttons (next, previous, up, down) to screen 1 or screen 2 and back. A small dot in the corner of the focused screen shows where they act; with one screen, the dot means mode 2 is on.
- **FYT units:** the map says when the firmware keeps the wheel keys to itself and takes them from there with one tap (*Take the wheel keys*, Settings → Head unit, acts at once and again at every start; keys lost to the firmware after a reboot or to its Bluetooth app are taken back within a second). The firmware only hands over the voice, call and music keys: volume and mute stay with it. **While CarPlay runs** the keys are left to it, and a button bound to play, pause, next or previous steers CarPlay through the firmware. Mute on and off show as two buttons, to bind pause and play. With root, a line of the unit's log can be tapped on the map to learn a button.
- The unit's phone and Bluetooth music app no longer comes up by itself: Dashwheel sends it back unless a call is on, you opened it, or you pressed a key left to the unit.
- Buttons that send nothing to apps: add them by hand and *Listen for it*. Dashwheel listens on several layers (Android keys, the unit's key service, raw input and CAN with root) and keeps the best one.

**Status:** emulator-tested. On the reference K706 + C4 Picasso (Raise CAN box set to Citroen Quatre 08-16), every button on the right spoke reaches the unit; on the left spoke only Voice and Phone do, and both become the same phone key. The cruise control and the ✦ ★ ⟳ buttons never leave the CAN box. If buttons are missing on your car, try another car model in the unit's CAN settings: see [[Supported Head Units]].

- **Back** from the wheel goes to the app in the tile you touched last, for two minutes: see [Apps on the Dashboard](Apps-on-the-Dashboard#waze-and-other-apps-inside-a-tile).
- Keys pass through Dashwheel's accessibility service only while something needs them (a button being learned, the second screen's page keys, an app in a tile, wheel buttons the unit's key service doesn't deliver). Before 2026-10-10 the K706 saw each key twice, and its **screen-off key** turned the screen straight back on; it works again. Since 2026-10-14 Home and the screen-off key also behave after you tapped inside an app in a tile, and Home no longer acts like a long press while the media keys turn the second screen's pages.

## Automation apps (Tasker and others)

Settings → Phone and screens → **Automation apps**. When it is on, Tasker, MacroDroid, Automate and the like can show a dashboard, start guidance, make Dashwheel speak, change the look or the skin, set the volume, open an app, run any steering-wheel action, start the parking timer or offer a shared dashboard. They can also react to the car: ignition on and off, reverse, the OBD adapter linking or dropping, and new fault codes. No event carries the car's position. Every command and event, with Tasker examples: [docs/automation.md](https://github.com/deviloufr-ai/Dashwheel/blob/main/docs/automation.md). **Status:** new on 2026-10-11.

## Home follows the drive

[Moments](Dashboards-and-Tiles#moments-home-follows-the-drive) change Home by itself as the drive goes on (engine on, guiding, long drive, parked, a fault), with nothing to tap.

## Head-unit keys (QF, root)

Settings → Driving → *Head unit keys*: choose which app the unit's Maps / voice / custom keys open.

## Volume

- A wheel button set to **volume up / down** keeps going while held, CAN box buttons included.
- **Volume follows speed**: a switch plus *Starts at*, *Most added* and *Loudest at*, in single volume steps (default 60 → 120 km/h, +2 steps).
- **Volume keys** handled by Dashwheel where the unit allows (Settings → Sound → *Volume control*).
- **Volume bar in Dashwheel's design** instead of the unit's grey one, as a pill, card, banner or side panel: Settings → Alerts → *Volume*. It shows when you turn the knob or use the wheel or voice, not when the volume follows the speed or when a voice starts speaking; tap or drag it to set the volume, muted shows in orange. Needs Magisk and takes over at the next start of the head unit. **Status:** car-tested on the K706 (GitHub edition only).

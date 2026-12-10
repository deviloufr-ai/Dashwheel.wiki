# Alerts and ROM pop-ups

QF head units cover the screen with their own pop-ups (calls, doors, parking radar, climate). Dashwheel can show its own instead, dressed in your theme.

## Alert kinds and styles

Settings → **Alerts**. One style per alert, each with a live **Try it**:

| Style | |
|---|---|
| **Pill** | A small bar at the top |
| **Card** | A card in a corner |
| **Banner** | A strip across the screen |
| **Side panel** | Full height on one side (the door alert draws the car from above with the open doors) |
| **Full screen** | A dimmed modal |

Kinds: **calls**, **doors**, **parking radar**, **climate**, **tyres**, **seat belt**, **volume**, **messages**, **Gemini**, and **Road** (Road watch's warnings from the phone's camera, experimental: see [Phone Link and Companion](Phone-Link-and-Companion#road-watch-experimental)). Each can be spoken too: Settings → **Alerts** lists every event in one grid, with *Say*, *Show* and *Try*. Alert colours come with a word, not colour alone.

**Lights left on:** a front door opening with the lights on and the engine off shows and says *The lights are still on*, once per door opening. A charging battery counts as the engine running; where the unit tells neither engine nor voltage, the ignition being on does. Hiding the tyre pop-ups also hides the TPMS app's own alarms and its full-screen *device error*; the app keeps reading the tyres.

**Doors opening:** in every design, a door, the tailgate or the bonnet opens and shuts on your car in the warning colour, from frames drawn from your 3D model. Without them, the bonnet lifts out of the car's picture on its hinge. The side panel and full screen show your car in 3D, turned to what is open, when the model has hinges but no frames. See [[My Car Picture]].

**Parking radar:** with the Card design, Settings → Alerts lets you pick where the card sits: Top, Left, Right or Bottom (on a vertical screen the bottom, under the camera picture, is the default). Out of reverse, the pop-up goes once nothing has come closer for 8 seconds, or at a tap on it or beside it, and comes back as soon as something gets closer or you reverse. Settings → Driving → Reverse view → *Car colour on the radar*: the theme's own, black, graphite, silver, white, red, blue, green, beige or dark brown, for the drawn car here and in the [[Reverse View]].

**Climate:** the A/C pop-up keeps its width as the temperature steps through 21°, 21.5°, 22°, in every design.

**Car warnings** (Peugeot, Citroën and DS): the car's own warnings, a broken bulb included, are asked for at ignition and every few minutes while driving. Serious ones and broken bulbs come up on the *Now* tile and are spoken when *Warnings and tips* is on; all of them are listed in the *Car status* tile.

**Made for driving:**
- Several alerts at once line up: the most important keeps its place, the others go under it or shrink to the pill, and a call's buttons stay clear.
- Calls use the panel or full screen only while ringing; a tap outside shrinks it to the pill, which has big Answer / Decline buttons set apart.
- Tyre and door alerts in a big design shrink to the pill after 8 s on the move; tap to bring them back. Parked, the door alert keeps the design you chose; door pop-ups stay a card while parked.
- Climate pop-ups never cover the map.
- Reversing hides alerts and holds the voice (checked again every 2 s).
- After CarPlay or Android Auto, alerts come back in your chosen design.

## Replacing the unit's pop-ups

| Pop-up | How | Needs |
|---|---|---|
| Call screen | Settings → Alerts → *Calls* | QF firmware |
| Doors | Settings → Alerts → *Doors* | Root or the one-time `WRITE_SECURE_SETTINGS` grant |
| Volume bar | Settings → Alerts → *Volume*: Dashwheel's pill, card, banner or side panel instead of the unit's grey bar | Magisk; takes over at the next start (GitHub edition) |
| Radar | Drawn over the reversing camera | Accessibility service; data needs the grant or root |
| Climate, seat belt | From the CAN box | Grant or root |

Calls still answer from the steering wheel; sound and microphone stay on the unit's hands-free.

**Status:** call, door and volume bar replacement car-tested on the K706; other kinds emulator-tested. See [[Root and PMPatch3]].

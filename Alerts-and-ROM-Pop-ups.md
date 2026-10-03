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

Kinds: **calls**, **doors**, **parking radar**, **climate**, **tyres**, **seat belt**, **messages**, **Gemini**. Calls use the panel or full screen only while ringing, then shrink to a bar. Alerts can be spoken.

## Replacing the unit's pop-ups

| Pop-up | How | Needs |
|---|---|---|
| Call screen | Settings → Phone → *Replace the unit's call screen* | QF firmware |
| Doors | Settings → Car → *Door alert* | Root or the one-time `WRITE_SECURE_SETTINGS` grant |
| Radar | Drawn over the reversing camera | Accessibility service; data needs the grant or root |
| Climate, seat belt | From the CAN box | Grant or root |

Calls still answer from the steering wheel; sound and microphone stay on the unit's hands-free.

**Status:** call and door replacement car-tested on the K706; other kinds emulator-tested. See [[Root and PMPatch3]].

# My car picture

> **Status: experimental**, emulator-tested.

Use **your own car** instead of the drawn one in the *Tyre map*, *Car outline*, *My car* and *Doors* tiles, the door alert, the parking radar and the [[Reverse View]].

## Ways to make it

| From | How |
|---|---|
| **3 photos on the phone** (recommended) | Companion → Car → *Make it from 3 photos*: side, front, back. Optional 4th: **from above**, drawn by the Gemini app from your photos (*Draw the view from above in Gemini*). Optional 5th: **doors open**, so open doors, tailgate and bonnet light up exactly. Then *Send to the car* |
| **Photos on a USB stick** | Settings → Car → Car picture → *3 photos* on the head unit |
| **A picture file** | *Pick a file*: a PNG with transparency, or a cut-out on a flat background |
| **A 3D model** | `tools/mycar/bake_car.py` renders a Blender model into a `.dwcar` pack (top, side, ¾ views, door / tailgate parts) |

Tip: cut the car out with the Gemini or Photos app first (flat background); Dashwheel keys the background out.

## Styles

**Photo**, **Tinted** (the theme's colour) or **Outline**. *Drawn* switches back to the built-in car.

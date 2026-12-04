# Reverse view

Settings → Driving → **Reverse view**. Dashwheel's own reversing screen on QF head units.

![Reverse view preview: distance and steering lines, radar around the car seen from above](images/reverse-view-preview.png)

*The **Try it** preview (made-up data): distance lines, steering lines and the rear radar around the car.*

- **Camera + radar**, **camera only** or **radar only**. With *Camera + radar* the radar sits in its own panel on the driver's side, camera beside it; on an upright screen the camera is on top and the radar under it.
- The reverse screen closes when the ignition goes off.
- **Distance lines** in colour and **steering lines** that bend with the wheel (from the CAN box's steering angle), as far as your car's wheel really turns, also when the car app's own moving lines are off. Adjust has a *Steering lines* setting to bend them more or less.
- **Radar** from the parking sensors (closest distance, distance rings, glowing sensors), drawn around [your car seen from above](My-Car-Picture). It says *Something in front* when the nearest obstacle is in front.
- **Radar look:** with the ground the camera filmed, plain, or like the parking radar pop-up. **Car colour on the radar:** the theme's own, black, graphite, silver, white, red, blue, green, beige or dark brown, also used by the parking radar pop-up.
- **Ground memory:** a 180° map of the ground behind the bumper, built from the camera as you reverse.
- **Adjust:** calibrate the lines on the real picture (ground projection, lens bend). **Try it** previews it parked.

## Camera picture

| Choice | What happens | Needs |
|---|---|---|
| **Car app** | Dashwheel's lines and radar over the unit's own camera screen | Accessibility service |
| **Dashwheel** | Dashwheel takes the camera over: own picture, no stock lines. The picture is turned the way the car app turns it; Adjust has *Mirror picture* if it still looks wrong | Root shell, camera permission |

With **Dashwheel**, the camera opens as soon as the car app lets go of it (about 0.3 to 0.6 s sooner since 2026-11-13). A picture that stays black for 3 s is given up for the car app's. A car app slow to let go of the camera (5 s seen on a K706) no longer ends the reverse. On units where Dashwheel can't hand the camera back (FYT, Topway and others), a failed try turns *Dashwheel* off, so the next reverse shows the car's own picture instead of a black screen.

On units with a **front camera**, the takeover no longer flashes the front camera and gives up, and the car app's *Front Camera* shows in the app list again.

**On the second screen:** in reverse gear the [second screen](Second-Screen-%28Raspberry-Pi%29-%E2%80%90-experimental) switches to the rear view by itself and back to its page after. Settings → Driving → Reverse view → *Second screen*: Off, Camera, Radar, or Camera and radar. The camera there comes from Dashwheel's own picture; a second screen that draws its own pages (the Pi's map) gets the head unit's picture while in reverse, then goes back to its map. **Status:** not car-tested yet.

**Radar over the picture:** with the Camera view chosen, Settings → Reverse view has *Radar over the picture*: the sensor arcs are drawn over the full-screen picture while a sensor sees something: along the bottom, on the right, or bottom right, on a dark backing. With the car app's picture on QF units, Dashwheel's radar card no longer doubles the radar that picture already has. Out of reverse, the radar only pops up on cars with front or side sensors.

**From above:** the half circle behind the bumper is the live camera picture, each frame kept whole in the car's own frame; the remembered ground only shows beside the car, dimmer.

**Back to the car's camera:** Settings → Reverse view → *Car's own camera* puts back the car's picture, its lines and no reverse view, in one tap. The voice's quiet while reversing is a switch (on by default); what it had to say comes after.

If the takeover fails, the unit's camera is restarted and a chip says so. Which camera opens, and a learned reverse signal for cars whose CAN box doesn't report it, are set in [Car signals](Car-Data-%28OBD-and-CANbox%29#car-signals-teach-dashwheel-your-car).

## In the car

![Reverse view in a Citroën C4 Picasso: radar panel with the car from above on the left, camera picture with lines on the right](images/reverse-view-in-car.jpg)

*On the K706 in the C4 Picasso, Camera + radar layout (French UI). Left: the rear radar around [your own car](My-Car-Picture), with the ground behind the bumper and distance rings at 0.5, 1.5 and 3 m. Right: Dashwheel's own camera picture with distance and steering lines, and a note that the tailgate won't open fully here.*

**Status:** car-tested on the K706 (AHD 1080p camera, RZC Peugeot CAN box, rear sensors): takeover works in the car. Ground map and calibration lens: emulator only.

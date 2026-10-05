# Reverse view

Settings → Car → **Reverse view**. Dashwheel's own reversing screen on QF head units.

- **Camera + radar**, **camera only** or **radar only**. With *Camera + radar* the radar sits in its own panel on the driver's side, camera beside it.
- **Distance lines** in colour and **steering lines** that bend with the wheel (from the CAN box's steering angle).
- **Radar** from the rear parking sensors (closest distance, distance rings, glowing sensors), drawn around [your car seen from above](My-Car-Picture).
- **Ground memory:** a 180° map of the ground behind the bumper, built from the camera as you reverse.
- **Adjust:** calibrate the lines on the real picture (ground projection, lens bend). **Try it** previews it parked.

## Camera picture

| Choice | What happens | Needs |
|---|---|---|
| **Car app** | Dashwheel's lines and radar over the unit's own camera screen | Accessibility service |
| **Dashwheel** | Dashwheel takes the camera over: own picture, no stock lines | Root shell, camera permission |

If the takeover fails, the unit's camera is restarted and a chip says so. Which camera opens, and a learned reverse signal for cars whose CAN box doesn't report it, are set in [Car signals](Car-Data-%28OBD-and-CANbox%29#car-signals-teach-dashwheel-your-car).

**Status:** car-tested on the K706 (AHD 1080p camera, RZC Peugeot CAN box, rear sensors): takeover works in the car. Ground map and calibration lens: emulator only.

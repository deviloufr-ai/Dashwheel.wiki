# Navigation and directions

![Road trip](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/04_road_trip.jpg)

## Built-in map (free, no account)

The **Map** tile: MapLibre with OpenStreetMap-based vector tiles, 3D buildings, search (Nominatim) and routes (Valhalla) with ETA. Your **places** (home, work…) are one tap away.

**Turn-by-turn on the 3D map itself:** **Start** now guides you on the dashboard's own map, no Google Maps needed: spoken instructions, rerouting when you leave the route, and the next turn in the map banner, the Directions tile, the Canvas card and the second screen's cluster. The small *open in* button next to Start still hands the route to Google Maps or Waze.

- **One guidance at a time:** sending a destination to Maps or Waze ends the 3D map's guidance. A tap on its directions offers to stop it, and a steering-wheel button can learn *Stop the guidance*. Guidance left running is dropped after the car was off for 2 hours.
- If the map can't guide a route, Start hands it to your navigation app.

**Status:** not yet driven in the car (a crash on Start was fixed on 2026-10-04).

## Directions tile

While Google Maps or Waze navigates (or the built-in map guides), Dashwheel reads its navigation notification and shows the **next turn, distance and ETA** as a tile, or as a banner over the map. Needs Notification access. Also feeds the Canvas journey strip and the [second screen](Second-Screen-%28Raspberry-Pi%29-%E2%80%90-experimental)'s Directions page.

- **Waze:** its notification carries no turn, so Dashwheel reads Waze's guidance banner through its accessibility service, only while Waze runs (GitHub edition). The tile names Waze while it runs, even before a turn can be read. **Status:** Google Maps' turns show in the car; Waze's did not yet on the K706 (2026-10-10), the unit log now records what is read to find out why.
- The tile's button opens the navigation app running now, else the one set for the unit's NAVI key, not always Google Maps.

## Google Maps on the dashboard

| Way | Needs |
|---|---|
| **Maps window** tile / Maps dock layouts (map on the left or right, dashboard beside) | Root shell |
| **Google Maps inside** a tile | Root + PMPatch3 |
| **Under the Canvas dashboard** | Root + PMPatch3 |
| On the **second screen** | Root shell + Raspberry Pi |

See [[Apps on the Dashboard]] and [[Root and PMPatch3]].

## Road widgets

**Speed limit**, **speed cameras** (warnings off by default), **home and work** drive times, **commute**, **parking timer**: see [[Widgets and Designs]].

## Destination from the phone

Share a place or address from the phone (Companion) and the car starts navigating to it.

## Position

- **The phone's GPS** can stand in for the unit's, in Maps, Waze and every tile: see [[Phone Link and Companion]].
- A parked car no longer shows 1 or 2 km/h from GPS drift: below 3 km/h the GPS speed reads 0.

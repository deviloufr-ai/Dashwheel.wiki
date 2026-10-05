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

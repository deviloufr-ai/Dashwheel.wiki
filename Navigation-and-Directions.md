# Navigation and directions

![Road trip](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/04_road_trip.jpg)

## Built-in map (free, no account)

The **Map** tile: MapLibre with OpenStreetMap-based vector tiles, 3D buildings, search (Nominatim) and routes (Valhalla) with ETA. **Start** hands turn-by-turn to Google Maps or Waze. Your **places** (home, work…) are one tap away.

## Directions tile

While Google Maps or Waze navigates, Dashwheel reads its navigation notification and shows the **next turn, distance and ETA** as a tile, or as a banner over the map. Needs Notification access. Also feeds the Canvas journey strip and the [second screen](Second-Screen-%28Raspberry-Pi%29)'s Directions page.

## Google Maps on the dashboard

| Way | Needs |
|---|---|
| **Maps window** tile / Maps dock layouts (map on the left or right, dashboard beside) | Root shell |
| **Google Maps inside** a tile | Root + PMPatch3 |
| **Under the Canvas dashboard** | Root + PMPatch3 |
| On the **second screen** | Root shell + Raspberry Pi |

See [[Apps on the Dashboard]] and [[Root and PMPatch3]].

## Destination from the phone

Share a place or address from the phone (Companion) and the car starts navigating to it.

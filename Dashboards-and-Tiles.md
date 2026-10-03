# Dashboards and tiles

![Arranged your way](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/07_customise.jpg)

## Seven dashboards in a cross

```
              [ up 2 ]
              [ up 1 ]
 [ left ]    [ HOME ]    [ right ]
              [ down 1 ]
              [ down 2 ]
```

Three dashboards side by side; the middle one also swipes up to two more and down to two more. Each is a free **12 × 7 grid** (**7 × 12** on an upright screen). Dashboards can be named and moved to another spot in the cross. **Status: daily use.**

## Arranging

- **⋮ → Edit dashboards** turns arranging on. Drag a tile to move it (other tiles move out of the way or swap); drag its **corner bracket** to resize (a `w×h` pill shows the size).
- Tap a tile while arranging to open the **tile panel** (on the driver's side): the design shelf with live previews, text size, a mini cross to move the tile to another dashboard, and *Remove*.
- **Add** opens the add sheet: widgets (each previewed live), apps, shortcuts, launch bars, Android widgets, and app windows (see [[Apps on the Dashboard]]).
- **30 steps of undo**. Layouts are saved as JSON and survive restarts.
- **Drive lock:** arranging, settings and pickers wait until the car has stopped.

## Tour of the basics

After the first setup, six tips over your own dashboard light up the real buttons: changing dashboard, moving and resizing tiles, adding things, the look, the OBD adapter, the steering-wheel buttons. Replay: Settings → About → *Tour of the basics*.

## Templates

**⋮ → Templates**: *Daily*, *Road trip* and *Car health* fill all seven dashboards at once, laid out for your screen with the main tiles on the driver's side.

## Canvas and tabs

The **Canvas** theme puts a full-bleed map behind glass tiles, with a journey strip at the top (next turn, ETA, rain, break, sunset, fuel on arrival) and a side **rail**:

- **Under the dashboard** (Settings → Look): the built-in map, or **Google Maps / Waze** (needs PMPatch3, see [[Root and PMPatch3]]).
- **Tabs:** one dashboard at a time, picked from the rail instead of swiping. Touches between tiles reach the map.
- The **dashboard bar** (rail, or the *Dashboard bar* widget in other themes) holds your dashboards and apps; add or rename dashboards from it.
- **Auto-switch:** a dashboard can open by itself when parked, when driving, or on a new engine fault.

**Status:** emulator-tested; first car report fixed rail taps.

## Upright screens

Settings → Look → **Screen**: Auto / Horizontal / Vertical. Auto reads the display's real shape. Upright screens get their own 7 × 12 layouts, and the Maps dock sits on top or at the bottom. **Status: emulator only.**

## Split screen

While Dashwheel shares the screen with another app, pages switch to a stacked, scrolling layout.

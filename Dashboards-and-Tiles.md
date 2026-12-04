# Dashboards and tiles

![Arranged your way](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/07_customise.jpg)

## Your dashboards, in a cross

```
              [ up 2 ]
              [ up 1 ]
 [ left ]    [ HOME ]    [ right ]
              [ down 1 ]
              [ down 2 ]
```

New installs start with **three dashboards in a row**: Home and the two beside it. The ones above and below are filled only when you ask, up to seven in all. Swiping only goes through the dashboards you have; a sideways swipe off the home row shows the way back instead of jumping. Each is a free **12 × 7 grid** (**7 × 12** on an upright screen). **Status: daily use.**

- The bar always shows **which dashboard you are on**; tap it to see them all.
- **All at once:** the *Dashboards* button in edit mode (or the bar's position) shows every dashboard in its place in the cross, as a small picture of its tiles. Tap one to go to it, **+** on a free spot adds an empty one there, the red **−** removes one at once and *Undo* brings it back with its tiles and name. While the car moves it only switches dashboards.
- **New dashboard** (edit bar): pick its name and spot; it comes on screen.
- While arranging, **tap a dashboard's name** to rename, move or remove it. *Remove dashboard…* asks whether to **empty it** or **take it out of the swipes** with its tiles; *Undo* brings them back.

**Status of the overview and the three-in-a-row start:** emulator-tested, new on 2026-10-08.

## Arranging

- **⋮ → Edit dashboards**, or **hold an empty spot**, turns arranging on. Drag a tile to move it (other tiles move out of the way or swap); drag its **corner bracket** to resize (a `w×h` pill shows the size).
- **A finer grid:** dashboards are 36 × 21 cells (21 × 36 upright) instead of 12 × 7, so a tile goes exactly where it belongs. The old cell lines stay while arranging, the finer ones faint between them. Saved dashboards, templates and older share codes are scaled up by themselves; nothing moves.
- Tap a tile while arranging to open the **tile panel** (on the driver's side, 460 dp wide): the design shelf with two big named previews to a row, text size, and *Remove* on its own full-width line. On a low, wide screen the title and tabs share one line and the shelf scrolls as one. Tiles that have settings of their own open them from the panel too: the LPG tank, servicing, places, the car's specs, the car picture, the AI mechanic, speed correction, the phone, and whether the car speaks speed cameras, speed limits and weather warnings.
- **Layer tab** on the tile panel:
  - **Over other tiles** lifts a tile out of the grid: drag it onto the map or any tile; it never pushes one aside. *To the front* / *To the back* order two that overlap. Off, it goes back into the grid.
  - **Opacity** 20 to 100 %, so a speed readout over the map shows the road through it.
  - **Border** of 1 to 8 dp in the accent, the text colour or a fixed colour; it follows what the widget draws (a ring around a round music tile).
  - **No background**: the tile drops its card and panel, only its words and dials show.
  - Arrows move the tile one cell at a time, width and height steppers size it. The layer travels with a shared dashboard.
  - **Status:** emulator only, new on 2026-11-03 (No background 2026-11-16).
- **Add** (the tinted **+** pill in the edit bar) opens the add sheet with two lists, **Widgets** (each previewed live) and **Apps**; each app offers *Icon* or *In a tile* (see [[Apps on the Dashboard]]). It marks what needs an adapter, the phone or internet, and what is already on a dashboard. On a full dashboard it says so and offers the nearest one with room; a widget takes the largest size that fits.
- **No adapter, no dead car tiles:** car tiles are offered when an adapter is first chosen.
- **Tile titles stay whole:** the chip beside a title goes under it, or makes way when the tile has no line to spare.
- **30 steps of undo**, Android widgets included. Layouts are saved as JSON and survive restarts.
- **Upright units with firmware bars** (a shortcut bar on top, a climate bar at the bottom): menus stay inside the dashboard, above those bars; the first menu measures where the screen really puts it.
- **Drive lock:** arranging, settings and pickers wait until the car has stopped.

## Share a dashboard

**Share** in the edit bar turns the dashboard on screen into a short code: a **QR code** to scan, **text** to post anywhere, or a **file** on a USB stick. Its look (skin, day and night, bar) can go with it.

- The same sheet takes a shared dashboard: type or paste its code, open its file, or scan its QR code with the **Dashwheel Companion** app, which sends it to the car.
- You see it before it replaces the dashboard on screen, and *Undo* brings yours back.
- Apps that aren't on your unit are pointed out. Android widgets and anything personal never go into a code.

**Describe a dashboard** in the same sheet builds one from your words with the AI: see [AI Mechanic and Gemini](AI-Mechanic-and-Gemini#describe-a-dashboard).

**Status:** new on 2026-10-11.

## Tour of the basics

After the first setup, six tips over your own dashboard light up the real buttons: changing dashboard, moving and resizing tiles, adding things, the look, the OBD adapter, the steering-wheel buttons. Replay: Settings → Dashwheel → About → *Tour of the basics*.

## Templates

**⋮ → Templates** opens a full-screen showroom. Each set is shown on **your own screen with its real tiles**: Home in the middle, the dashboards beside it turned away on either side.

- **Swipe**, use the arrows or tap a card to try another set: *Daily* (map, Home and Work, music), *Road trip*, *Car health*, *Calm* (the map and your speed, nothing else).
- **How far it reaches:** *Home*, *Home and beside it*, or *All seven*. A set only changes the dashboards it has (Calm leaves the ones above and below alone).
- **Use** puts it on at once, laid out for your screen with the main tiles on the driver's side. No "replace?" question: **Undo** stays on the dashboard for 15 seconds instead.
- An empty dashboard's own *Fill* offers the same showroom for that dashboard alone.

**Status:** emulator-tested, new on 2026-10-11.

## Moments: Home follows the drive

Home can change by itself to fit the moment of the drive; the dashboards beside it stay as they are. **Off until you turn it on**: Settings → Dashboard → **Moments** (or the *Moments* button in Templates), *Switch by itself*.

| Moment | Starts | Ends | Home shows |
|---|---|---|---|
| **Engine on** | When the engine starts | When the car sets off (10 min at most) | Fuel, weather, the day ahead, Home and Work |
| **Guiding** | When Maps, Waze or the built-in map guides | When the route ends | The map and the next turn up front, music |
| **Long drive** (off by default) | After an hour at the wheel, short stops included | When you park | Range, fuel stops and a break |
| **Parked** | After a drive, 2 min stopped | When the car sets off | Car health and messages |
| **Something is wrong** | When a new fault code shows, at any time | After 5 min, or the Home key | The fault code and the engine readings |

- A fault comes first, then the route, then the rest. A moment beginning brings Home on screen.
- **Never under your finger:** a moment waits 8 s after you last touched the screen, and while a menu, a sheet or arranging is open.
- **Back to your own Home:** the small chip in Home's corner, or the Home key while on Home; it stays yours until the next moment.
- Each moment has its own switch. *Change what it shows* gives it a copy of one of your dashboards (apps in windows and system widgets stay where they are), or its own Home back.
- Moments leave Home alone while an app runs in a window or inside a tile there (Waze in a tile, say): moving it would stop the app.

**Status:** emulator-tested with the demo drive, new on 2026-10-11.

## Canvas and tabs

The **Canvas** theme puts a full-bleed map behind glass tiles, with a journey strip at the top (next turn, ETA, rain, break, sunset, fuel on arrival):

- **Under the dashboard** (Settings → Display and look, with Canvas): the built-in map, or **Google Maps / Waze** (needs PMPatch3, see [[Root and PMPatch3]]).
- **Side rail** and **tabs** are choices in Settings → Dashboard, for every look: *Side rail instead of the bottom bar* puts the bar's buttons down the driver's side, *Tabs instead of swiping* picks one dashboard at a time from the rail. Tabs show by themselves when a map app is under the dashboards; touches between tiles reach the map.
- The **dashboard bar** (rail, or the *Dashboard bar* widget in other themes) holds your dashboards and apps; add or rename dashboards from it.
- **Auto-switch:** a dashboard can open by itself when parked, when driving, when navigation starts, when the fuel gets low, or on a new engine fault. *Parked* comes up only after a drive, once the car has stood still for a while; the launcher always starts on Home.

The built-in map under the dashboard redraws 10 times a second instead of 30 while the car stands still, and goes back to full pace as soon as it drives off.

**Status:** emulator-tested; first car report fixed rail taps.

## Upright screens

Settings → Head unit → **Screen**: Auto / Horizontal / Vertical. Auto reads the display's real shape. Upright screens get their own 7 × 12 layouts, and the Maps dock sits on top or at the bottom. Each screen direction keeps one arrangement: moving Google Maps left or right no longer makes a second copy of your dashboards. **Status: emulator only.**

## The bar

The same bar sits under every look: **Apps**, **Layout**, the clock, the dashboard you are on, **OBD** (a tap while the adapter is connected opens the Car problems and Car data tiles) and the **⋮** menu, with labels on wide screens. *Layout* holds Google Maps left or right, or another app beside the dashboards. The menu button opens a **quick panel**: brightness and volume sliders, your quick switches (the same list as the Quick switches tile, Quiet among them), *Edit dashboards*, *Templates* and *Settings*. Settings opens on **For you**: your car, how the adapter, phone, updates and servicing stand, what needs you, and your quick switches, with the groups down the left. Tapping **Apps** again closes the app drawer. A **long press beside the bar's buttons** opens the bar's own settings: auto-hide, what it shows, its size, side rail and tabs. **Bar size** is Normal, Large or Larger, for every look (also in Settings → Dashboard → *Bottom bar*).

- The bar's readouts sit centred by default. **Space** (a fixed gap about an icon wide) and **Stretch** (a gap that takes all the room left, pushing what is before it to the left edge and what is after it to the right) lay them out; add either as often as you like. What does not fit is left out whole, from the end.
- **Back and Recent apps** (Settings → Display and look → *Bottom bar*, off by default): Back at the left end of the bar, Recent apps at the right, in every look. Back steps back inside an app in a tile, else it is the system Back. Both need the accessibility service. **Status:** new on 2026-11-11.
- After a swipe, the dashboard's **name card** moves clear of a docked Maps window instead of showing under it. Settings → Dashboard → *Dashboard's name* off takes away the bar's chip and the name card.
- The **Wi-Fi** readout shows its strength in the icon itself: the dot and arcs light up from the dot out.

## Split screen

While Dashwheel shares the screen with another app, pages switch to a stacked, scrolling layout.

- **Units that keep their home screen as a floating window** (older QF firmware): the Map key and the other "open beside the dashboard" taps open the app in a floating window instead of a split, and a dashboard found shrunk to part of the screen grows back by itself (root, Shizuku or the unit's ADB). A split the unit left stuck under the dashboard, or with an empty other half, is left by itself.
- The **Google Maps left / right** (upright: top / bottom) layouts are only offered where the unit can show an app in a window. If the docked Maps still opens full screen twice, Dashwheel goes back to Dashboards only, with a short notice.

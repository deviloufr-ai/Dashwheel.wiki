# Apps on the dashboard

Besides app icons (a tap opens the app full screen, even on units whose freeform windows would bring it back in its last small window), another app can live on a dashboard in three ways: **Add → Apps**, pick the app, then *In a tile* (in a window or inside the tile, whichever your unit allows) or *Side by side*. Only the ones your unit allows are offered. For the full root / no-root picture see [[Root and PMPatch3]].

| | **In a window** | **Inside the tile** | **Side by side** |
|---|---|---|---|
| What you get | The app in a floating window laid over the tile | The app drawn inside the tile, like a widget, and touched there | Two apps in system split screen |
| Swiping to another page | The window moves to a hidden display and keeps running | The app keeps running out of sight (music, guidance carry on) | – |
| Same app on several pages | – | Yes: runs once, shows on the page on screen | – |
| Tile zoom | No | Yes | Yes |
| Needs | Root shell, firmware freeform windows | Root + **PMPatch3**, a reboot after installing it | Accessibility service |

**Rules for all:** Android runs one copy of each app, so an app can't be in a window and inside a tile at once (the tile wins). Opening the app from the app drawer takes it out of its tile until you come back. *Google Maps inside* is the inside-the-tile mode with Maps built in; the *Maps window* widget and the Maps dock layouts are *In a window* for Maps.

**Apps that block screen capture** (streaming video with DRM, banking) show black inside a tile.

**Text and icon size of a window tile:** a window tile (Waze, YouTube Music…) has its own *Text and icon size* stepper in its tile panel. At any size but 100 % the app runs inside the tile, drawn at that size (Waze bigger); back at 100 % it floats as a window again. Needs PMPatch3; the page's own text size leaves floating windows alone.

**Typing in an app inside a tile** (an address in the map's search box) works without opening the app full screen. A tap on a text field such as Waze's *Where to?* opens it and its keyboard at once, and the app you touch always gets the keyboard. The head unit sometimes reports one press twice; the app in the tile only ever gets it once. While its keyboard is up the app keeps the focus, so a tap on a suggestion under Waze's search field is no longer lost.

**An app on no tile stops drawing** (checked every 5 s), which saves the unit's processor, unless it plays or buffers, is a navigation app, or the second screen copies it. After a wake-up, Waze on its tile is closed and reopened once, not twice.

**Music apps in a tile come to their player** when a new song starts (YouTube Music's player, Spotify's *Now playing*; with YouTube Music in Video mode the clip shows in the tile). The app is left alone when the tile was touched in the last 30 s, when the same song plays again after a pause, or for a window tile while another app covers the dashboard. On units that open every screen on the main screen first (the K706), an app inside a tile stays where it is, so the player no longer flashes over the dashboard at each song.

**After an app in a tile, the unit's keys still work:** Home and the screen-off key act normally after you tapped inside YouTube Music or Waze.

**All apps** has an icon size button: normal, large or larger, remembered.

## Waze (and other apps) inside a tile

- **With root, every screen stays in the tile:** Dashwheel starts a small helper that owns the tile displays as the system user, and Android then lets the app open its own screens there. Waze's trip overview, search, voice prompt, reports, place cards and permission requests open inside the tile straight away instead of flashing full screen. The helper exits with Dashwheel; if it dies, the tiles start over on displays of their own.
- **Without root:** a screen that jumps out full screen on the main display is put back into its tile the instant it shows. One that keeps jumping out is left full screen until it closes, so the two never fight.
- **Android 11 to 15** (Joying A13 and other newer units): the helper finds the right system call for the Android version and asks for a trusted display, which Android 12 and later require, so the app's own screens stay in the tile there too. On Android 12 and later Dashwheel also reads the system's window list the new way: before, a tile took its app for not running and fought it, which lagged Google Maps and squashed tiles. **Status:** new on 2026-10-15, not yet confirmed on such a unit.
- **Waze's search keyboard** works: tapping *Où va-t-on ?* puts the search back on its tile, where the keyboard comes up.
- **Back goes to the tile's app:** the steering wheel's Back, or the unit's own Back key, goes to the app in the tile you touched last (for two minutes after that touch), closing Waze's search or route choices instead of acting on the dashboard. Touch the dashboard outside a tile and Back is the dashboard's again.
- Waze needs the **microphone** permission granted once for its voice prompt to listen from inside the tile.
- *Open Waze* on the route tile shows the dashboard with Waze's tile instead of pulling Waze out of it.
- On QF units the stock launcher no longer jumps in front after Waze closes one of its screens.
- **Restart Waze after waking** (Settings → Driving, off by default): waking from sleep, Waze came back before location and mobile data and stayed on *turn on your location* or offline maps. After the delay you set (20 s by default, 5 to 120 s) and once location and internet are back, Waze is closed and opened again, on its tile if it runs in one. Needs root or the unit's ADB.

**Status:** the root helper was proven on the K706 on 2026-10-10; the rest is new on 2026-10-10 and not yet confirmed in the car.

## Status

- In a window, Maps dock: **daily use** on the K706.
- Inside the tile (Maps, YouTube Music): **car-tested**; a watch repairs a tile that turns black after the app went full screen.
- Side by side: **car-tested**. The K706 ignores the divider's double-tap swap, so Dashwheel's swap button recreates the split reversed.

## System app install

Settings → Head unit → Unit tools → *System app* copies Dashwheel into `/system/priv-app` (Magisk module or the unit's root ADB). Useful for binding Android widgets without prompts and some overlay windows. Optional.

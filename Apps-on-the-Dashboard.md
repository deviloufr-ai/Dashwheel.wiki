# Apps on the dashboard

Besides app icons (a tap opens the app full screen), another app can live on a dashboard in three ways, all under **Add → Windows**. Only the ones your unit allows are offered. For the full root / no-root picture see [[Root and PMPatch3]].

| | **In a window** | **Inside the tile** | **Side by side** |
|---|---|---|---|
| What you get | The app in a floating window laid over the tile | The app drawn inside the tile, like a widget, and touched there | Two apps in system split screen |
| Swiping to another page | The window moves to a hidden display and keeps running | The app keeps running out of sight (music, guidance carry on) | – |
| Same app on several pages | – | Yes: runs once, shows on the page on screen | – |
| Tile zoom | No | Yes | Yes |
| Needs | Root shell, firmware freeform windows | Root + **PMPatch3**, a reboot after installing it | Accessibility service |

**Rules for all:** Android runs one copy of each app, so an app can't be in a window and inside a tile at once (the tile wins). Opening the app from the app drawer takes it out of its tile until you come back. *Google Maps inside* is the inside-the-tile mode with Maps built in; the *Maps window* widget and the Maps dock layouts are *In a window* for Maps.

**Apps that block screen capture** (streaming video with DRM, banking) show black inside a tile.

## Status

- In a window, Maps dock: **daily use** on the K706.
- Inside the tile (Maps, YouTube Music): **car-tested**; a watch repairs a tile that turns black after the app went full screen.
- Side by side: **car-tested**. The K706 ignores the divider's double-tap swap, so Dashwheel's swap button recreates the split reversed.

## System app install

Settings → Advanced → *System app* copies Dashwheel into `/system/priv-app` (Magisk module or the unit's root ADB). Useful for binding Android widgets without prompts and some overlay windows. Optional.

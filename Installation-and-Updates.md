# Installation and updates

## Two editions

| Edition | Where | What it has |
|---|---|---|
| **GitHub edition** (`com.openauto.dash`) | [Releases](https://github.com/deviloufr-ai/Dashwheel/releases/latest) | Everything, including the root, internal ADB and PMPatch3 features, and the in-app updater |
| **Google Play edition** (`com.dashwheel.app`) | Google Play | The same launcher without root, the unit's ADB or PMPatch3: no system-app install, no boot logo, no firmware volume bar, no window tiles or Google Maps inside a tile, no CAN sniffer. Updates come from Play; a plain-words notice comes before the accessibility and notification access pages |

The two have different package names, so they can sit side by side. The companion has the same two editions (`com.dashwheel.companion` on Play). Both apps target Android 16 and still run on head units with Android 9 (since 2026-10-18). See [[Root and PMPatch3]] for what each feature needs.

## What to download

Every [release](https://github.com/deviloufr-ai/Dashwheel/releases/latest) carries two APKs:

| File | Install on |
|---|---|
| `Dashwheel-<version>.apk` | The head unit (Android 9+) |
| `dashwheel-companion.apk` | Your phone (optional: [[Phone Link and Companion]], [[My Car Picture]], [[Second Screen (Raspberry Pi) ‐ experimental]] pairing) |

Dashwheel is free. If you keep it, consider **[a coffee on Ko-fi](https://ko-fi.com/deviloufr)** ☕ (the Play edition offers a coffee, a lunch or a dinner through Google Play instead).

Copy the APK to a USB stick or download it in the unit's browser, open it, and allow *install unknown apps* when Android asks.

> **First install over an old build:** if Android says *App not installed*, the old copy was signed with a different key. Uninstall it once, then install. Later updates install over each other.

## First start

1. Choose Dashwheel as the **Home app** (the unit's settings, or the prompt Android shows when you press Home). From then on it comes in front by itself at every start, even on units whose firmware opens its own launcher first (with *Display over other apps* allowed, or through root or the unit's ADB). On QF units it also becomes the unit's own launcher choice, so the stock launcher no longer flashes up at start-up. On units that start their own launcher at boot (NWD and others), Dashwheel no longer brings it back over the dashboard a few seconds after starting.
2. The **setup** asks for your car (make, model, year, fuel, gearbox, or *Later*), then walks through the permissions: location, Bluetooth (OBD), notification access (media, directions, notifications), and a *Split screen and buttons* row for the accessibility service (split screen, keys, typing from the phone). Its notice says exactly what Dashwheel sees (which apps are open and where, the buttons you press, the field you type in) and that nothing is stored, sent or shared; *Agree* turns it on, *Not now* leaves everything off. On **Android 13 and later** the Accessibility and Notification access switches are greyed out for a sideloaded app: Dashwheel unlocks them by itself with root or ADB, else it explains how (tap Dashwheel once, then App info, ⋮, *Allow restricted settings*). It mentions the phone with a *Pair* button, and comes back after a drive interrupted it. No adapter? *I don't have one* ends the reminder.
3. Pick a **template** in the showroom: *Daily*, *Road trip*, *Car health* or *Calm*, shown on your own screen; Undo if you change your mind. See [[Dashboards and Tiles]].
4. A short **tour** (6 tips) runs over your own dashboard: changing dashboard, moving and resizing tiles, adding things, changing the look, the OBD adapter and the steering-wheel buttons. Each tip lights up the real button or tile; tips are read aloud and every card has *Skip*. Parked only. *Not now* is not forever. Watch it again from **Settings → Dashwheel → About → Tour of the basics**.

## Optional extras

- **OBD adapter:** pair an ELM327 Bluetooth adapter in Android's Bluetooth settings, or plug in a USB OBD cable, then pick it in Settings → Car data → OBD adapter. See [[Car Data (OBD and CANbox)]].
- **AI mechanic:** a free Google Gemini key in **Settings → Car data → AI mechanic** or **Settings → Phone and screens → Your API keys**. See [[AI Mechanic and Gemini]].
- **Root / PMPatch3:** see [[Root and PMPatch3]] for what they unlock.
- **Car alerts without root:** `adb shell pm grant com.openauto.dash android.permission.WRITE_SECURE_SETTINGS`.

## Updates

The GitHub edition updates itself from GitHub Releases (the Play edition updates through Google Play):

- At start it checks the latest release. A dot on the **⋮** menu and Settings → Dashwheel → About offer the update; it downloads ahead on Wi-Fi. Tapping the update row checks the chosen channel at once and opens the release notes when a newer build is there, even one you skipped with *Not this version*.
- Tap it: the release notes show (with a short word on how Dashwheel is made and the Ko-fi QR code beside them, scrolling inside the dialog so *Update now* stays in sight on a 600 px screen), then **Update now**. A hint comes before Android's own install confirmation (apps can't install silently). *Not this version* skips that one release.
- **Previous version** (Settings → Dashwheel → About) lists the last five builds of the channel with their dates. With root or Shizuku the one you pick installs over the current version and keeps your settings. Without either, Android refuses an older build over a newer one: the APK is saved in Download/Dashwheel and the uninstall is offered, with a warning that settings and pairings are lost. Not in the Play edition.
- The companion app does the same on the phone (Settings, behind the gear on Home → Updates).

### Beta and stable

Settings → Dashwheel → About → **Beta updates**. On, you get each new version as soon as it is built; off, only versions that were tried first. Every build that passes lint and the unit tests is published as a beta `v1.0.<build>` (its notes are the commit messages); a beta becomes the stable update only when it is promoted by hand.

## Safe mode

When Dashwheel fails to start twice in a row, the next start leaves the maps, the 3D car and Android widgets off and says so on the dashboard; *Retry* puts everything back. Units with an old graphics chip (below OpenGL ES 3.0) get a placeholder instead of the map, the Canvas map and the 3D car.

## Crash and compatibility reports

- After a crash, Dashwheel keeps the error and offers to send it at the next start, once parked: with the companion linked, the whole report goes to the phone; otherwise a short QR code (up to 500 characters, readable on a car screen) or *Open here* for the whole report. It opens as a GitHub issue; nothing personal goes in it.
- Settings → Dashwheel → About → **Report how it works**: mark what works on your unit; the report adds its model, firmware and Dashwheel's version and opens as a GitHub issue. These reports feed [[Tested Hardware]].

## Permissions

| Permission | Purpose |
|------------|---------|
| BLUETOOTH / BLUETOOTH_ADMIN / BLUETOOTH_CONNECT | OBD-II adapter connection |
| ACCESS_FINE_LOCATION / ACCESS_COARSE_LOCATION | In-app navigation, weather, driving-instrument widgets |
| READ_CALENDAR | Calendar widget (requested at runtime when added) |
| READ_CONTACTS | Quick Dial widget (requested at runtime when added) |
| INTERNET | Map tiles, weather, media, updates |
| WAKE_LOCK / DISABLE_KEYGUARD | Keep screen on while driving |
| FOREGROUND_SERVICE / FOREGROUND_SERVICE_DATA_SYNC | Continuous telemetry |
| POST_NOTIFICATIONS | Notifications on Android 13+ |
| REQUEST_INSTALL_PACKAGES | Install downloaded update APKs |
| BIND_APPWIDGET | Hosting real Android AppWidgets in dashboard tiles |
| SYSTEM_ALERT_WINDOW | Floating split-screen swap button; the skins' frame over the docked Maps window (granted through the dock's shell when missing) |
| Notification access (granted in Settings) | Read media sessions, parse Maps/Waze directions, general notifications feed |
| Accessibility service (granted in Settings, optional) | Drive system split-screen + pane swap |

# Second screen (Raspberry Pi)

> **Status: experimental.** Merged into the app on 2026-10-03 and labelled *experimental* in Settings. It has run with the K706 since 2026-10-04, on the bench and in the parked car on the house Wi-Fi (Pi 3B, Raspberry Pi OS Trixie Lite 64-bit, HDMI monitor and a 7" panel). **First seen working in the car on 2026-10-10:** the Pi's own map and Google Maps' next turn. **Installed in the car since 2026-10-13:** a Pi 3B and a 7" panel, linked to the K706 by an Ethernet cable. Much of what's below is **not car-tested yet**.

## What's new (2026-10-12 / 15)

Some of these need **the Pi's own update** too: write the newest card, see [Updating](Second-Screen-Setup-and-Pairing#1-the-ready-made-card).

- **Over the cable first:** a Pi cabled to the head unit through a USB Ethernet adapter is reached over the cable, tried before Wi-Fi, and a link made over Wi-Fi moves onto the cable as soon as it answers. **Settings → Phone and screens → Second screen** says *by cable* or *over Wi-Fi*. Car-tested with the K706.
- **No more delay or freezes:** apps shown on the Pi (Waze, YouTube Music) are no longer 3 to 4 seconds behind, and the picture no longer freezes every few seconds. When the head unit sends more frames than the Pi's screen can show, the Pi skips the extra ones. Car-tested.
- **A slow Pi stays sharp:** frames the Pi can't decode in time no longer count as network losses, so the head unit sends fewer frames a second instead of a blurrier picture.
- **Smoother map:** the car glides on the second screen's map instead of surging once a second, carries on for up to 2.5 s when a GPS fix is late, and the arrow stays on the road while guiding, round bends included. A parked car faces the right way, also when reversed into its space, and after a restart. A larger compass with a red north half, and a route sign for *No route*. The smooth movement and the compass need the Pi's update.
- **Rear view on the Pi's own map:** with *Simple display* on, reverse gear now brings the head unit's picture with the camera and the radar, then the Pi's map again.
- **Full display and Simple display each have their own pages** on the page board, with a switch between them. The board says which one is on the screen, and Simple display only offers the widgets the Pi can draw.
- **Simple display closer to the board's preview** (needs the Pi's update): the song's cover beside its title, the date under the clock, *Waze is running* while a navigation app has nothing to say, doors *waiting for car box data* instead of all closed, speed and rev dials on Telemetry, readings in a Measures slot on any page, and the screen's own accent colour.
- **App copies fill their slot:** Waze or Maps on the second screen gets a slot of its own shape, without black bars, and the gaps between widgets are even.
- **The Pi in the Head unit monitor tile:** its processor load, temperature, clock and memory, with a warning when it is under-powered, too hot or held back. An older Pi shows its temperature only.
- **Brightness lands on the level you set**, not one or two steps off. After the Pi starts, the first change takes a few seconds longer.
- The Pi's board uses Dashwheel's language even when the head unit is set to another one.
- Fix: Home and the screen-off button work normally while the media keys turn the second screen's pages.

## Earlier (2026-10-10 / 11)

- **3D map seen from behind the car:** the map the Pi draws itself now follows the car like a navigation app: tilted, turning with the road, the camera just behind and above a raised arrow with its shadow, the route lying on the road and fading into the distance. **Buildings stand up in 3D** from MapTiler's building heights (same key as the tiles). Driven once in the car on 2026-10-10.
- **Smooth:** drawn more than twice as fast, at an even pace while driving; only the map is redrawn as the car moves; a parked car's wandering GPS no longer moves it, so the Pi stays nearly idle when stopped. About 40 map tiles a kilometre, within MapTiler's free allowance.
- **Settings → Phone and screens → Second screen → Map:** *3D behind the car* or *Flat*, with tilt, distance and buildings.
- **Route of a trip typed into Google Maps or Waze:** read off their route preview (or, for Waze with root, from Waze's own files), so the line shows for any trip, not only one Dashwheel started. See [Navigation and Directions](Navigation-and-Directions#where-a-trip-typed-into-maps-or-waze-goes).
- **Waze's turns from a tile:** Waze guiding inside a dashboard tile gives the second screen its next turn, read off the tile's picture.
- The Pi's log says when it is short of power (it then runs at half speed).

## Earlier (2026-10-07 / 10)

Not car-tested yet, unless marked.

- **Ready-made SD card:** write one image with Raspberry Pi Imager and type the phone's hotspot in `wifi.txt` on the card, from any computer. No computer setup, no SSH. Each card makes its own pairing code. See [[Second Screen Setup and Pairing]].
- ***Simple display* replaces *Sharp picture*,** shown the other way round. On: the Pi draws the pages itself, with almost no Wi-Fi. Off: the head unit streams the full picture, with widgets, Maps and the rear camera.
- **Simple display redrawn, in four designs:** *Cards*, *Dials*, *Large* and *Retro*. It follows the page board too, and the *Readings* page shows every OBD reading in cards.
- **The Pi draws its own map** (car-verified 2026-10-10, tiles shown): put a *Map* slot on the board with Simple display on. North up, the car in the middle, the next turn and the arrival time, from map tiles the Pi fetches itself. Needs a tile server address on the card.
- **Route line on that map:** from the in-app navigation, or from Google Maps or Waze when Dashwheel started the guidance (a favourite, the agenda, the phone, a voice request).
- **Alerts full screen:** a door, belt, tyre or radar alert, a ringing call or a climate change covers the whole second screen while it shows.
- **Rear view by itself in reverse:** the camera and the radar take over the second screen in reverse gear, and the page comes back after.
- **A cable instead of Wi-Fi:** a USB Ethernet adapter on the head unit and a cable to the Pi's Ethernet port. Nothing to set up.
- **Board health:** Settings says when the Pi is under-powered, hot or slowed down.
- **Steadier link:** on a weak Wi-Fi the picture settles instead of going soft and sharp, a lost link is noticed within seconds, and the Pi no longer hops between Wi-Fi access points while a head unit is linked.
- **Right time and language:** the Pi takes the head unit's time and time zone, and speaks Dashwheel's language, its own lines included.
- **Program version** in Settings, with a warning when the card is older or newer than the app.
- **Fixes:** Google Maps copies show whole, with thin bars, so the next turn and the arrival time stay in sight; no phantom speed while parked; the right fuel level; nothing cut off on cheap screens; Simple display no longer runs two seconds behind; speed and revs update about twice as often.
- The page board's page buttons sit beside the preview, so the board fits on the screen at once.

## Earlier (2026-10-04 / 05)

- **Live picture over a phone hotspot:** frames the link can't take are dropped, the picture lightens itself until the link keeps up, and the head unit never runs more than a third of a second ahead. Live maps and app copies stream at 30 fps.
- **Card protects itself:** once paired, the Pi turns its SD card read-only from its next start, so the ignition can cut the power safely. Nothing to do.
- **Moves to the phone's hotspot by itself** when it started on the house Wi-Fi and no head unit is linked.
- **Day and night brightness:** a backlight level for day and for night, and a *Pi screen brightness* widget, with a Pi wired to the monitor's brightness buttons.
- **Black by default**, or Dark / Light, optionally following day and night; **upside-down** option for a screen mounted the other way up.
- **Fills the screen** edge to edge on cheap 7" boards that report a wrong size.
- Readings follow the car's **units, clock and language**; *No signal* instead of a stale speed when the head unit goes quiet; the pairing code shows again after 3 minutes alone.

## Earlier (2026-10-03)

- **Page board:** lay out each cluster page yourself, six layouts, any widget and design, previewed live on the monitor.
- **3D map on the cluster**, with the route and the next turn from the built-in [turn-by-turn guidance](Navigation-and-Directions).
- **Google Maps from its tile on the cluster:** any app inside a dashboard tile can be copied to a cluster spot. You use it on the head unit; the second screen shows the same picture.
- **Faster start:** first picture about 17 s after power-up (was 45 s+), found by the head unit about a second after the Pi is ready.
- **Start-up logo** from power-up to the first picture, no black gap; put your own `splash.png` to show your car maker's logo.
- **Easier Wi-Fi:** `sudo ./pi/add-wifi.sh` adds the phone's hotspot to a Pi set up on home Wi-Fi.
- **Swipe the launcher's bar** sideways to turn the cluster's page.

Many head units, the ROCO K706 (QF001, UIS7862) included, have **no video output** of their own. Dashwheel adds one: a **Raspberry Pi 3** wired to any HDMI or RCA (composite) monitor becomes a second, non-touch screen for the head unit. It shows:

- **a cluster**: the dashboard's own widgets, one page at a time, laid out on the page board (speed, media, directions, readings, a map, or a copy of an app from a dashboard tile). The head unit streams it, or, with *Simple display* on, the Pi draws it itself from the readings, or
- **an app**: Google Maps, say, running on the head unit and shown on the Pi on its own (rooted units on Android 10 or 11).

```
 Phone (hotspot + internet)
   ▲ Wi-Fi              ▲ Wi-Fi
 Head unit (Dashwheel) ──► Raspberry Pi 3 ──HDMI / RCA──► monitor
   encrypted link, TCP 47811: H.264 video, or cluster readings
   over the hotspot, or a USB Ethernet cable straight to the Pi
```

## Pages

| Page | What's in it |
|---|---|
| [[Second Screen Hardware and Wiring]] | What to buy, 12 V power from the head unit's harness, clean shutdown, HDMI or RCA, the Ethernet cable, the C4 Picasso build |
| [[Second Screen Setup and Pairing]] | The ready-made SD card, or installing by hand, pairing with the phone app or a USB stick, the settings on the head unit and on the card, the Pi's own map |
| [[Second Screen How It Works]] | Streaming pipeline, Simple display, the Pi's map, discovery, encryption, files in the repo |

## Ideas for the second screen

- **Driver's cluster**: put a 7" panel behind the wheel or in the dash and show speed, next turn, media and engine readings. Turn pages with a steering-wheel button.
- **Map for the passenger**: show Google Maps on the second screen while the head unit keeps the dashboard.
- **Same map, two screens**: Google Maps inside a dashboard tile, mirrored on a cluster page beside the speed.
- **A map with almost no Wi-Fi**: with *Simple display* on, the Pi draws its own map and the head unit only sends the car's position and the route.
- **Rear view on a second screen**: the camera and the radar show there by themselves in reverse.
- **Your brand at start-up**: your car maker's logo as the Pi's boot picture.
- **Screen mounted upside down** behind a trim? One switch turns everything, logo included.
- **Rear-seat screen**: a headrest monitor. Mark it *Rear-seat screen* in Settings and video apps may play while driving.
- **Old built-in screen spot**: cars like the C4 Picasso have a factory screen (the RT5 navigation screen) that can be replaced with an HDMI panel. See [Second Screen Hardware and Wiring](Second-Screen-Hardware-and-Wiring#example-build-citro%C3%ABn-c4-picasso-2011).

## In one minute

1. Get a **Raspberry Pi 3B / 3B+**, a good SD card, a 12 V → 5 V 3 A buck converter and a monitor.
2. Download the **ready-made card** from the [Second screen card release](https://github.com/deviloufr-ai/Dashwheel/releases/tag/second-screen-image) and write it with **Raspberry Pi Imager** (*Use custom*).
3. On the card's **bootfs** drive, open `dashwheel/wifi.txt` and type the **phone's hotspot** name and password.
4. Start the Pi. The monitor shows a **QR code**. Scan it with the **Dashwheel Companion** phone app (*Pair a car*) while the phone is linked to the head unit.
5. On the head unit: **Settings → Phone and screens → Second screen**, pick *Cluster* or *An app*.

Details, and the install by hand for an RCA monitor or ignition sense: [[Second Screen Setup and Pairing]].

## What it needs

| Need | Why |
|---|---|
| The phone's **hotspot**, with the head unit and the Pi both on it, **or a cable** | Same network as the [[Phone Link and Companion]]. A USB Ethernet adapter on the head unit, cabled to the Pi's Ethernet port, works too, with nothing to set up, and is used first when it's there |
| **Dashwheel Companion** on the phone (or a USB stick) | Pairing: the phone scans the Pi's QR code and passes it to the head unit |
| A **hardware H.264 encoder** free on the head unit | For the full picture, with *Simple display* off; otherwise the Pi draws the pages itself from the readings |
| **Root shell** on the head unit, Android 10 or 11 | Only for *An app* mode (the app's window is moved to the streamed display with `am display move-stack`, which Android 12 removed). The cluster works without root. See [[Root and PMPatch3]] |
| **Root + PMPatch3** | Only to copy an app inside a dashboard tile (Google Maps...) onto a cluster page |
| **Accessibility service** on | Only for steering-wheel keys that turn the cluster's page while another app is in front |
| A **map tile server** address on the card | Only for map tiles on the map the Pi draws itself, e.g. a MapTiler address with your own free key. Without one it draws the route and the car on a plain ground |

## Known limits

- Non-touch: the second screen only shows things. Control it from the head unit, by swiping the launcher's bar, or with learnt steering-wheel keys.
- Over Wi-Fi, both hops (head unit → phone → Pi) share the air. A Pi 3B is 2.4 GHz only; a 3B+ also does 5 GHz. A cable avoids it.
- A Pi that is under-powered or hot slows down whatever the Wi-Fi does: use a good 5 V supply and give it air.
- Apps that block screen capture (streaming video with DRM, banking) show black.
- Video apps wait until the car stops, unless the screen is marked as a rear-seat screen.
- App copies need the full picture: *Simple display* off. The rear view switches to the full picture by itself in reverse.
- The head unit and the Pi are updated apart: some changes only show once the Pi's card is updated too.
- The route of a trip typed into Maps or Waze themselves depends on reading their route preview: a layout the reader doesn't know yet shows the car and the next turn without the line (the unit log says what was read).
- Waze's next turn is read from its screen or its tile's picture; on the test unit Google Maps' turns are confirmed, Waze's not yet.
- One Pi per head unit for now.

### Help this project grow

The second screen is built and tested on hardware bought just for it: the Pi, a sunlight-readable panel, the wiring. If you'd like to see it in more cars, **[a coffee on Ko-fi](https://ko-fi.com/deviloufr)** goes straight into the next test parts.

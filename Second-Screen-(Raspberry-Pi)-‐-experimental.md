# Second screen (Raspberry Pi)

> **Status: experimental.** Merged into the app on 2026-10-03 and labelled *experimental* in Settings. The Pi side runs on the bench (Pi 3B, Raspberry Pi OS Trixie Lite 64-bit, HDMI monitor); it has **not yet been tested in a car** or end to end with the K706 streaming.

## What's new (2026-10-04 / 05)

- **Live picture over a phone hotspot:** frames the link can't take are dropped, the picture lightens itself until the link keeps up, and the head unit never runs more than a third of a second ahead. Live maps and app copies stream at 30 fps.
- **Card protects itself:** once paired, the Pi turns its SD card read-only from its next start, so the ignition can cut the power safely. Nothing to do.
- **Moves to the phone's hotspot by itself** when it started on the house Wi-Fi.
- **Day and night brightness:** a backlight level for day and for night, and a *Second screen light* widget, with a Pi wired to the monitor's brightness buttons.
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

- **a cluster**: the dashboard's own widgets, one page at a time, laid out on the page board (speed, media, directions, readings, the 3D map, or a copy of an app from a dashboard tile), or
- **an app**: Google Maps, say, running on the head unit and shown on the Pi on its own (rooted units on Android 10 or 11).

```
 Phone (hotspot + internet)
   ▲ Wi-Fi              ▲ Wi-Fi
 Head unit (Dashwheel) ──► Raspberry Pi 3 ──HDMI / RCA──► monitor
   encrypted link, TCP 47811: H.264 video, or cluster readings
```

## Pages

| Page | What's in it |
|---|---|
| [[Second Screen Hardware and Wiring]] | What to buy, 12 V power from the head unit's harness, clean shutdown, HDMI or RCA, the C4 Picasso build |
| [[Second Screen Setup and Pairing]] | Flashing the SD card, installing the service, pairing with the phone app or a USB stick, the settings on the head unit |
| [[Second Screen How It Works]] | Streaming pipeline, data fallback, discovery, encryption, files in the repo |

## Ideas for the second screen

- **Driver's cluster**: put a 7" panel behind the wheel or in the dash and show speed, next turn, media and engine readings. Turn pages with a steering-wheel button.
- **Map for the passenger**: show Google Maps on the second screen while the head unit keeps the dashboard.
- **Same map, two screens**: Google Maps inside a dashboard tile, mirrored on a cluster page beside the speed.
- **Your brand at start-up**: your car maker's logo as the Pi's boot picture.
- **Screen mounted upside down** behind a trim? One switch turns everything, logo included.
- **Rear-seat screen**: a headrest monitor. Mark it *Rear-seat screen* in Settings and video apps may play while driving.
- **Old built-in screen spot**: cars like the C4 Picasso have a factory screen (the RT5 navigation screen) that can be replaced with an HDMI panel. See [Second Screen Hardware and Wiring](Second-Screen-Hardware-and-Wiring#example-build-citro%C3%ABn-c4-picasso-2011).

## In one minute

1. Get a **Raspberry Pi 3B / 3B+**, a good SD card, a 12 V → 5 V 3 A buck converter and a monitor.
2. Flash **Raspberry Pi OS Lite**, set Wi-Fi to the **phone's hotspot**, hostname `dashwheel-display`, enable SSH.
3. From a computer with the repo: `./gradlew :display:installDist`, copy it and `tools/pi` to the Pi, run `sudo ./pi/install.sh ./dashwheel-display`, reboot.
4. The monitor shows a **QR code**. Scan it with the **Dashwheel Companion** phone app (*Pair a car*) while the phone is linked to the head unit.
5. On the head unit: **Settings → Display → Second screen**, pick *Cluster* or *An app*.

## What it needs

| Need | Why |
|---|---|
| The phone's **hotspot**, with the head unit and the Pi both on it | Same network as the [[Phone Link and Companion]]; the Pi has no other link to the head unit |
| **Dashwheel Companion** on the phone (or a USB stick) | Pairing: the phone scans the Pi's QR code and passes it to the head unit |
| A **hardware H.264 encoder** free on the head unit | For the sharp (video) picture; otherwise the Pi draws a simpler cluster from the readings |
| **Root shell** on the head unit, Android 10 or 11 | Only for *An app* mode (the app's window is moved to the streamed display with `am display move-stack`, which Android 12 removed). The cluster works without root. See [[Root and PMPatch3]] |
| **Root + PMPatch3** | Only to copy an app inside a dashboard tile (Google Maps...) onto a cluster page |
| **Accessibility service** on | Only for steering-wheel keys that turn the cluster's page while another app is in front |

## Known limits

- Non-touch: the second screen only shows things. Control it from the head unit, by swiping the launcher's bar, or with learnt steering-wheel keys.
- Both Wi-Fi hops (head unit → phone → Pi) share the air. A Pi 3B is 2.4 GHz only; a 3B+ also does 5 GHz.
- Apps that block screen capture (streaming video with DRM, banking) show black.
- Video apps wait until the car stops, unless the screen is marked as a rear-seat screen.
- One Pi per head unit for now.

### Help this project grow

The second screen is built and tested on hardware bought just for it: the Pi, a sunlight-readable panel, the wiring. If you'd like to see it in more cars, **[a coffee on Ko-fi](https://ko-fi.com/deviloufr)** goes straight into the next test parts.

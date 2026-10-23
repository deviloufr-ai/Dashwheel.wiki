# Phone link and Companion

![Calls](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/13_calls.jpg)

**Dashwheel Companion** (`dashwheel-companion.apk` in every release) runs on the driver's phone. The phone shares its connection with the head unit through its **hotspot**; the two talk over Wi-Fi.

## Pairing

Settings → Phone and screens → **Pair a phone** shows a QR code. Scan it in the companion and confirm. The link is end-to-end encrypted (shared secret, ECDH P-256, AES-256-GCM). Either side can revoke it.

**Start in the car:** the companion can start sharing by itself when the phone connects to the car's Bluetooth.

## What it does

| Feature | |
|---|---|
| **Notifications and messages** | Shown in the Notifications widget; read aloud; quick or voice replies; mark read / clear on the phone |
| **Calls** | Phone calls and app calls (WhatsApp, Signal, Telegram…): caller card with Answer / Decline, then Hang up, over any app. Sound stays on the unit's Bluetooth hands-free, so pair the phone with the unit too |
| **Phone favourites, agenda, destination** | Favourites for quick dial, the phone's agenda, send a place to the car's navigation |
| **Where's my car** | Every stop and the saved parking spot go to the phone: *Map* and *Walk there* |
| **Parking timer** | Set on the car's *Parking timer* tile; the phone reminds you 10 minutes before the end and when it runs out |
| **Share my arrival** | The car texts a favourite contact your arrival time, through the phone |
| **Drive log** | Each drive with distance, time, speeds and eco score; the last 100 on the phone (*Drives* tab) |
| **Type from the phone** | The phone types into the selected text field on the head unit, Dashwheel's own fields included (Settings search, a destination, a name), or *Send to car* from any app's share / text menu |
| **Registration scan** | Car tab: scan the car's registration document; the plate, VIN, first registration and the next roadworthiness test go to the car, the photo stays on the phone. See [Car Care and Servicing](Car-Care-and-Servicing#registration-document) |
| **Car picture** | Build [[My Car Picture]] from photos, or from a 3D model (`.glb`, or a `.dwcar` car pack), and send it (photos are turned upright and resized, so camera pictures and HEIC go through). *Choose a file* takes a 3D model too |
| **Shared dashboards** | Scan a dashboard's QR code and the companion sends it to the car, which shows it before it replaces yours. See [Dashboards and Tiles](Dashboards-and-Tiles) |
| **Phone's GPS for the car** | The phone finds its position in seconds where the unit takes minutes: while linked, its position stands in for the unit's, in Maps, Waze and every tile. Companion: Setup step *Position for the car* (location allowed all the time). Car: Settings → Phone and screens → *Use the phone's GPS*, on by default, with the phone's satellites in use. The unit's own GPS takes back over 4 s after the phone stops sending, or when its fix is too wide. Needs root or the unit's ADB on the car side. **Status:** not yet tried on devices |
| **OBD through the phone** | *OBD through this phone* → *Choose the adapter*: the phone holds the Bluetooth OBD adapter and passes it on, so calls and Android Auto on the unit's Bluetooth no longer get in the way. The car waits 15 s for the phone and lets go at once when the link drops; a phone that stops reading is noticed within seconds and dialled again. See [[Car Data (OBD and CANbox)]] |
| **Unit log** | Settings → General → About → *Unit log* on the car sends its log to the phone, to share as a bug report |
| **Ask about a photo** | Car tab: a warning light explained for your car, or a service booklet page read into the servicing planner. See [AI Mechanic and Gemini](AI-Mechanic-and-Gemini#ask-about-a-photo-companion) |
| **Rescue** | Car tab: for a car screen you're locked out of. From a phone already paired with the car it can clear the steering wheel buttons, go back to the Standard look with the bottom bar, leave split screen, give Home back to the unit's own launcher, or make Dashwheel Home again, with no tap on the car's screen. The car only takes these from its paired phones, logs each one and says whether it worked |
| **Second screen pairing** | *Pair a car* scans the Raspberry Pi's code: [[Second Screen Setup and Pairing]] |
| **Updates** | GitHub edition: updates itself from GitHub (Setup tab). The Play edition (`com.dashwheel.companion`) updates through Google Play |

Companion tabs: **Home**, **Drives**, **Car**, **Setup**.

## Road watch (experimental)

The phone in its windscreen holder becomes the car's eyes on the road: Companion → **Car** tab → **Road watch**.

- The lane's lines and the vehicle ahead are drawn over the camera's picture, with the distance to it and the time to reach it. Drag the dotted line onto the horizon once the phone is in its holder. The phone can stand upright or sideways.
- The vehicle finder (4.6 MB) is fetched once, on request; without it, only the lane is watched.
- **On the car:** Settings → Alerts → **Road**, in the design you choose: a tone when the car ahead comes up fast, and when a wheel is on the lane's line without an indicator; *following too close* and *traffic moving off* are said or beep. The lane warnings and the traffic word can each be turned off. The car's own speed and indicators are used when it gives them, else the phone's GPS. Shown on the second screen too, when alerts take it.
- With no car linked, the phone warns on its own screen with a beep. Linked, its screen dims after half a minute; a tap brings it back. It asks to be plugged in when the battery runs low.

**Record the road** (off until you turn it on): while Road watch runs, the last two minutes are kept on the phone. A knock, a hard brake, the collision warning, the car's hazard lights or a tap keep a **one-minute clip**: one MP4 with the time, the place, the car's own speed and its indicators in the picture, and its notes beside it, with a short buzz. Clips stay on the phone (25 at most, no sound), played, shared or deleted from the *Clips* card. Recording pauses when the phone runs hot or full, and says so.

**Status:** new on 2026-10-23, not yet tried in a car.

On Android 13+, a sideloaded app's Notification access is a restricted setting: App info → ⋮ → *Allow restricted settings* first. The companion shows this step.

**Android 15+ phones** (Galaxy S25 and others): companions before 2026-10-04 refused the car on their own hotspot; update the companion. The companion only answers the car on its own hotspot, never on another Wi-Fi or mobile data.

**Status:** link, notifications and calls car-tested; where's my car, typing and the companion updater not yet confirmed in the car.

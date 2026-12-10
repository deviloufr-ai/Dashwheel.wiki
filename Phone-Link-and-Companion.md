# Phone link and Companion

![Calls](https://raw.githubusercontent.com/deviloufr-ai/Dashwheel/main/docs/screenshots/13_calls.jpg)

**Dashwheel Companion** (`dashwheel-companion.apk` in every release) runs on the driver's phone. The car and the phone talk over **Bluetooth** first, so no hotspot is needed; the phone's **hotspot** also works, and shares its internet with the unit. Settings → Phone and screens → **Connect over**: *Automatic* (Bluetooth, then the hotspot), *Bluetooth only* or *Hotspot only*. On Android 12+ the companion asks for *Nearby devices* in its setup: without it, it can't listen over Bluetooth. **Status:** Bluetooth first since 2026-11-14.

A link that drops is looked for again after 1.5 s; the unit log and the companion's status say why it ended and after how long. The phone's favourites and last calls stay on the Quick dial while the link is briefly down. When the phone can't be reached the car says why: the phone joined the unit's own hotspot (turn it off and join the phone's instead), or the companion is not sharing (open it). Over Bluetooth the car sends at most 512 bytes every 40 ms, slow enough for the radio of Junsun/HCN units; the unit log's *Phone link down* line sets what the car sent against what the phone says it heard.

## Pairing

Settings → Phone and screens → **Pair a phone** shows a QR code. Scan it in the companion and confirm. No camera? Type the code shown above the QR code: companion → *Pair a car* → *Type the code instead* (also in its Settings). The link is end-to-end encrypted (shared secret, ECDH P-256, AES-256-GCM). Either side can revoke it.

**Start in the car:** the companion can start sharing by itself when the phone connects to the car's Bluetooth.

## What it does

| Feature | |
|---|---|
| **Notifications and messages** | Shown in the Notifications widget; read aloud; quick or voice replies; mark read / clear on the phone. Settings → Phone and screens → *Unit notifications* off leaves out the head unit's own (texts to its SIM, its apps) and keeps the phone's |
| **Calls** | Phone calls and app calls (WhatsApp, Signal, Telegram…): caller card with Answer / Decline, then Hang up, over any app. Sound stays on the unit's Bluetooth hands-free, so pair the phone with the unit too |
| **Phone music** | Music playing on the phone over Bluetooth (Spotify or any app) shows on the car's media tile with its title and cover when the unit's own Bluetooth app tells nothing; play, pause, next and previous go to the phone itself. Music started on the phone is put on the car's speakers when no other source has the sound |
| **Phone screen** | The phone key of every look and the Quick dial's Phone button open Dashwheel's own phone screen: the unit's phonebook by letter with the favourites first, the phone's last 20 calls, and a keypad with Call. A call goes through the linked phone, else the unit's own Bluetooth on FYT units, else the unit's dialer. The unit's own phone app stays one tap away. The screen closes as the call goes, so the call card shows; a call the phone doesn't confirm within 8 s is placed the unit's own way |
| **Touchpad** | Home, while the car is linked: slide a finger to move a pointer on the car screen, tap to tap, keep the finger down to long-press, two fingers to scroll. Back and Home buttons press the car's own. Needs the car's accessibility service; the touchpad offers to turn it on |
| **Phone favourites, agenda, destination** | Favourites for quick dial, the phone's agenda, send a place to the car's navigation |
| **Where's my car** | Every stop and the saved parking spot go to the phone: *Map* and *Walk there* |
| **Parking timer** | Set on the car's *Parking timer* tile; the phone reminds you 10 minutes before the end and when it runs out |
| **Share my arrival** | The car texts a favourite contact your arrival time, through the phone |
| **Drive log** | Each drive with distance, time, speeds and eco score; the last 100 on the phone (*Drives* tab) |
| **Type from the phone** | The phone types into the selected text field on the head unit, Dashwheel's own fields included (Settings search, a destination, a name), or *Send to car* from any app's share / text menu |
| **Registration scan** | Tools tab: scan the car's registration document; the plate, VIN, first registration and the next roadworthiness test go to the car, the photo stays on the phone. See [Car Care and Servicing](Car-Care-and-Servicing#registration-document) |
| **Car picture** | Build [[My Car Picture]] from photos, or from a 3D model (`.glb`, or a `.dwcar` car pack), and send it (photos are turned upright and resized, so camera pictures and HEIC go through). *Choose a file* takes a 3D model too |
| **Shared dashboards** | Scan a dashboard's QR code and the companion sends it to the car, which shows it before it replaces yours. See [Dashboards and Tiles](Dashboards-and-Tiles) |
| **Phone's GPS for the car** | The phone finds its position in seconds where the unit takes minutes: while linked, its position stands in for the unit's, in Maps, Waze and every tile. Companion: Setup step *Position for the car* (location allowed all the time). Car: Settings → Phone and screens → *Use the phone's GPS*, on by default, with the phone's satellites in use. The unit's own GPS takes back over 4 s after the phone stops sending, or when its fix is too wide. Needs root or the unit's ADB on the car side. **Status:** not yet tried on devices |
| **OBD through the phone** | *OBD through this phone* → *Choose the adapter*: the phone holds the Bluetooth OBD adapter and passes it on, so calls and Android Auto on the unit's Bluetooth no longer get in the way. The car waits 15 s for the phone and lets go at once when the link drops; a phone that stops reading is noticed within seconds and dialled again. Why the adapter failed or dropped shows under the status on the phone. See [[Car Data (OBD and CANbox)]] |
| **Unit log** | Settings → Dashwheel → About → *Unit log* on the car sends its log to the phone, to share as a bug report; it also lands in the phone's Download/Dashwheel folder. Crash and compatibility reports go the same way, and the companion's GitHub button opens them as a filled-in issue |
| **Ask about a photo** | Tools tab: a warning light explained for your car, or a service booklet page read into the servicing planner. See [AI Mechanic and Gemini](AI-Mechanic-and-Gemini#ask-about-a-photo-companion) |
| **Rescue** | Tools tab: for a car screen you're locked out of. From a phone already paired with the car it can clear the steering wheel buttons, go back to the Standard look with the bottom bar, leave split screen, give Home back to the unit's own launcher, or make Dashwheel Home again, with no tap on the car's screen. The car only takes these from its paired phones, logs each one and says whether it worked |
| **Second screen pairing** | *Pair a car* scans the Raspberry Pi's code: [[Second Screen Setup and Pairing]] |
| **Updates** | GitHub edition: updates itself from GitHub (Settings). **Beta updates** there gets new versions as soon as they are built, downloading them on Wi-Fi. The Play edition (`com.dashwheel.companion`) updates through Google Play |

Companion tabs: **Home** (follows the drive: Road watch, typing and photo questions one tap away while linked; where the car is and how the last drive went when parked), **Drives**, **Road watch** (the camera, the recorder and its clips) and **Tools** (photo questions, Rescue, the car picture, the registration document, OBD through the phone). **Settings**, behind the gear on Home, holds the connection and *Start in the car*, what the car is allowed, the paired cars and updates.

## Road watch (experimental)

The phone in its windscreen holder becomes the car's eyes on the road: Companion → **Road watch** tab.

- The lane's lines and the vehicle ahead are drawn over the camera's picture, with the distance to it and the time to reach it. Drag the dotted line onto the horizon once the phone is in its holder. The phone can stand upright or sideways.
- **Placing the phone:** the first time, and by itself when the phone has turned in its holder (once the car is stopped, never while driving), a guide checks that the phone is level, aimed with the horizon a little above the middle, with little dashboard and no windscreen pillar in the picture. Each check turns green with a hint; all green for 3 seconds and the placing is kept. The *Place* button brings it back. Road watch then starts with the right horizon and knows where your dashboard begins.
- **Signs:** round red speed-limit signs are read on the phone, a limit counts once read twice, and the car shows it for the next 2 km or until the next sign, ahead of the map's limit. A sign that ends a limit is seen too. So are **no overtaking** (also for lorries) and its end, **no entry**, **no vehicles** and **no lorries**: every look draws them beside its limit, a ban on overtaking for 2 km or until the sign that ends it, the entry bans for 150 m. **Status:** the new signs are not yet seen on a drive.
- Vehicles are followed from frame to frame, which cut false collision warnings; cars parked beside the path no longer set one off. Under 50 km/h the early collision warning is kept for a vehicle seen driving ahead; one that has only ever stood is warned of later, since in town a driver steers round it.
- The vehicle finder is fetched once, on request; without it, only the lane is watched.
- **Snapdragon AI chip:** where the phone's chip can run it (made for the Galaxy S25's), the finder runs there. The card then offers a **bigger finder** (101 MB, best fetched on Wi-Fi) that finds more far and half-hidden vehicles; it is used only on a phone quick enough not to overheat with it.
- **Zoom lens:** a phone that gives its main and zoom cameras at once (Galaxy S25) looks for far vehicles through the zoom lens, except while the road is recorded.
- To spare the phone's heat, at most 15 frames a second are read, fewer as it warms.
- **On the car:** Settings → Alerts → **Road**, in the design you choose: a tone when the car ahead comes up fast, and when a wheel is on the lane's line without an indicator; *following too close* and *traffic moving off* are said or beep. The lane warnings and the traffic word can each be turned off. The car's own speed and indicators are used when it gives them, else the phone's GPS. Shown on the second screen too, when alerts take it.
- **Green light:** a word when the light has been green for three seconds and the car still stands (not when two or more vehicles queue ahead, once a stop).
- With no car linked, the phone warns on its own screen with a beep. Linked, its screen dims after half a minute; a tap brings it back. It asks to be plugged in when the battery runs low.

**Views** (with Settings → Dashwheel → Expert → **Experimental features** on, on the car): besides the camera's picture, the view button goes round
- **Drawn road:** your lane, your car from behind and the vehicles found, placed by distance and side; the car ahead wears a ring and its distance.
- **3D road:** the road in 3D with the map under it (OpenFreeMap: bends, side roads, buildings in the colour the map or the camera gives them), vehicles by kind (car, van, lorry, bus, two-wheeler) in the colour the camera saw, people, traffic lights with their lit lamp and stop signs. Lanes come from the lines, the map and where traffic was seen to drive (remembered by stretch of road); parked cars stand, and off the road (a car park) no road is drawn under the car. Styles: flat, painted in 3D, or live (camera only, no map). A **dashboard view** looks from the driver's seat. Your own car can be shown, left out, or replaced by the head unit's own car picture. Two fingers zoom. The same drawing goes to the head unit's **Drawn road** tile. Vehicles keep their lane and way round from frame to frame, roundabouts are drawn with their island, and street lamps, benches, trees, hedges and walls stand beside the road (OpenStreetMap, and in France the national laser survey, about 1.5 MB a km the first time). The tree button shows or hides each kind. With a Gemini key on the car, buildings are rebuilt from its description of the street: the phone sends a picture of the street through the car to Google now and then while you drive by day.
- **3D map:** a real map under the car, seen from behind it and turned the way you head, with the vehicles the camera finds drawn on it. Mapbox's map when the car holds [your Mapbox token](Navigation-and-Directions#built-in-map-free-no-account), else OpenFreeMap's.
- **HUD view:** the camera's picture with what is read in it lit up: the road and its markings found by a lane model on the phone, each vehicle filled as its outline, a zone ahead of the car and a small panel from above.

The 3D road, drawn here from made-up scenes (your own car in red; newer builds add street props and other details):

| Vehicles by kind | Which way each one faces |
|---|---|
| ![Cars, vans, lorries and two-wheelers on a wide road](images/road-watch-vehicles.png) | ![Vehicles seen from the side and at an angle at a junction](images/road-watch-turned-vehicles.png) |
| **Buildings from the map** | **Dashboard view, from the driver's seat** |
| ![A street between buildings, with an oncoming car and the car ahead](images/road-watch-buildings.png) | ![The driver's view of a street, with the distance to the car ahead](images/road-watch-dashboard-view.png) |

**Try it without a car:** *Test on a video* (a video in place of the camera, the car taken to drive at 70 km/h) and *Test at a desk* (the camera filming a road video on a screen, with a slider for the video's angle). While the recorder is on, a kept clip also holds the 3D road as it was drawn (`road.jsonl`), to compare afterwards. **Status:** 3D road and HUD view new from 2026-11-28, 3D map from 2026-12-05; replayed on recorded drives, still being tuned from drives.

**Record the road** (off until you turn it on): while Road watch runs, the last two minutes are kept on the phone. A knock, a hard brake, the collision warning, the car's hazard lights or a tap keep a **one-minute clip**: one MP4 with the time, the place, the car's own speed and its indicators in the picture, and its notes beside it, with a short buzz. Clips stay on the phone unless you set up your own server below (25 at most, no sound), played, shared or deleted from the *Clips* card. Recording pauses when the phone runs hot or full, and says so.

**Send clips to my server** (off until you turn it on): each kept clip also goes to your own WebDAV folder (Nextcloud, a NAS, `rclone serve webdav`) as soon as it is ready, over Wi-Fi or mobile data, about 40 MB a clip. `https://`, or `http://` to a Tailscale name (`….ts.net`). A failed upload is tried again later; the *Clips* card says which are uploaded. **Status:** new on 2026-12-05.

**Let my computer fetch clips** (under *Record the road*, off until turned on): a computer on your Tailscale network downloads the kept clips and their notes, even while the phone is on mobile data. The address carries a key; only requests through Tailscale with the key are answered.

**Status:** new on 2026-10-23, tried on recorded drives and on the phone, not yet in a car.

On Android 13+, a sideloaded app's Notification access is a restricted setting: App info → ⋮ → *Allow restricted settings* first. The companion shows this step.

**Android 15+ phones** (Galaxy S25 and others): companions before 2026-10-04 refused the car on their own hotspot; update the companion. The companion only answers the car on its own hotspot, never on another Wi-Fi or mobile data.


**Status:** link, notifications and calls car-tested; where's my car, typing and the companion updater not yet confirmed in the car.

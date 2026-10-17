# Tested hardware

Dashwheel is developed on **one real car and one real head unit**, plus emulators and a growing group of testers. This page lists exactly what has been tried, so you know what to expect on your own setup. Tried something else? Please open an [issue](https://github.com/deviloufr-ai/Dashwheel/issues) with your unit, firmware and what worked: this list grows from reports.

**Legend:** **Daily use** = in the project car every day · **Car-tested** = tried in the car at least once · **Bench** = runs on a desk, not in a car yet · **Emulator** = Android emulator only · **Reported** = a tester's own unit or car, with what they told us · **Ordered** = bought, not received yet.

## Head units

| Unit | Details | Status |
|---|---|---|
| **ROCO K706** (QF001 firmware, Unisoc **UIS7862** / UIS7862S, 8 cores) | 1280×720 landscape, Android 10 (the settings say 12, the system is 10), sold as Ossuret / Hizpo and others (Shenzhen Jitu). Magisk + PMPatch3 installed; internal root ADB on port 9876 | **Daily use**: the reference unit |
| **ROCO K706, upright** ("haiwai" build, 768×1024, Android 10) | A user's unit with firmware bars (shortcuts on top, climate at the bottom); menus fixed to stay above them | Reported by a user, fix not yet confirmed on that unit |
| **ROCO K706, rooted** (another tester) | Day/night and the car's outside temperature reports led to the Auto look following the sun by default and the bar showing the car's own sensor | Reported, fixes shipped 2026-10-11 |
| **ROCO K706 with a VW PQ CAN box** (RZC protocol, tester in Slovenia) | DAB+ radio through the DAB-Z app: the station now stays on its own line above the song | Reported, fix shipped 2026-10-13 |
| **German unit with a 600 px tall screen**, no root | The What's new / update dialog was cut off at the bottom and hid its buttons; now fits | Reported, fix shipped 2026-10-15 |
| **NWD** units | A tester's unit (K4811) starts its own launcher at boot; Dashwheel used to bring it back over the dashboard a few seconds later. Fixed on 2026-10-10 | Fix not yet confirmed by the tester |
| **Joying** units (Android 13) | The unit refuses Bluetooth devices other than Joying's own, so the tester uses an OBDX Pro VT on USB: USB OBD adapters were added for this. On Android 12 and later, apps in tiles fought their own app (Google Maps lagged, two tiles squashed); fixed 2026-10-15 | Reported, fixes not yet confirmed there |
| HeadUnit_K706 emulator profile (API 29, 1280×720) | Used for UI work. MapLibre's GL tiles crash on the emulator, so map tiles are tested in the car | Emulator |
| Tablet API 29 emulator, phone emulators | Upright layouts, phone screens, Canvas tabs | Emulator |
| Units with no root at all | Shizuku (GitHub edition) gives the shell features without root since 2026-10-15; see [[Root and PMPatch3]] | Emulator start-up only, not tried with Shizuku installed yet |
| Other units: FYT, Microntek, Topway, Reglink, Allwinner, Nowadays, upright "Tesla-style" units | Dashwheel finds the firmware family at start (since 2026-10-16) and uses what each one offers; QF-only features (boot logo, pop-up takeover, reverse camera) stay hidden elsewhere. Per family: [[Supported Head Units]] | Not tested: reports welcome |

### K706 firmware specifics that Dashwheel uses

| Firmware part | Used for | Status |
|---|---|---|
| Internal root ADB (`:9876`) | Window placement, system-app install, boot logo, ROM settings | Daily use |
| `com.qf.bluetooth` (phone via an external BT module, `sd8761`) | Call state and answer / hang up; replacing the call pop-up | Car-tested |
| `com.qf.vehicle` CAN box service (**RZC Peugeot** protocol) | Doors, steering angle, rear radar, odometer, lights, the car's trip computer and warning messages | Car-tested (doors, reverse, radar, steering angle) |
| Unit MCU service (`mcu_service`), no root needed | Doors, fuel and range, supply voltage, headlights, RDS station name and radio text | Car-tested |
| USB TPMS receiver (CH340 chip, `com.syt.tmps`) | Left alone: Dashwheel no longer takes it for an OBD cable (fixed 2026-10-12) | Car-tested |
| `com.qf.backcar` + **AHD 1080p** reversing camera (camera id 1, tp9950 switch) | Dashwheel's own reverse view, camera takeover | Car-tested |
| Unit key service (`util_service`) | Steering-wheel and panel keys | Car-tested: every right-spoke button arrives; on the left only Voice and Phone (both the phone key), the cruise and ✦ ★ ⟳ buttons are never sent by the CAN box (recorded 2026-10-17) |
| `/great/bootanimation.zip`, logo partition | [[Boot Logo]] | Emulator / scripts only |
| `sys.freeform.fullscreen` | Hiding the unit's top bar over windows (opt-in) | Mixed: misplaced windows on one unit, so off by default |

## Car

| Car | Details | Status |
|---|---|---|
| **Citroën C4 Picasso 2011**, 1.6 HDi 110 (DV6TED4), BMP6 robotised gearbox, Exclusive trim | CAN diagnostics (ISO 15765, 11-bit), engine ECU 7E0/7E8, gearbox also answers broadcasts; DPF with Eolys additive; electric parking brake; rear parking sensors | **Daily use** |
| Raise CAN box in the head unit's harness (RZC protocol) | Set to Citroen / Quatre / 08-16 in the unit's CAN settings (was C4L 13-Newest) | Car-tested |

Any OBD-II car should give the generic readings (speed, revs, temperatures, load, voltage, fault codes). Car-specific extras (fuel level from the CAN box, DPF advanced readings, gear estimation table) are tuned for this car.

## OBD adapter

| Adapter | Notes | Status |
|---|---|---|
| Generic **ELM327 Bluetooth** (classic SPP) | Answers with headers on and spaces off; Dashwheel parses that. On the K706, a phone whose wireless Android Auto keeps dropping jams the unit's Bluetooth module: turn wireless Android Auto off on the phone | **Daily use** |
| ELM327 **USB cables** (FTDI, CH340, PL2303, CP210x) and USB serial adapters (OBDX Pro VT, OBDLink) | Added 2026-10-10; speed found by itself | Not tested with a real adapter yet |
| Bluetooth adapter held by the phone (companion) | The phone passes it on over the phone link | Experimental |
| ELM327 Wi-Fi, BLE-only adapters | Not supported (Bluetooth classic RFCOMM or USB only) | – |

## Phones (Dashwheel Companion)

| Phone | Status |
|---|---|
| The developer's Android phone, as hotspot + companion | Car-tested (link, notifications, calls) |
| Samsung phones | Call handling path for app calls reported and handled (WhatsApp-style calls reaching the call state) |
| Android 13+ | Needs *Allow restricted settings* for Notification access on a sideloaded app |
| Android 15+ (Galaxy S25) | Hotspot link fixed 2026-10-04; used in the car as the hotspot for the unit and the Raspberry Pi | Car-tested |
| iPhone with CarPlay | Dashwheel no longer calls the OBD adapter while CarPlay or Android Auto starts, and no longer blames Android Auto for an iPhone | Reported |

## Second screen (Raspberry Pi)

| Part | Details | Status |
|---|---|---|
| **Raspberry Pi 3 Model B v1.2** | 2.4 GHz Wi-Fi only | **Installed in the car** since 2026-10-13: its own map, apps copied from the unit (Waze, YT Music) with no delay since 2026-10-14, media page with the song's cover. Earlier on the bench: 1920×1080 HDMI monitor, first picture about 17 s after power-up |
| **USB Ethernet cable** from the K706 (AX88179 adapter) to the Pi's Ethernet port | Tried before Wi-Fi; the Pi hands the unit an address by itself | **Car-tested** (daily link since 2026-10-13) |
| **CUQI RPM-01 7"** HDMI panel (1024×600, 500 nits matte, JRP7003 board) | In the C4 Picasso's old RT5 screen spot. Brightness set by the Pi pressing the board's + / − buttons through two resistor dividers (GPIO17 and GPIO23) | **Car-tested** |
| Raspberry Pi OS **Trixie Lite 64-bit** | Installer works on it; Bookworm supported (an installer stop there was fixed 2026-10-04). Read-only card (overlay) on in the car | Car-tested |
| No-name "1 TB" microSD | **Fake card**, used for the first test only: don't use one. Replaced by a real 64 GB card | Replaced |
| Weak 5 V supply | Undervoltage seen (`throttled=0x50005`): use a proper 3 A converter. In the car: a 12 → 5 V buck on the ACC wire, feeding the Pi's 5 V pins and the panel board | Replaced |
| 7" 1024×600 HDMI panel (`070JI42-HX-0`, high brightness, keypad board) | First panel ordered for the RT5 spot, replaced by the CUQI above | Car-tested |
| Raspberry Pi 3B+, Pi 4 / 5 | Should work (3B+ adds 5 GHz) | Not tested |
| RCA (composite) monitor via the 3.5 mm jack | Supported by the installer (`--composite`) | Not tested |

See [[Second Screen (Raspberry Pi) ‐ experimental]].

## Root and patches on the reference unit

| | Status |
|---|---|
| Magisk (Zygisk on) | Installed, daily use |
| **PMPatch3** Magisk module | Installed, daily use: apps inside tiles, Google Maps inside |
| No root, no patch | Tested on the emulator and through the app's own fallbacks; see [[Root and PMPatch3]] for what works |

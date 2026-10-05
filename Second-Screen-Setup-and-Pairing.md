# Second screen: Pi setup and pairing

Part of [[Second Screen (Raspberry Pi) ‐ experimental]]. Wire it first: [[Second Screen Hardware and Wiring]].

## 1. The Pi's system

1. Write **Raspberry Pi OS Lite** (Bookworm or later; Trixie Lite 64-bit is what runs on the bench) with **Raspberry Pi Imager**. In its settings (the gear / *Edit settings*):
   - **Wi-Fi:** the **phone's hotspot** name and password.
   - **Hostname:** `dashwheel-display`.
   - **SSH:** enabled (a key is best).
2. **Pi 3B only:** its Wi-Fi is 2.4 GHz, so set the phone's hotspot to 2.4 GHz or dual band.
3. Start the phone's hotspot and boot the Pi. Check you can reach it: `ssh pi@dashwheel-display.local`.

> For bench work you can put the Pi on your home Wi-Fi instead; it only needs the hotspot once it's in the car with the head unit.

## 2. Install the Dashwheel display service

On a computer with this repository (JDK 17–21, see [[Building from Source]]):

```sh
./gradlew :display:installDist
scp -r display/build/install/dashwheel-display tools/pi pi@dashwheel-display.local:
ssh pi@dashwheel-display.local 'sudo ./pi/install.sh ./dashwheel-display'
ssh pi@dashwheel-display.local 'sudo reboot'
```

Installer flags (add them to the `install.sh` line):

| Flag | What it does |
|---|---|
| `--composite` | Drive an RCA monitor from the 3.5 mm jack instead of HDMI |
| `--acc-sense` | Shut down cleanly when the ignition goes off (GPIO3 through an optocoupler) |
| `--overlay` | Make the SD card read-only right away. Usually not needed: the Pi does it by itself once paired |

What the installer does: installs a Java runtime and GStreamer (with the Pi's hardware decoder), puts the service in `/opt/dashwheel-display`, adds the `dashwheel-display` systemd service (it takes the console screen, tty1), advertises `_dashwheel-display._tcp` with Avahi, keeps HDMI on, turns off console blanking and boot text, and creates the pairing code.

The installer also makes the Pi start fast (first picture about 17 s after power-up): it doesn't wait for the Wi-Fi, switches off start-up tasks it doesn't need, turns Wi-Fi power saving off, and moves the Wi-Fi from NetworkManager to the lighter `wpa_supplicant` (your saved networks are kept). It also installs the start-up logo.

**To update**, run the same commands again. Settings and the pairing are kept, and the picture comes back without a restart. **On a read-only card** (any Pi already paired), turn that off first: `sudo raspi-config nonint do_overlayfs 1`, restart, run the installer. The Pi turns read-only again by itself the next time a head unit connects.

### Adding the phone's hotspot later

Set the Pi up on your home Wi-Fi, then add the hotspot it will use in the car:

```sh
ssh -t pi@dashwheel-display.local sudo ./pi/add-wifi.sh
```

It asks for the name and password (stored hashed) and puts that network ahead of the others. Use this script rather than `nmcli`, since NetworkManager is no longer in charge.

A Pi that started on the house Wi-Fi **moves to the phone's hotspot by itself** within a minute or so once it's in range; on the hotspot, or with no network, it leaves the connection alone.

## 3. Pair (once)

1. After the reboot, the monitor shows a **QR code**.
2. In **Dashwheel Companion** on the phone, tap **Pair a car** and scan the code on the monitor (the phone's camera app works too). Confirm **Send to the car**. The phone passes the code to the head unit over the phone link, so **the head unit must be linked to the phone at that moment**.
3. The head unit connects within a few seconds. The QR code leaves the idle screen once a head unit has used it.
4. The Pi saves the pairing and turns its card **read-only** from its next start: from then on, cutting the power with the ignition can't damage it. Nothing to do. To keep the card writable, put `read_only=manual` in `display.conf` before pairing.

If no head unit links for 3 minutes, the pairing code shows again.

**Without the phone app:** the code is also in `dashwheel/pairing.txt` on the SD card's boot partition (readable from any computer). Copy it to a USB stick and use **Import a pairing file** in the head unit's second-screen settings.

**New pairing:** put the SD card in a computer, delete `dashwheel/pairing.txt` and `dashwheel/paired` on its boot partition, put it back and start the Pi: it shows a new code, even on a read-only card. *Forget* on the head unit asks first.

> Keep `pairing.txt` private: anyone who has it can stream to your screen while on the same hotspot.

## 4. Settings on the head unit

**Settings → Display → Second screen**:

| Setting | Choices |
|---|---|
| **What it shows** | Off, **Cluster**, or **An app** (rooted units on Android 10 or 11) |
| **Pages** (cluster) | Speed, Media, Directions, Readings: pick which and in what order |
| **Page board** | Lay out each page: *One*, *Big + 1*, *Big + 2*, *Halves*, *Three* or *Four*. Tap a widget on the live preview to swap it (including the **3D map** or **an app from a dashboard tile**, such as Google Maps), then pick its design. The second screen turns to the page you edit. *Back to the original page* resets it |
| **Sharp picture** | On: the head unit draws the cluster and streams it. Off: the Pi draws a simpler cluster from the readings, using almost no Wi-Fi |
| **App on the screen** | The app shown in *An app* mode |
| **Rear-seat screen** | The driver can't see it: video apps may play while driving |
| **Picture height** | 480, 720 or 1080; lower is lighter on the phone's Wi-Fi |
| **Steering-wheel keys** | *Learn a key*: press the wheel button that should turn the cluster's page. *Forget the keys* clears them |
| **Media keys turn pages** | A long press on next / previous turns the cluster's page |
| **Swipe the bar to turn pages** | A sideways swipe on the launcher's bar turns the cluster's page |
| **Background** | Black (default), Dark or Light; **Follow day and night** makes it light by day |
| **Turn the picture upside down** | For a screen mounted the other way up; the Pi turns everything, its logo included, in the display hardware |
| **Day / night brightness** | A backlight level for each (night = headlights on or sun down). Shown once a Pi wired to the monitor's brightness buttons has linked; also the *Second screen light* widget |
| **Import a pairing file** | `pairing.txt` from a USB stick |

The status line says what's happening: *Looking for the second screen*, *Connected to …*, *Streaming the picture · N kbit/s*, or *Sending readings; the screen draws the cluster*.

For keys to work while another app is in front, Dashwheel's **accessibility service** must be on. If it was on before this feature arrived, turn it off and on again: Android grants key filtering only when the service is switched on.

## 5. Settings file on the Pi

`dashwheel/display.conf` on the boot partition (see `tools/pi/display.conf.example`). Every line is optional:

```ini
name=Dashwheel display        # the name the head unit shows
#overscan=5                   # % cropped per edge on composite monitors (0 for HDMI)
#width=720                    # force a size when the monitor reports none
#height=576
#sink=kms                     # kms = straight to the screen; auto = a desktop window (testing)
#video_pipeline=fdsrc fd=0 ! h264parse ! v4l2h264dec ! kmssink sync=false
#read_only=manual             # keep the card writable after pairing
#brightness_up_gpio=17        # the monitor's own brightness buttons, see below
#brightness_down_gpio=27
```

**Brightness buttons:** most 7" HDMI boards have a keypad with brightness + / -. Wire each button to a Pi GPIO through a divider (the buttons sit at about 4.6 V: 220 Ω from the button, 14.7 kΩ to ground) and set the two GPIOs above. The head unit then presses them to reach its day and night levels.

**Your own start-up logo:** put a PNG named `splash.png` in `dashwheel/` on the boot partition (transparent background, about 300 to 600 px wide), then run the installer again. It shows from power-up until the first picture, and while the Pi waits for the head unit.

## Troubleshooting

| Problem | Try |
|---|---|
| Nothing on the monitor | `journalctl -u dashwheel-display -f`. Check `cat /sys/class/drm/card*-HDMI-A-1/modes` lists a size (the first line is used) |
| *Looking for the second screen* forever | Both devices on the hotspot? Did you add the hotspot with `add-wifi.sh`? Some phones isolate hotspot clients ("client isolation" / "AP isolation"): turn it off. Check `avahi-browse -rt _dashwheel-display._tcp` from another Linux machine |
| Stuttering video | Wi-Fi. Use 5 GHz on a 3B+, lower the picture height, or turn *Sharp picture* off |
| Random reboots / lightning bolt | Undervoltage: `vcgencmd get_throttled` must be `0x0`. Better converter, shorter thicker cable |
| *Apps on the second screen need a rooted head unit on Android 10 or 11* | *An app* mode can't work on this unit: put the app in a dashboard tile and copy it to a cluster page with the page board instead (needs PMPatch3) |
| *This screen can only draw the cluster from readings* | The head unit's encoder is busy (dash cam, screen recorder) or missing |
| Decoder check | Stop the service, then `gst-launch-1.0 videotestsrc num-buffers=100 ! x264enc ! h264parse ! v4l2h264dec ! kmssink` (needs `gstreamer1.0-plugins-ugly` for `x264enc`) |

## Trying it on a computer

With GStreamer installed (`gst-libav` for the software decoder):

```sh
mkdir -p /tmp/dw && printf 'sink=auto\nwidth=1024\nheight=600\n' > /tmp/dw/display.conf
display/build/install/dashwheel-display/bin/dashwheel-display --config /tmp/dw
```

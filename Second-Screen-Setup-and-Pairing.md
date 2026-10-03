# Second screen: Pi setup and pairing

Part of [[Second Screen (Raspberry Pi)]]. Wire it first: [[Second Screen Hardware and Wiring]].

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
| `--overlay` | Make the SD card read-only. **Pair first**: the pairing is kept on the boot partition |

What the installer does: installs a Java runtime and GStreamer (with the Pi's hardware decoder), puts the service in `/opt/dashwheel-display`, adds the `dashwheel-display` systemd service (it takes the console screen, tty1), advertises `_dashwheel-display._tcp` with Avahi, keeps HDMI on, turns off console blanking and boot text, and creates the pairing code.

**To update**, run the same commands again. Settings and the pairing are kept.

## 3. Pair (once)

1. After the reboot, the monitor shows a **QR code**.
2. In **Dashwheel Companion** on the phone, tap **Pair a car** and scan the code on the monitor (the phone's camera app works too). Confirm **Send to the car**. The phone passes the code to the head unit over the phone link, so **the head unit must be linked to the phone at that moment**.
3. The head unit connects within a few seconds. The QR code leaves the idle screen once a head unit has used it.
4. Only now, if you want a read-only card: `sudo ./pi/install.sh ./dashwheel-display --overlay` (plus the flags you used before).

**Without the phone app:** the code is also in `dashwheel/pairing.txt` on the SD card's boot partition (readable from any computer). Copy it to a USB stick and use **Import a pairing file** in the head unit's second-screen settings.

**New pairing:** delete `dashwheel/pairing.txt` (and `dashwheel/paired`), reboot, pair again.

> Keep `pairing.txt` private: anyone who has it can stream to your screen while on the same hotspot.

## 4. Settings on the head unit

**Settings → Display → Second screen**:

| Setting | Choices |
|---|---|
| **What it shows** | Off, **Cluster**, or **An app** |
| **Pages** (cluster) | Speed, Media, Directions, Readings: pick which and in what order |
| **Sharp picture** | On: the head unit draws the cluster and streams it. Off: the Pi draws a simpler cluster from the readings, using almost no Wi-Fi |
| **App on the screen** | The app shown in *An app* mode |
| **Rear-seat screen** | The driver can't see it: video apps may play while driving |
| **Picture height** | 480, 720 or 1080; lower is lighter on the phone's Wi-Fi |
| **Steering-wheel keys** | *Learn a key*: press the wheel button that should turn the cluster's page. *Forget the keys* clears them |
| **Media keys turn pages** | A long press on next / previous turns the cluster's page |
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
```

## Troubleshooting

| Problem | Try |
|---|---|
| Nothing on the monitor | `journalctl -u dashwheel-display -f`. Check `cat /sys/class/drm/card*-HDMI-A-1/modes` lists a size (the first line is used) |
| *Looking for the second screen* forever | Both devices on the hotspot? Some phones isolate hotspot clients ("client isolation" / "AP isolation"): turn it off. Check `avahi-browse -rt _dashwheel-display._tcp` from another Linux machine |
| Stuttering video | Wi-Fi. Use 5 GHz on a 3B+, lower the picture height, or turn *Sharp picture* off |
| Random reboots / lightning bolt | Undervoltage: `vcgencmd get_throttled` must be `0x0`. Better converter, shorter thicker cable |
| *This screen can only draw the cluster from readings* | The head unit's encoder is busy (dash cam, screen recorder) or missing |
| Decoder check | Stop the service, then `gst-launch-1.0 videotestsrc num-buffers=100 ! x264enc ! h264parse ! v4l2h264dec ! kmssink` (needs `gstreamer1.0-plugins-ugly` for `x264enc`) |

## Trying it on a computer

With GStreamer installed (`gst-libav` for the software decoder):

```sh
mkdir -p /tmp/dw && printf 'sink=auto\nwidth=1024\nheight=600\n' > /tmp/dw/display.conf
display/build/install/dashwheel-display/bin/dashwheel-display --config /tmp/dw
```

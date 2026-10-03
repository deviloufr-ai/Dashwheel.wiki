# Second screen: how it works

Part of [[Second Screen (Raspberry Pi)]]. For developers and the curious.

## The two outputs

```
                         ┌──────────── head unit (Dashwheel) ────────────┐
 cluster widgets ──► ClusterPresentation ─┐                              │
 an app's stack ───► am display move-stack ┤► private VirtualDisplay ──► H.264 encoder (MediaCodec)
                                           │      (StreamDisplay)         │
 OBD / media / nav ──► ClusterFeed ────────┼──────────────────────────────┤
                         └─────────────── DisplayLink (SecureChannel) ────┘
                                              │ TCP 47811 over the phone's hotspot
                         ┌──────────── Raspberry Pi (display/) ──────────┐
                         │ DisplayServer ─► video: gst-launch fdsrc ! h264parse ! v4l2h264dec ! kmssink
                         │              └► data:  Painter draws a plain cluster ─► rawvideoparse ! kmssink
                         └───────────────────────────────────────────────┘
```

- **Video (sharp picture).** `StreamDisplay` creates a private virtual display whose surface is the input of a hardware **H.264** encoder (`MediaCodec`, surface input, key frame every 2 s). The cluster is an Android `Presentation` on that display (`ClusterPresentation`, the same widgets as the dashboard); in *An app* mode the app's task stack is moved there with `am display move-stack` (root shell), the same way tiles park windows. The Pi pipes the stream into GStreamer, which decodes in hardware on the VideoCore and shows it with KMS, no desktop or browser.
- **Data (fallback).** When the encoder can't be had (another app holds it) or *Sharp picture* is off, the head unit sends only readings (`ClusterFeed`, throttled to one message per 200 ms with a 5 s heartbeat). The Pi draws a plain cluster itself (`Painter`) and feeds raw frames to the screen at 5 fps.

## Picture size and bit rate

- The stream size follows the monitor's own size (read from DRM on the Pi), capped by the chosen height (480 / 720 / 1080) and by the Pi's decoder (1920×1080), rounded to multiples of 16.
- Default **2.5 Mbit/s at 720p**. The Pi reports shown and dropped frames; the head unit lowers the bit rate when frames drop, down to 600 kbit/s (still a legible cluster at 720p), and raises it back when the link recovers.

## Finding the Pi

In order:
1. **DNS-SD**: the Pi advertises `_dashwheel-display._tcp` through Avahi.
2. The **last address** it answered on.
3. A **scan of the hotspot's subnet** (Android 11+ randomises the hotspot range).

## Pairing and security

- The Pi creates a random secret on first start and shows it as a QR code `dashwheel://display?…` (also saved as `dashwheel/pairing.txt` on the boot partition).
- The companion app scans it and sends it to the head unit over the [phone link](Phone-Link-and-Companion), or the head unit imports the file from USB.
- Every connection uses the same `SecureChannel` as the phone link (module `link/`): both sides prove they hold the secret (HMAC over the handshake), agree fresh keys with ephemeral ECDH P-256, and encrypt every frame with AES-256-GCM. The Pi is the server.

## Rules

- **Video apps while moving:** an app classed as video (category or a known list) is blocked while the car moves, unless the screen is marked *Rear-seat screen*.
- **Page keys:** learnt key codes (`ClusterKeys`) turn the cluster's page, through the accessibility service's key filter when another app is in front. Optionally a long press on media next / previous does it too.
- **OBD:** the OBD link stays connected while the second screen shows readings, even with the dashboard in the background.

## Files

| Where | What |
|---|---|
| `app/.../SecondScreenController.kt` | Runs the link, picks video or data, moves app stacks |
| `app/.../SecondScreenModel.kt` | Pure rules: output choice, page order, stream size, bit-rate adaptation, subnet scan (unit-tested in `SecondScreenRulesTest`) |
| `app/.../SecondScreenPane.kt`, `SecondScreenStore.kt` | Settings → Display → Second screen |
| `app/.../StreamDisplay.kt` | Virtual display → H.264 encoder |
| `app/.../ClusterPresentation.kt`, `ClusterScreen.kt`, `ClusterFeed.kt`, `ClusterKeys.kt` | The cluster, its readings and keys |
| `app/.../DisplayLink.kt` | Discovery, connection, framing |
| `display/` | The Pi's JVM service: `DisplayServer`, `DisplayPairing`, `DisplayConfig`, `ScreenMode`, `Pipelines`, `GstProcess`, `VideoSink`, `Painter`, `Screen` |
| `tools/pi/` | `install.sh`, systemd unit, Avahi service, `display.conf.example`, the setup README |
| `companion/.../MainActivity.kt` | *Pair a car*: scans the Pi's code and hands it to the head unit |

## Roadmap ideas

- Test in the car with the K706 encoder and the 7" dash panel.
- Automatic brightness (light sensor, OSD key presses).
- Read-only card by default once pairing is done.
- More cluster pages (car care, tyres, the reverse view on the second screen).

# Troubleshooting

## Install and updates
- **App not installed** on update: the installed copy was signed with another key. Uninstall once, reinstall.
- **Update never shows:** check the unit has internet; ⋮ → *Check for updates*.

## OBD
1. Pair the adapter in Android's Bluetooth settings first.
2. Allow Bluetooth when asked.
3. Its name must contain `OBD`, `ELM` or `327`.
4. An ELM327 takes one connection: unpair it from the phone or the unit's own Bluetooth app if they grab it.
5. The fault-codes tile shows the adapter's raw replies: include them in an issue.

## Media, directions, notifications empty
Grant **Notification access** to Dashwheel (one switch covers all three). Start playback or navigation so there's a notification to read.

## Split screen, keys, typing from the phone
Turn on **Settings → Accessibility → Dashwheel**. After an update that added key features, turn it off and on again.

## A tile with an app inside is black
Wait ~10 s: a watch reopens it. Apps that block screen capture always show black. Check Settings → Advanced → *System permissions* says *Granted* ([[Root and PMPatch3]]).

## The unit's top bar shows over Maps
Settings → Display → *The head unit's top bar* → *Hide it over app windows* (opt-in: it misplaced windows on some units).

## Second screen
See [Second Screen Setup and Pairing](Second-Screen-Setup-and-Pairing#troubleshooting).

## Logs
From a computer on the same network as the unit: `adb connect <unit-ip>:5555` (or the unit's own port), then `adb logcat -s <Tag>`. Useful tags: `Obd`, `EmbeddedApp`, `DockShell`, `RomPopups`, `HeadUnitPhone`, `SecondScreen`, `DisplayLink`, `StreamDisplay`.

Still stuck? [Open an issue](https://github.com/deviloufr-ai/Dashwheel/issues) with your unit model, firmware, Dashwheel version and what you see.

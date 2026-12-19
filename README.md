# AXiS

Your phone as an expressive MIDI controller. Tilt it, twist it, shake it, turn it to face north, east, south or west, or hold it screen-down and play without touching the screen. Every movement can be mapped to any MIDI parameter, on anything that takes MIDI.

By **L'Cronx**. Licence: [PolyForm Noncommercial 1.0.0](LICENSE).

**Status:** 0.1.12 (pre-release). Bluetooth MIDI tested on an Akai Force (3.9.1) with an Android phone, 2026-12-19.

## Features

- **Movements:** tilt forward / back / left / right (each its own control, or both ways on one), tilt any way, twist like a dial, shake amount, shake hits, spin speed, pushes, compass heading, turn left / right, facing north / east / south / west, lift (air pressure), hand over the phone, light level and mic level.
- **L'Cronx plugin presets:** 112 presets for L'Cronx synths, drum machines and effects. Each movement sends its own CC from 20 up on channel 16 and shows the plugin parameter it is meant for (e.g. TILT FWD/BACK → ZYNTH2 CUTOFF). LXRXXL BAZZLINE, LXRXXL ZYNTH and ZYNTH2 move straight away with no MIDI Learn (they send the plugins' own NRPN numbers); the others are linked once per project with the Force's MIDI Learn and SEND ONE. Full list in [docs/MIDI_MAP.md](docs/MIDI_MAP.md).
- **Channels:** nothing uses MIDI channel 1 except the presets made to play the Force's own pitch bend, mod wheel, breath, expression, foot, pressure and sustain. Everything else is on channel 16 (drums on 10).
- **Screen-down playing (FACE-DOWN):** turn the phone over in your hand and motion switches on by itself (it buzzes), with rest set from how you hold it. Turn it back up and motion stops. While the phone is screen-down every touch on the screen is ignored, so a palm on the glass can never press a control or change a setting. Screen-down is never a control itself: it sends nothing.
- **Full control over each movement:** sensitivity, rise speed, fall speed, dead zone, lowest and highest value, curve (linear, exp, log, S) and invert per mapping. Per preset: tilt, twist and turn angles, shake sensitivity, shake fade-out, hit force, time between hits, and spin, push and lift ranges.
- **Sends:** CC, 14-bit CC, NRPN, pitch bend, notes, channel pressure and program change. **Every mapping has its own MIDI channel (1-16)**, so nothing goes out on all channels.
- **Touch controls:** faders, knobs, X/Y pads, buttons (momentary or on/off), drum pads and live motion meters. You place every control yourself: drag to move, drag the corner to resize, or type exact positions.
- **Presets:** save as many as you like, plus a factory bank of 57 presets. Share a preset by copying and pasting it into a message.
- **SEND ONE:** sends only one mapping for 2 seconds so MIDI Learn picks the right one.
- **Start-up setup:** pick where MIDI goes, connect, then test each movement.
- **Connections (wireless only, nothing to install on the other device):**
  - **Bluetooth MIDI:** the phone shows up as a Bluetooth MIDI device for the Akai Force / MPC, synths, computers and iPads. Pair it from the other device's Bluetooth list.
  - **Network MIDI (Wi-Fi):** to computers and iPads (rtpMIDI on Windows, Audio MIDI Setup on a Mac, anything with Apple network MIDI).
  - **AXiS LINK (optional):** Wi-Fi straight into an Akai Force / MPC. Only this needs the AXiS receiver add-on on the Force (MockbaMod); Bluetooth needs nothing.
- **Mouse mode (Android 9+):** the phone becomes a Bluetooth mouse: touchpad, LEFT and RIGHT click, scroll strip, and AIR (move the pointer by turning the phone).
- **Safety:** AXiS only talks to devices on your home Wi-Fi and ignores everything else. Bluetooth is off until you switch it on, and nothing a Bluetooth device sends to the phone is used. USB is not used.

## Install

- **Android:** download `AXiS-<version>-android.apk` from [Releases](https://github.com/sunskiefer/AXiS/releases) and open it on the phone. Allow installing from that app when Android asks.
- **iPhone / iPad:** not available.
- **AXiS receiver (optional, Wi-Fi into a Force / MPC with MockbaMod):** `AXiS-receiver-<version>-mpc-armv7.zip` from Releases, see its README.txt.

## Guides

- [docs/USER_GUIDE.md](docs/USER_GUIDE.md): how to use AXiS
- [docs/MAKING_PRESETS.md](docs/MAKING_PRESETS.md): how to build, save, share and link your own presets
- [docs/MIDI_MAP.md](docs/MIDI_MAP.md): every CC, note and channel each control, movement, mode and factory preset sends

## Credits

- Font: Nunito by The Nunito Project Authors, SIL Open Font License 1.1 ([assets/fonts/OFL-Nunito.txt](assets/fonts/OFL-Nunito.txt)).
- Built with Flutter. Third-party packages (`path_provider`, `multicast_dns`) belong to their authors under their own licences.
- The source code is not published. This repository holds the app's releases and its documentation.

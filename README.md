<img src="img/icon.png" width="96" alt="AXiS icon">

# AXiS

Your phone as an expressive MIDI controller. Tilt it, twist it, shake it, turn it to face north, east, south or west, or hold it screen-down and play without touching the screen. Every movement can be mapped to any MIDI parameter, on anything that takes MIDI.

By **L'Cronx**. Licence: [PolyForm Noncommercial 1.0.0](LICENSE).

**Status:** 0.1.15. Fully tested on an Akai Force (3.9.1) with an Android phone, 2026-12-19.

<p>
<img src="img/01-main.jpg" width="19%" alt="Main screen with a L'Cronx plugin preset">
<img src="img/03-motion.jpg" width="19%" alt="MOTION: every movement with its ON / OFF button">
<img src="img/04-sensors.jpg" width="19%" alt="SENSORS: every movement live">
<img src="img/05-presets-lcronx.jpg" width="19%" alt="PRESETS: L'Cronx plugin presets">
<img src="img/10-connect.jpg" width="19%" alt="CONNECT: Bluetooth MIDI">
</p>
<p>
<img src="img/02-edit.jpg" width="19%" alt="EDIT: move and resize controls">
<img src="img/06-presets-live.jpg" width="19%" alt="PRESETS: live">
<img src="img/07-presets-xy.jpg" width="19%" alt="PRESETS: pads and XY">
<img src="img/08-presets-compass.jpg" width="19%" alt="PRESETS: shake and compass">
<img src="img/09-presets-filter.jpg" width="19%" alt="PRESETS: filter">
</p>

**Contents**

1. [What you need](#1-what-you-need)
2. [Install](#2-install)
3. [First start: SETUP](#3-first-start-setup)
4. [Connect to an Akai Force or MPC over Bluetooth](#4-connect-to-an-akai-force-or-mpc-over-bluetooth)
5. [Other connections](#5-other-connections)
6. [Every screen, button by button](#6-every-screen-button-by-button)
7. [The movements](#7-the-movements)
8. [The L'Cronx plugin presets](#8-the-lcronx-plugin-presets)
9. [Make your own presets](#9-make-your-own-presets)
10. [Troubleshooting](#10-troubleshooting)
11. [Safety](#11-safety)
12. [Credits](#12-credits)

More detail: [user guide](docs/USER_GUIDE.md) · [making presets](docs/MAKING_PRESETS.md) · [every CC, note and channel](docs/MIDI_MAP.md) · [changelog](CHANGELOG.md)

---

## 1. What you need

- An **Android phone** (Android 9 or newer for mouse mode). There is no iPhone / iPad version.
- Something that takes MIDI: an **Akai Force or MPC**, a synth with Bluetooth MIDI, a computer or an iPad.
- Nothing has to be installed on the other device for Bluetooth MIDI or network MIDI.

## 2. Install

1. On the phone, open [Releases](https://github.com/sunskiefer/AXiS/releases) and download `AXiS-<version>-android.apk`.
2. Open the downloaded file. Android asks whether your browser or file manager may install apps: allow it, then press **Install**.
3. Open **AXiS**. It asks for Bluetooth permission the first time you switch Bluetooth MIDI on, and for the microphone only if you use the MIC LEVEL movement.

**Updating:** install the newer apk over the old one. Your own presets are kept. Android will not install an older version over a newer one: to go back, uninstall first (that removes your own presets, so COPY the ones you want to keep and paste them into a note).

## 3. First start: SETUP

AXiS opens with SETUP. You can run it again any time from **MENU > SETUP AGAIN**.

1. **Where to send MIDI.** Switch on what you use:
   - **BLUETOOTH MIDI:** Force, MPC, synths, computers. You pair from the other device.
   - **NETWORK MIDI (WI-FI):** computers and iPads.
   - **AXiS LINK (WI-FI):** optional, Wi-Fi straight into a Force / MPC that has the AXiS receiver add-on.
2. **Connect.** For Bluetooth, pair the phone from the other device (section 4). For network MIDI, AXiS lists the sessions it finds on your Wi-Fi: tap one.
3. **How motion turns on.** Pick one (you can change it per preset later):
   - **FACE-DOWN:** turn the phone screen-down and motion is on. No touching the screen.
   - **HOLD:** motion is on only while you hold the HOLD tile.
   - **LATCH:** tap once to start, again to stop.
   - **ALWAYS ON.**
4. **Test.** Press **ZERO** while holding the phone the way you will play, then tilt forward, back, left and right until each tile says OK. **SEND TEST NOTE** sends a C3 to everything connected.

## 4. Connect to an Akai Force or MPC over Bluetooth

Do this once. After that the Force recognises the phone.

**On the phone**

1. Open AXiS, **MENU > CONNECT**, and press the Bluetooth button so it reads **BLUETOOTH ON**.
2. Stay on that screen. Keep **mouse mode off** while pairing.

**On the Force / MPC**

3. **Preferences > Bluetooth**, switch Bluetooth **ON**, select your phone's name and pair it.
4. If the phone shows a pairing request (as a pop-up or in the notification bar), tap **Pair** straight away.

**Check it on the phone.** The Bluetooth line in CONNECT should read:

> connected · paired: YES · found MIDI on the phone: YES · switched MIDI on: YES · delivered (a number that goes up)

| Line says | Meaning |
|---|---|
| visible as a Bluetooth MIDI device | The phone is ready; nothing has connected yet. |
| connected | A device is linked to the phone. |
| paired: YES / NO / PAIRING NOW | Whether the pairing has finished. It must reach YES for the device to recognise the phone next time. |
| found MIDI on the phone: YES | The device has found AXiS's MIDI. If NO, it is linked but not listening. |
| switched MIDI on: YES | The device is now taking MIDI from AXiS. |
| delivered | How many packets the phone has sent. |
| asked to look again | How many times AXiS has told the device to look for its MIDI again (it does this by itself, up to 3 times per connection). |

**Back on the Force / MPC**

5. **Preferences > MIDI / Sync > Input Ports.** Find the row named after your phone with "Bluetooth" at the end:
   - **TRACK** on: the phone can be picked as a track's MIDI input. Needed for everything.
   - **CONTROL** on: the phone's messages reach MIDI Learn. Needed only for presets you link with MIDI Learn.
   - **GLOBAL** off.
6. On the track you want to play, open its MIDI routing and set **INPUT PORT** to the phone, **INPUT CHANNEL** to **Any**, and **MIDI MONITOR** to **In**.
7. In AXiS press **SEND TEST NOTE**. The track should play.

**Keep in mind**

- The Force can only see the phone while AXiS is open with **BLUETOOTH ON**. A phone on its own does not offer Bluetooth MIDI, which is why the phone's own Bluetooth settings say "An app is needed to use this device".
- Always pair **from the Force**, not from the phone's Bluetooth settings.
- There should be **one** tile for your phone on the Force's Bluetooth page. If there are two, remove both, unpair the Force on the phone, and pair once again.

## 5. Other connections

**Network MIDI (Wi-Fi) to a computer or iPad**

- **Windows:** run rtpMIDI and make a session.
- **Mac:** Audio MIDI Setup > MIDI Studio > Network, make a session and switch it on.
- In AXiS: **MENU > CONNECT > NETWORK MIDI > SEARCH**, then tap the session. Or type the computer's address and press **CONNECT**. **DISCONNECT** ends it.

**AXiS LINK (optional): Wi-Fi straight into a Force / MPC**

Only for a Force or MPC running MockbaMod. Install `AXiS-receiver-<version>-mpc-armv7.zip` from Releases (see its README.txt), switch on the input **AXiS** in Preferences > MIDI / Sync, then switch on **AXiS LINK** in CONNECT. Bluetooth MIDI does not need this.

## 6. Every screen, button by button

### Main screen

- **Top bar**
  - **Preset name:** tap it to open PRESETS.
  - **BT / NET / LINK:** white when that connection is up.
- **The page:** your controls (faders, knobs, pads, meters). If the preset has more than one page, tap the page tabs to change page.
- **Bottom bar**
  - **HOLD / LATCH / FACE-DOWN / MOTION:** the way motion turns on for this preset. HOLD: press and move. LATCH: tap on, tap off. FACE-DOWN: shows TURN OVER until the phone is screen-down. MOTION (ALWAYS ON): opens MOVEMENT TUNING.
  - **FREEZE:** keeps the last values and stops sending motion until you press it again.
  - **ZERO:** how you hold the phone now becomes "rest".
  - **EDIT:** change the page (below).
  - **MOUSE:** mouse mode (below).
  - **MENU:** everything else.

**Playing screen-down.** With FACE-DOWN, turn the phone over in your hand: it buzzes, takes rest from how you hold it, and motion is on. While it is screen-down the screen is locked (SCREEN LOCKED) so your palm cannot press anything. Turn it face-up to stop. Screen-down never sends MIDI by itself.

### EDIT bar (after pressing EDIT)

- **ADD:** pick FADER, KNOB, X/Y PAD, BUTTON, DRUM PAD or MOTION METER, then tap where it goes.
- **Drag** a control to move it, **drag its corner** to resize it, **tap** it to open its settings.
- **PAGES:** add, rename, order and delete pages.
- **MOTION:** opens the MOTION screen.
- **SAVE:** save the preset.
- **DONE:** leave edit mode.

### Control settings (tap a control in EDIT)

- **DUPLICATE / DELETE.**
- **NAME:** the label on the control.
- **TYPE:** fader, knob, X/Y pad, button, drum pad or motion meter. Buttons: **MOMENTARY** (on while pressed) or **ON / OFF**.
- **SENDS:** what MIDI it sends, with the same choices as a movement (below).
- **PLACE:** exact position and size, if you prefer typing to dragging.

### MENU

| Button | Opens |
|---|---|
| PRESETS | load, save, share |
| MOTION | which movement sends what |
| MOVEMENT TUNING | angles, speeds, shake, how motion turns on |
| CONNECT | Bluetooth MIDI, network MIDI, AXiS LINK |
| SENSORS | every movement, live |
| PAGES | add, rename, order |
| SETUP AGAIN | the start-up setup and test |
| HELP | a short guide inside the app |

### PRESETS

- **MY PRESETS / FACTORY:** switch between your own presets (no limit) and the built-in bank. Tap a preset to load it.
- **SAVE:** stores the current preset under a name. Saving a changed factory preset makes your own copy.
- **COPY:** puts the loaded preset on the clipboard as text, to paste into a message.
- **PASTE:** imports a preset someone sent you.
- **NAME / DEL** (on your own presets): rename or delete.

### MOTION

The list of movements in this preset. Each row shows the movement, the parameter it is meant for, what it sends, and a live OUT bar.

- **ON / OFF** (the big button on the right of each row): ON sends, OFF sends nothing. The other movements keep going. Use it to play with only some of a preset's movements.
- **Tap the rest of a row** to open that movement's settings.
- **ADD MOVEMENT:** pick a movement to add. It starts on the next free CC from 20, channel 16.
- **TUNING:** opens MOVEMENT TUNING.

### A movement's settings

- **SEND ONE:** sends only this movement for about 2 seconds, so MIDI Learn on your device picks the right one.
- **DELETE.**
- **MEANT FOR:** a name for the parameter it should drive, e.g. "ZYNTH2 CUTOFF". Shown in the app only.
- **MOVEMENT:** which phone movement it is, with a live bar.
- **SENDS:** the type (CC, 14-BIT CC, NRPN, PITCH BEND, NOTE, PRESSURE or PROGRAM), the **CHANNEL** (1-16) and the number.
- **RESPONSE**
  - **LOWEST / HIGHEST VALUE:** the range it sends.
  - **CURVE:** linear, exp, log or S. **INVERT** flips it.
  - **SENSITIVITY:** how far you move for the full range.
  - **RISE SPEED:** how fast it follows you. **FALL SPEED:** how fast it settles back. Lower both for a snappier feel.
  - **DEAD ZONE:** small moves around rest are ignored.
  - **NOTE ON AT / VELOCITY:** for notes.

### MOVEMENT TUNING (for the whole preset)

- **HOW MOTION TURNS ON:** FACE-DOWN, HOLD, LATCH or ALWAYS ON, and whether values go back to rest when motion turns off.
- **TILT AND TWIST:** the angles that give the full value.
- **COMPASS:** the turn angle for the full value.
- **SHAKE AND HITS:** shake sensitivity, shake fade-out, hit force, time between hits.
- **SPIN, PUSH, LIFT:** their ranges.

### CONNECT

- **MIDI SENT > SEND TEST NOTE:** a C3 to every connection.
- **BLUETOOTH MIDI:** the on/off button and the status line explained in section 4.
- **NETWORK MIDI (WI-FI):** SEARCH, the address box, CONNECT, DISCONNECT.
- **AXiS LINK:** on/off for the optional Wi-Fi receiver.

### SENSORS

Every movement as a live bar, plus the raw sensor numbers. **ZERO** sets rest. Use it to see what the phone can sense (not every phone has every sensor).

### PAGES

**ADD PAGE**, then per page: **▲** moves it up, **NAME** renames it, **DEL** deletes it (a preset keeps at least one page).

### MOUSE (Android 9 or newer)

Turns the phone into a Bluetooth mouse for devices that support one.

- **TOUCHPAD:** drag to move the pointer, tap to click.
- **LEFT / RIGHT:** tap to click, hold to drag.
- **SCROLL:** the strip on the right.
- **AIR:** move the pointer by turning and tipping the phone.
- **POINTER SPEED.**
- First time: **MAKE VISIBLE**, then pair from the other device. Later, **PAIRED DEVICES** reconnects.

An Akai Force on 3.9.1 has no mouse pointer, so mouse mode does nothing there. Not every Android phone allows it; the screen says so if yours doesn't.

## 7. The movements

- **TILT:** forward, back, left, right (each from 0); forward/back and left/right on one control (centre at rest); tilt any way.
- **TWIST:** turning the phone flat like a dial: both ways, left only, right only.
- **SHAKE:** shake amount, shake hit (a trigger), spin speed.
- **PUSH:** quick moves left/right, forward/back, up/down.
- **COMPASS:** heading all the way round; turn left / right from where you pressed ZERO; facing north, east, south or west.
- **OTHER:** lift (air pressure, on phones that have it), hand over the phone, light level, mic level.

Screen-down is not a movement and never sends anything. It only lets you hold the phone without touching the screen.

## 8. The L'Cronx plugin presets

**MENU > PRESETS > FACTORY** has 112 presets for L'Cronx synths, drum machines and effects. Each one names the plugin parameter every movement is meant for, and they are on as soon as you load them (FREEZE stops them).

| Plugin | How the knobs get linked | Plugin version needed |
|---|---|---|
| LXRXXL BAZZLINE | Directly: load the preset and move. No MIDI Learn. | 0.2.11 or newer |
| LXRXXL ZYNTH | Directly, no MIDI Learn. | 0.2.3 or newer |
| ZYNTH2 | Directly, no MIDI Learn. | 0.2.1 or newer |
| All other L'Cronx plugins | Once per project with MIDI Learn (below). | any |

**Directly** means the preset sends the plugin's own parameter numbers. Older versions of those three plugins had MIDI control switched off and do not respond: update the plugin.

**With MIDI Learn** (the other plugins, and any synth or plugin from anyone):

1. On the Force, switch **CONTROL** on for the phone's row in Preferences > MIDI / Sync.
2. Open **MIDI Learn** on the Force and touch the parameter.
3. In AXiS, **MENU > MOTION**, open that movement and press **SEND ONE**.
4. Repeat for each movement. The Force keeps the links with the project.

The full list of presets, parameters, CC numbers and channels is in [docs/MIDI_MAP.md](docs/MIDI_MAP.md).

**Channels.** Nothing uses MIDI channel 1 except the presets made to play the Force's own pitch bend, mod wheel, breath, expression, foot, pressure and sustain. Everything else is on channel 16, drums on 10.

## 9. Make your own presets

The short version. The full guide, with the preset text format, is [docs/MAKING_PRESETS.md](docs/MAKING_PRESETS.md).

1. **Start from something.** MENU > PRESETS > FACTORY > **Blank (make your own)**, or load the factory preset closest to what you want.
2. **Pick a channel.** New movements and controls start on channel 16. Leave channel 1 alone unless you mean to play the Force's own wheels and pedals. With several plugins in one project, give each its own channel.
3. **Add movements.** MENU > MOTION > **ADD MOVEMENT**, pick the movement, then set MEANT FOR, the type, channel and number, and the response. Move the phone and watch the bars.
4. **Add controls.** **EDIT > ADD**, pick a control, tap where it goes. Drag to move, drag the corner to resize, tap to set its name and what it sends. Add a MOTION METER per movement so you can see what each one is doing.
5. **Choose how motion turns on.** MENU > MOVEMENT TUNING: HOLD, LATCH, FACE-DOWN or ALWAYS ON, and the ranges.
6. **Save.** **SAVE**, type a name. It appears under MY PRESETS.
7. **Link it** to your synth or plugin with MIDI Learn and **SEND ONE** (section 8).
8. **Share it.** MENU > PRESETS > **COPY**, paste the text into a message. The other person copies it and presses **PASTE**.

**Good habits**

- One plugin, one channel. Start CCs at 20 and count up.
- Avoid CCs that already have a job: 0 and 32 (bank select), 1 (mod wheel), 6, 38 and 96-101 (data entry, NRPN/RPN), 7 (volume), 10 (pan), 11 (expression), 64-69 (pedals), 120-127 (all notes off and similar).
- Fill in MEANT FOR on every movement, so anyone who loads your preset knows what to link it to.
- If a preset feels slow, lower RISE SPEED and FALL SPEED on its movements. If it feels jumpy, raise them or widen the DEAD ZONE.

## 10. Troubleshooting

| What happens | What to do |
|---|---|
| The Force does not list the phone | AXiS must be open with BLUETOOTH ON in MENU > CONNECT. The phone's own Bluetooth screen is not enough. |
| The phone says "An app is needed to use this device" | Normal. Pair from the Force, with AXiS open. |
| The Force stays on "Pairing" | Look for a pairing request on the phone (pop-up or notification bar) and tap Pair. |
| Pairing fails every time | One side still holds an old pairing. Remove the phone on the Force, unpair the Force on the phone, switch Bluetooth off and on at both ends, pair again. |
| Two tiles for the phone on the Force | Remove both, unpair on the phone, pair once with mouse mode off. |
| Connected, but found MIDI on the phone: NO | Wait about 10 seconds: AXiS asks the Force to look again by itself. If it stays NO, remove the pairing on both sides and pair again. |
| SEND TEST NOTE plays nothing | On the track: INPUT PORT = the phone, INPUT CHANNEL = Any, MIDI MONITOR = In. In Preferences > MIDI / Sync, TRACK must be on for the phone's row. |
| Notes play but knobs do not move | For LXRXXL BAZZLINE, LXRXXL ZYNTH and ZYNTH2: update the plugin (section 8). For anything else: link each movement with MIDI Learn and SEND ONE, with CONTROL on for the phone's row. |
| A preset sends nothing | Check FREEZE is off, the movement's ON / OFF button in MENU > MOTION is ON, and (for HOLD / LATCH / FACE-DOWN presets) that motion is switched on. |
| The connection drops when you leave the app | AXiS offers Bluetooth MIDI while it is open in front. Keep it open while you play. |
| Mouse mode shows no pointer on the Force | Force 3.9.1 has no mouse pointer. |

## 11. Safety

AXiS only talks to devices on your home Wi-Fi (addresses 192.168.x.x, 10.x.x.x, 172.16-31.x.x) and ignores everything else. It runs no server. Bluetooth is off until you switch it on, it only sends MIDI, and anything a Bluetooth device sends to the phone is ignored. USB is not used.

## 12. Credits

- Font: Nunito by The Nunito Project Authors, SIL Open Font License 1.1 ([licence text](docs/OFL-Nunito.txt)).
- Built with Flutter. Third-party packages (`path_provider`, `multicast_dns`) belong to their authors under their own licences.
- The source code is not published. This repository holds the app's releases and its documentation.

# AXiS user guide

## First start
AXiS opens with SETUP:
1. **Where to send MIDI:** BLUETOOTH MIDI and/or NETWORK MIDI.
2. **Connect:** for Bluetooth, pair the phone from the other device. For network MIDI, AXiS finds sessions on your Wi-Fi by itself: tap the one you want.
3. **How motion turns on:** FACE-DOWN, HOLD, LATCH or ALWAYS ON.
4. **Test:** press ZERO, then tilt forward, back, left and right until each tile says OK. SEND TEST NOTE sends a C3.

Run it again any time from MENU > SETUP AGAIN.

## The main screen
- **Top:** the preset name (tap it for presets), then BT / NET (and LINK when the AXiS link is on). White means connected.
- **Bottom:**
  - **HOLD / LATCH / FACE-DOWN / MOTION:** how motion turns on for this preset.
  - **FREEZE:** keeps the last values and stops sending motion.
  - **ZERO:** how you hold the phone now becomes rest.
  - **EDIT:** change the page.
  - **MENU:** everything else.

## Playing screen-down
Set FACE-DOWN (in SETUP or MENU > MOVEMENT TUNING). Turn the phone over in your hand: it buzzes, sets rest from how you hold it, and motion is on. Left and right follow your hand, not the screen. Turn it face-up to stop. While the phone is screen-down the screen is locked (it says SCREEN LOCKED): touches are ignored, so your palm can't change anything. Screen-down never sends MIDI by itself.

## Movements
- **TILT:** forward, back, left and right (each from 0), forward/back and left/right (centre = 64), and any way.
- **TWIST:** turning the phone flat like a dial.
- **SHAKE:** shake amount, shake hit (a trigger) and spin speed.
- **PUSH:** quick moves left/right, forward/back, up/down.
- **COMPASS:**
  - heading (all the way round)
  - turn left / right from where you pressed ZERO
  - facing north, east, south or west (on within 45° of that direction)
- **OTHER:**
  - screen down
  - lift (air pressure, on phones that have it)
  - hand over the phone
  - light level (Android)
  - mic level

## Mapping a movement
MENU > MOTION > ADD MOVEMENT, then pick the movement. In the mapping screen:
- **SENDS:** CC, 14-bit CC, NRPN, pitch bend, note, pressure or program, plus channel and number.
- **LOWEST / HIGHEST VALUE:** the range it sends.
- **CURVE:** linear, exp, log, S-curve. **INVERT:** flips it.
- **SENSITIVITY:** how much movement gives the full value.
- **RISE SPEED:** how fast it follows you. **FALL SPEED:** how fast it settles back.
- **DEAD ZONE:** small moves around rest are ignored.
- **NOTE ON AT / VELOCITY:** for notes.
- **SEND ONE:** sends only this mapping for 2 seconds, so MIDI Learn on your device picks it.

MENU > MOVEMENT TUNING sets, for the whole preset:
- the tilt, twist and turn angles for the full value
- shake sensitivity, shake fade-out, hit force and time between hits
- spin, push and lift ranges
- whether values go back to rest when motion turns off

## Touch controls
EDIT > ADD, pick a control, then tap where it goes. You can then:
- drag it to move it
- drag its corner to resize it
- tap it to set its name, colour, type, what it sends, and exact position and size

PAGES adds, renames, orders and deletes pages.

## Presets
MENU > PRESETS:
- **MY PRESETS:** yours, with no limit.
- **FACTORY:** the built-in bank.
- **SAVE:** stores the current preset.
- **COPY:** puts the preset in the clipboard to paste in a message.
- **PASTE:** imports one that someone sent you.

## Connections
- **BLUETOOTH MIDI:** switch it on in AXiS. On an Akai Force or MPC: Preferences > Bluetooth, pick the phone and Pair. On other devices, pair the phone from their Bluetooth MIDI settings. Nothing is installed on the other device. MENU > CONNECT shows FOUND MIDI ON THE PHONE: YES and SWITCHED MIDI ON: YES once the other side is taking MIDI; if they say NO, the device is connected but not taking MIDI yet (on the Force: remove the phone from Paired Devices and pair again with mouse mode closed).
- **NETWORK MIDI:**
  - **Windows:** run rtpMIDI and make a session.
  - **Mac:** Audio MIDI Setup > MIDI Studio > Network, make a session and switch it on.
  - Then SEARCH in AXiS, or type the computer's address.

## Mouse mode (Android 9 or newer)
MOUSE on the main screen turns the phone into a Bluetooth mouse:
- **TOUCHPAD:** drag to move the pointer, tap to click.
- **LEFT / RIGHT:** hold for drag, tap to click.
- **SCROLL:** the strip on the right.
- **AIR:** moves the pointer by turning the phone (left/right) and tipping it (up/down).
- **POINTER SPEED:** how far the pointer moves.

First time: press MAKE VISIBLE, then pair "AXiS Mouse" / your phone from the other device's Bluetooth settings (on the Force: Preferences > Bluetooth). After that, PAIRED DEVICES connects straight away. Not every Android phone allows this; the screen says so if yours doesn't.

## Optional: AXiS LINK (Wi-Fi into a Force / MPC)
Only for Wi-Fi straight into an Akai Force or MPC running MockbaMod: install the AXiS receiver from the release (see its README.txt), then in Preferences > MIDI / SYNC switch on the input AXiS, and switch on AXiS LINK in CONNECT. Bluetooth MIDI needs nothing installed.

## Safety
AXiS only talks to devices on your home Wi-Fi (addresses 192.168.x.x, 10.x.x.x, 172.16-31.x.x) and ignores everything else. It runs no server. Bluetooth is off until you switch it on, it only sends MIDI, and anything a Bluetooth device sends to the phone is ignored. USB is not used.

## Making your own presets
Step by step, with sharing and the preset text format: [MAKING_PRESETS.md](MAKING_PRESETS.md).

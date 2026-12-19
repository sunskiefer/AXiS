# Making your own AXiS presets

A preset is everything on one AXiS screen: which phone movements send which MIDI, the on-screen controls and their pages, and how motion turns on. You can have as many presets as you like. They are saved on the phone, and you can share them with anyone as a short piece of text.

This guide covers AXiS 0.1.14. Every message number and channel is listed in [MIDI_MAP.md](MIDI_MAP.md).

## 1. Start from something

- **From scratch:** MENU > PRESETS > FACTORY > **Blank (make your own)**.
- **From a factory preset:** load the one closest to what you want and change it. When you save, it becomes your own copy and the factory one stays as it was.

## 2. Pick a channel first

Every movement and every control has its own MIDI channel (CHANNEL in its SENDS screen).

- **Leave channel 1 alone** unless you mean to play the Force's own pitch bend, mod wheel, breath, expression, foot, pressure or sustain. MPC OS keeps most of its controls there.
- **New movements and controls start on channel 16.**
- **Several plugins in one project:** give each plugin its own channel (2 to 16). Then one movement can't move two plugins learned to the same CC.
- **Drum notes:** channel 10 is the usual one.

## 3. Add movements

1. MENU > MOTION > **ADD MOVEMENT**, then pick a movement:
   - **One direction**, 0 at rest: TILT FORWARD / BACK / LEFT / RIGHT, TWIST LEFT / RIGHT, TURN LEFT / RIGHT.
   - **Both ways**, centre at rest: TILT FWD/BACK (BOTH), TILT LEFT/RIGHT (BOTH), TWIST (BOTH), TURN (BOTH), PUSH LEFT/RIGHT, PUSH FWD/BACK, PUSH UP/DOWN, LIFT.
   - **Others:** TILT ANY WAY, SHAKE AMOUNT, SHAKE HIT, SPIN SPEED, COMPASS HEADING, FACING NORTH / EAST / SOUTH / WEST, HAND OVER PHONE, LIGHT LEVEL, MIC LEVEL.
2. In its screen set:
   - **MEANT FOR:** the parameter it should drive, e.g. "ZYNTH2 CUTOFF". This is only a name shown in the app, so you and anyone you share with can see what it's for.
   - **TYPE:** CC, 14-BIT CC, NRPN, PITCH BEND, NOTE, PRESSURE or PROGRAM.
   - **CHANNEL** and the **CC NUMBER** (or NRPN NUMBER or NOTE).
   - **RESPONSE:**
     - LOWEST / HIGHEST VALUE: the range it sends.
     - Curve and INVERTED.
     - SENSITIVITY: how far you move for the full range.
     - DEAD ZONE: a still area around rest.
     - RISE SPEED / FALL SPEED: smoothing up and down separately.
     - For notes, NOTE ON AT and VELOCITY.
3. Move the phone. The MOVEMENT NOW and SENDING bars show what goes out.

One movement can drive several parameters: add the same movement again with another CC.

## 4. Add on-screen controls

1. Press **EDIT**, then **ADD**. Pick FADER, KNOB, X/Y PAD, BUTTON, DRUM PAD or MOTION METER, then tap where it goes.
2. In EDIT, drag a control to move it and drag its corner to resize it. Every control goes exactly where you put it.
3. Tap a control in EDIT to set:
   - its **NAME**
   - **MOMENTARY** or **ON / OFF** (buttons)
   - what it **SENDS**, with the same settings as a movement
4. **PAGES > ADD PAGE** gives the preset more pages. Tap the page tabs to change page.
5. Press **DONE** when finished.

A MOTION METER only shows a movement and sends nothing.

## 5. Choose how motion turns on

MENU > **MOVEMENT TUNING**:

- **How motion turns on:**
  - **HOLD:** movements send only while you hold the HOLD tile.
  - **LATCH:** one tap on, next tap off.
  - **FACE-DOWN:** movements send while the phone is screen-down. Screen-down only lets you hold the phone without touching the screen: the screen is locked while it's down, and screen-down never sends anything itself.
  - **ALWAYS ON**
- **Back to rest when off:** sends the rest value once when motion stops.
- **Ranges:** tilt angle, twist angle, turn angle, shake and hit force, spin and push range, lift range.

## 6. Save it

Press **SAVE** (edit bar or MENU > PRESETS) and type a name. It appears under **MY PRESETS**, where NAME renames it and DEL deletes it. There is no limit on how many you keep.

## 7. Link it to a plugin on the Force

1. Load the plugin on a track. Put AXiS on Bluetooth MIDI (or AXiS LINK over Wi-Fi).
2. On the Force, open **MIDI Learn** and touch the plugin parameter.
3. In AXiS, open that movement and press **SEND ONE**. Only that one CC goes out for a moment, so the Force learns the right one.
4. Do the same for each movement. The Force keeps the links with the project.

## 8. Share presets

- **Send one:** MENU > PRESETS > **COPY** puts the loaded preset on the clipboard as text. Paste it into a message, a note or a GitHub issue.
- **Receive one:** copy the text someone sent, then MENU > PRESETS > **PASTE**. It's added to MY PRESETS, and if the name is taken a number is added.
- **Offer one for the factory bank:** open an issue on [github.com/sunskiefer/AXiS](https://github.com/sunskiefer/AXiS/issues) with the copied text and what it's for (plugin, parameters, channel).

## 9. Good habits

- One plugin, one channel. Start CCs at 20 and count up, as the L'Cronx presets do.
- Avoid CCs that already have a fixed job:
  - 0 and 32 (bank select)
  - 1 (mod wheel)
  - 6, 38 and 96-101 (data entry and NRPN/RPN)
  - 7 (volume) and 10 (pan)
  - 11 (expression)
  - 64-69 (pedals)
  - 120-127 (channel mode, all notes off)
  Use these only if you mean that job.
- Fill in MEANT FOR on every movement. Then anyone who loads your preset knows what to MIDI Learn it to.
- Use a MOTION METER per movement so you can see what each one is doing while you play.

## 10. The preset text (for people who write presets by hand)

COPY gives JSON. The parts that matter:

```json
{
  "app": "AXiS",
  "format": 1,
  "name": "ZYNTH2  Lab",
  "gate": "hold",
  "returnOnRelease": false,
  "motion": [
    {"source": "tilt.pitch", "kind": "cc", "ch": 16, "num": 20, "target": "ZYNTH2 TABLE SPEED"},
    {"source": "tilt.roll",  "kind": "cc", "ch": 16, "num": 21, "target": "ZYNTH2 TABLE DEPTH"}
  ],
  "pages": [
    {"name": "LAB", "controls": [
      {"id": "c1", "type": "meter", "label": "TABLE SPEED", "x": 0.04, "y": 0.04, "w": 0.92, "h": 0.4, "meterSource": "tilt.pitch"}
    ]}
  ]
}
```

- **gate:** `always`, `hold`, `latch` or `facedown`.
- **kind:** `cc`, `cc14`, `nrpn`, `bend`, `note`, `pressure` or `program`.
- **ch:** 1-16. Always write it: a mapping without `ch` falls back to channel 1. **num:** the CC, NRPN or note number.
- **Optional per mapping:** `lo` / `hi` (0-1), `curve` (`lin`, `exp`, `log`, `s`), `invert`, `dead`, `rise`, `fall`, `gain` (0.25-4), `thresh` and `vel` (for notes). Anything left out takes its default.
- **source ids:**
  - tilt: `tilt.fwd`, `tilt.back`, `tilt.left`, `tilt.right`, `tilt.pitch`, `tilt.roll`, `tilt.amount`
  - twist: `twist.both`, `twist.left`, `twist.right`
  - shake and motion: `shake`, `shake.hit`, `spin`, `push.x`, `push.y`, `push.z`
  - compass: `compass.heading`, `compass.both`, `compass.left`, `compass.right`, `compass.n`, `compass.e`, `compass.s`, `compass.w`
  - other: `lift`, `prox`, `light`, `mic`
- **Control positions** (`x`, `y`, `w`, `h`) are fractions of the page, 0 to 1. **type:** `fader`, `knob`, `xy`, `button`, `pad` or `meter`. Controls other than meters carry their own `maps` list, like `motion`.

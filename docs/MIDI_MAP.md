# AXiS MIDI map

Exactly what AXiS sends: for every control type, every movement, every mode and every factory preset. Notes use C1 = 36 (so C3 = 60).

## 1. Channels: nothing goes out on all channels

- **Every mapping has its own MIDI channel, 1 to 16.** You set it in the mapping screen (CHANNEL − / +).
- Each movement and each on-screen control sends **only on its own channel**. Different mappings can use different channels.
- AXiS never sends anything to all 16 channels.
- When you load another preset, close the app or switch motion off, AXiS only sends note-offs for notes it actually played, on the channel each was played on.
- **Channel 1 is left to MPC OS** (it keeps most of its controls there). Only the presets made to play the Force's own pitch bend, mod wheel, breath, expression, foot, pressure and sustain use it; they are marked **CH 1** below.
- Every other factory preset, and every new control or movement you add, uses **channel 16**. Drum pads, shake hits and compass notes use channel 10, and the CH 1-8 presets use the channels in their names.

## 2. What each message type sends

AXiS only sends when the value actually changes, so nothing is repeated while you hold still.

| Type in the app | What goes out | Range |
|---|---|---|
| CC | `Bn cc value` | 0 to 127 |
| 14-BIT CC | CC number (MSB) and CC number + 32 (LSB) | 0 to 16383. Use CC 0 to 31 so the LSB fits |
| NRPN | CC 99 (number MSB), CC 98 (number LSB), CC 6 (value MSB), CC 38 (value LSB) | number 0 to 16383, value 0 to 16383 |
| PITCH BEND | `En lsb msb` | full bend range, centre when the movement is at rest |
| NOTE | note on when the value passes NOTE ON AT, note off when it falls back below | velocity: fixed (VELOCITY), or from the movement or touch |
| PRESSURE | channel pressure `Dn value` | 0 to 127 |
| PROGRAM | program change `Cn value` | 0 to 127, sent when the value changes |

`n` = the mapping's channel. LOWEST / HIGHEST VALUE, CURVE, INVERT, SENSITIVITY, RISE / FALL SPEED and DEAD ZONE all change the value before it is sent.

## 3. Modes

### How motion turns on (per preset, MENU > MOVEMENT TUNING)
These only affect **movements**. On-screen controls always send.

| Mode | Movements send… |
|---|---|
| HOLD | only while you hold the HOLD tile |
| LATCH | from one tap of LATCH until the next |
| FACE-DOWN | while the phone is screen-down (it buzzes when this starts and sets rest from how you hold it) |

**Screen-down is never a control.** It only lets you hold the phone and move it without touching the screen. While the phone is screen-down the screen is locked (SCREEN LOCKED): every touch is ignored, so a palm can't press a control or change a setting.
| ALWAYS ON | all the time |

- **FREEZE:** movements stop sending and keep their last values. Touch controls still send.
- **BACK TO REST WHEN OFF = YES:** when motion turns off, each movement mapping sends its rest value once (0, or the centre for two-way movements). Notes always get a note-off when motion turns off.
- **ZERO:** sets rest to how you hold the phone now. Nothing is sent.

### SEND ONE (for MIDI Learn)
For 2 seconds only the chosen mapping sends, sweeping its value up and back down. Everything else is held back, so MIDI Learn on your device picks the right CC or note.

### Mouse mode
Sends **no MIDI**. The phone works as a Bluetooth mouse (pointer movement, left and right click, scroll wheel) to the device it's paired with.

## 4. Movements (sources) and their values

Each movement gives a value from 0 to 127 before the mapping changes it.
- **Rest 0:** sends 0 when you're not moving.
- **Rest 64:** two-way movement, 64 in the middle.

| Movement | Rest | Full value at |
|---|---|---|
| TILT FORWARD / BACK / LEFT / RIGHT | 0 | the TILT ANGLE (default 40°) from rest |
| TILT FWD/BACK (BOTH), TILT LEFT/RIGHT (BOTH) | 64 | 127 one way, 0 the other |
| TILT ANY WAY | 0 | the TILT ANGLE in any direction |
| TWIST (BOTH) / TWIST LEFT / TWIST RIGHT | 64 / 0 / 0 | the TWIST ANGLE (default 90°) |
| SHAKE AMOUNT | 0 | SHAKE FOR FULL above SHAKE STARTS AT, then fades by SHAKE FADE-OUT |
| SHAKE HIT | 0 | 127 for a moment on each hit above HIT FORCE, with at least TIME BETWEEN HITS between hits |
| SPIN SPEED | 0 | SPIN SPEED FOR FULL |
| PUSH LEFT/RIGHT, FWD/BACK, UP/DOWN | 64 | PUSH FOR FULL |
| COMPASS HEADING | north = 0 | goes up to 127 all the way round (clockwise) |
| TURN (BOTH) / TURN LEFT / TURN RIGHT | 64 / 0 / 0 | the TURN ANGLE (default 90°) from where you pressed ZERO |
| FACING NORTH / EAST / SOUTH / WEST | 0 | 127 while facing within 45° of that direction |
| LIFT (AIR PRESSURE) | 64 | LIFT FOR FULL (phones with a pressure sensor) |
| HAND OVER PHONE | 0 | 127 while something covers the top of the phone |
| LIGHT LEVEL | 0 | bright light (Android only) |
| MIC LEVEL | 0 | loud sound |

## 5. On-screen controls

When you add a control (EDIT > ADD), AXiS gives it **the next CC number from 20 that no other mapping in the preset uses**, on channel 16. Change anything in its SENDS screen.

| Control | Sends | Default |
|---|---|---|
| FADER | its position (bottom = 0, top = 127; or left to right if wider than tall) | CC (next free), CH 16 |
| KNOB | its position (drag up to turn up) | CC (next free), CH 16 |
| X/Y PAD | X: left = 0, right = 127. Y: bottom = 0, top = 127. TOUCH: note on while the finger is on the pad | X and Y: next free CCs. TOUCH: note C1 (36), switched off until you switch it on |
| BUTTON, MOMENTARY | press = 127 / note on, release = 0 / note off | NOTE C1 (36), velocity 100, CH 16 |
| BUTTON, ON / OFF | first press = 127 / note on, next press = 0 / note off | as above |
| DRUM PAD | note on when hit, note off when released | NOTE C1 (36), CH 16, velocity 127 (or from press strength on screens that measure it) |
| MOTION METER | **nothing** (it only shows a movement) | n/a |

## 6. Factory presets

**Mode** = how motion turns on. **Back to rest** = values return to rest when motion turns off. All channels are 16 unless shown.

### 4-WAY TILT

| Preset | Mode | Back to rest | Sends |
|---|---|---|---|
| 4-Way Tilt  CC 20-23 | HOLD | yes | TILT FORWARD → CC 20, TILT BACK → CC 21, TILT LEFT → CC 22, TILT RIGHT → CC 23 |
| 4-Way Tilt  CC 16-19 | HOLD | yes | FORWARD CC 16, BACK CC 17, LEFT CC 18, RIGHT CC 19 |
| 4-Way Tilt  CC 102-105 | HOLD | yes | FORWARD CC 102, BACK CC 103, LEFT CC 104, RIGHT CC 105 |
| 4-Way Tilt  Mod Breath Exp Foot | HOLD | yes | FORWARD CC 1 (mod), BACK CC 2 (breath), LEFT CC 11 (expression), RIGHT CC 4 (foot), all CH 1 |
| 4-Way Tilt  Cutoff Res Attack Release | HOLD | yes | FORWARD CC 74, BACK CC 71, LEFT CC 73, RIGHT CC 72 |
| 4-Way Tilt  Face-Down  CC 20-23 | FACE-DOWN | yes | FORWARD CC 20, BACK CC 21, LEFT CC 22, RIGHT CC 23 |
| 4-Way Tilt  Face-Down  Cutoff Res Atk Rel | FACE-DOWN | yes | FORWARD CC 74, BACK CC 71, LEFT CC 73, RIGHT CC 72 |
| Tilt Bend + Vibrato | HOLD | yes | TILT LEFT/RIGHT (BOTH) → PITCH BEND CH 1, TILT FORWARD → CC 1 (mod wheel) CH 1, TILT BACK → CC 74 |
| Tilt Pressure + Bend | HOLD | yes | TILT FORWARD → PRESSURE CH 1, TILT LEFT/RIGHT (BOTH) → PITCH BEND CH 1 |
| 4-Way Tilt  CC 20-23  CH 1 / CH 2 / CH 3 / CH 4 | HOLD | yes | FORWARD CC 20, BACK CC 21, LEFT CC 22, RIGHT CC 23, on channel 1, 2, 3 or 4 (one preset each) |

### FILTER

| Preset | Mode | Back to rest | Sends |
|---|---|---|---|
| Tilt Filter  Cutoff + Res | HOLD | no | TILT FWD/BACK (BOTH) → CC 74, TILT LEFT/RIGHT (BOTH) → CC 71. Knobs: DRIVE CC 75, MIX CC 76 |
| Twist Cutoff  (dial) | ALWAYS | no | TWIST (BOTH) → CC 74 |
| Filter Sweep  14-bit | HOLD | no | TILT FWD/BACK (BOTH) → 14-bit CC 1 (CC 1 + CC 33) |
| Wah  Tilt Fwd | HOLD | no | TILT FORWARD → CC 11 (S-curve) |

### SHAKE

| Preset | Mode | Back to rest | Sends |
|---|---|---|---|
| Shake Amount  CC 1 | ALWAYS | no | SHAKE AMOUNT → CC 1 |
| Shake Hit  Note C1 | ALWAYS | no | SHAKE HIT → NOTE C1 (36), CH 10 |
| Shaker  Hit + Amount | ALWAYS | no | SHAKE HIT → NOTE 70, CH 10. SHAKE AMOUNT → CC 1 |
| Stutter  Shake + Spin | HOLD | no | SHAKE AMOUNT → CC 20, SPIN SPEED → CC 21 |
| Punch  Push Moves | HOLD | yes | PUSH LEFT/RIGHT → CC 22, PUSH FWD/BACK → CC 23, PUSH UP/DOWN → CC 24 |

### COMPASS

| Preset | Mode | Back to rest | Sends |
|---|---|---|---|
| Compass Pan  CC 10 | ALWAYS | no | TURN (BOTH) → CC 10 |
| Compass Heading  CC 20 | ALWAYS | no | COMPASS HEADING → CC 20 |
| Compass N E S W  Notes | ALWAYS | no | NORTH → NOTE 36, EAST → NOTE 37, SOUTH → NOTE 38, WEST → NOTE 39, all CH 10 |
| Compass N E S W  Scenes | ALWAYS | no | NORTH → CC 80, EAST → CC 81, SOUTH → CC 82, WEST → CC 83 (127 while facing, 0 otherwise) |
| Turn Left/Right  Send A/B | ALWAYS | no | TURN LEFT → CC 91, TURN RIGHT → CC 93 |

### PADS

| Preset | Mode | Back to rest | Sends |
|---|---|---|---|
| 16 Drum Pads  CH 10 | HOLD | no | 16 pads: notes 36 to 51 (C1 to D#2), CH 10. Bottom-left pad = 36, left to right, bottom row up |
| 8 Pads + Tilt Mod | ALWAYS | no | 8 pads: notes 36 to 43, CH 10. TILT FWD/BACK (BOTH) → CC 1 |
| 4 Big Pads + Shake Hit | ALWAYS | no | 4 pads: notes 36 to 39, CH 10. SHAKE HIT → NOTE 40, CH 10 |

### XY

| Preset | Mode | Back to rest | Sends |
|---|---|---|---|
| XY  Cutoff / Res | n/a (no movements) | no | X/Y pad: X → CC 74, Y → CC 71 |
| XY + Tilt  (4 hands) | ALWAYS | no | X/Y pad: X → CC 20, Y → CC 21. TILT FWD/BACK (BOTH) → CC 22, TILT LEFT/RIGHT (BOTH) → CC 23 |
| Dual XY | n/a | no | Pad A: X CC 20, Y CC 21. Pad B: X CC 22, Y CC 23 |
| Kaoss  XY + Note | n/a | no | X → CC 12, Y → CC 13, TOUCH → NOTE C1 (36), velocity 100 |

### FADERS

| Preset | Mode | Back to rest | Sends |
|---|---|---|---|
| 8 Faders  CC 20-27 | n/a | no | faders 1 to 8 → CC 20 to 27 |
| Mixer 8  Volume CH 1-8 | n/a | no | faders 1 to 8 → CC 7 (volume) on channels 1 to 8 |
| 4 Faders + 4 Knobs | n/a | no | knobs K1 to K4 → CC 24 to 27, faders F1 to F4 → CC 20 to 23 |
| 8 Knobs  CC 16-23 | n/a | no | knobs Q1 to Q8 → CC 16 to 23 |

### PERFORM

| Preset | Mode | Back to rest | Sends |
|---|---|---|---|
| Theremin  Tilt Bend + Hand Note | ALWAYS | no | TILT LEFT/RIGHT (BOTH) → PITCH BEND CH 1, TILT FWD/BACK (BOTH) → CC 7, HAND OVER PHONE → NOTE 60 (C3) CH 1 |
| Light + Hand  Filter | ALWAYS | no | LIGHT LEVEL → CC 74, HAND OVER PHONE → CC 64 (sustain) CH 1 |
| Voice Follower  Mic Level | ALWAYS | no | MIC LEVEL → CC 11 (expression) CH 1 |
| Lift  Air Pressure | ALWAYS | no | LIFT → CC 20 |
| Everything  Big Performance | HOLD | yes | FORWARD CC 20, BACK CC 21, LEFT CC 22, RIGHT CC 23, TWIST (BOTH) CC 24, SHAKE AMOUNT CC 25, SHAKE HIT → NOTE 36 CH 10, TURN (BOTH) CC 26. Page XY: X CC 27, Y CC 28 |

### LIVE

| Preset | Mode | Back to rest | Sends |
|---|---|---|---|
| Mutes 1-8 | n/a | no | 8 ON/OFF buttons → CC 30 to 37 (127 on, 0 off) |
| Scene Launch 1-8 | n/a | no | 8 buttons → notes 60 to 67 (C3 to G3), velocity 100 |
| FX Performance | HOLD | yes | TILT FWD/BACK (BOTH) → CC 20, TILT LEFT/RIGHT (BOTH) → CC 21, SHAKE AMOUNT → CC 22. Buttons: FX ON (on/off) → CC 23, KILL (momentary) → CC 24 |
| Motion to Channel 1 … 8  CC 20-23 | HOLD | yes | FORWARD CC 20, BACK CC 21, LEFT CC 22, RIGHT CC 23, on channel 1 to 8 (one preset per channel) |

### BLANK

| Preset | Sends |
|---|---|
| Blank  (make your own) | nothing until you add movements or controls |

"n/a" = the preset has no movements, only on-screen controls, which always send.

## 7. L'Cronx plugin presets

112 presets for the L'Cronx synths, drum machines and effects, in the groups L'CRONX SYNTHS, L'CRONX DRUMS and L'CRONX FX. Every parameter name is taken from that plugin's own parameter list.

- **CCs:** the movements send CC 20, 21, 22 … in the order shown, all on **channel 16**. A movement with two targets (e.g. F/B → T1 CUTOFF and T2 CUTOFF) sends one CC for each.
- **LXRXXL BAZZLINE (0.2.11+), LXRXXL ZYNTH (0.2.3+) and ZYNTH2 (0.2.1+):** their presets send the plugin's own **NRPN numbers** (shown below in brackets as NRPN), so the knobs move straight away with **no MIDI Learn**, on any channel. Update those plugins to those versions.
- **All other plugins:** MIDI Learn on the Force, touch the parameter, press SEND ONE on that movement in AXiS. The Force keeps it with the project. Each movement shows the parameter it is meant for (MEANT FOR).
- Plugin presets are **ALWAYS ON**: moving the phone moves the knobs at once. FREEZE stops them.
- **Several plugins in one project:** give each plugin its own channel in AXiS (2 to 16), so one movement doesn't move two plugins.
- **Movements:** F/B = tilt forward/back, L/R = tilt left/right (both centred), FWD / BACK / LEFT / RIGHT = one direction, TWIST, SHAKE, TURN = compass turn. Mode: HOLD (FACE-DOWN for the Face-Down preset).

### L'CRONX SYNTHS

| Preset | Movements → parameter (CC) |
|---|---|
| LXRXXL ZYNTH  Filter | F/B → CUTOFF (NRPN 5) · L/R → RESONANCE (NRPN 4) · TWIST → VCF ENV (NRPN 3) · SHAKE → DRIVE (NRPN 0) |
| LXRXXL ZYNTH  Filter Face-Down | F/B → CUTOFF (NRPN 5) · L/R → RESONANCE (NRPN 4) · TWIST → VCF ENV (NRPN 3) · SHAKE → DRIVE (NRPN 0) |
| LXRXXL ZYNTH  Morph | F/B → MORPH (NRPN 159) · L/R → TIMBRE (NRPN 158) · TWIST → DETUNE (NRPN 1) |
| LXRXXL ZYNTH  Voice | FWD → VOICE CTRL 1 (NRPN 15) · BACK → VOICE CTRL 2 (NRPN 16) · LEFT → VOICE CTRL 3 (NRPN 17) · RIGHT → VOICE CTRL 4 (NRPN 18) |
| LXRXXL ZYNTH  Envelope | FWD → ATTACK (NRPN 29) · BACK → RELEASE (NRPN 41) · LEFT → DECAY (NRPN 2) · RIGHT → SUSTAIN (NRPN 163) |
| LXRXXL ZYNTH  Mod + FX | FWD → MOD DEPTH (NRPN 10) · BACK → MOD RATE (NRPN 9) · TWIST → CHAOS (NRPN 183) · SHAKE → SHIFT MIX (NRPN 187) |
| LXRXXL ZYNTH  Delay Throw | FWD → DRY/WET (NRPN 47) · BACK → FEEDBACK (NRPN 46) · TWIST → DELAY TIME (NRPN 44) |
| ZYNTH2  Filter | F/B → CUTOFF (NRPN 5) · L/R → RESONANCE (NRPN 4) · TWIST → VCF ENV (NRPN 3) · SHAKE → DRIVE (NRPN 0) |
| ZYNTH2  Filter Face-Down | F/B → CUTOFF (NRPN 5) · L/R → RESONANCE (NRPN 4) · TWIST → VCF ENV (NRPN 3) · SHAKE → DRIVE (NRPN 0) |
| ZYNTH2  Morph | F/B → MORPH (NRPN 159) · L/R → TIMBRE (NRPN 158) · TWIST → DETUNE (NRPN 1) |
| ZYNTH2  Voice | FWD → VOICE CTRL 1 (NRPN 15) · BACK → VOICE CTRL 2 (NRPN 16) · LEFT → VOICE CTRL 3 (NRPN 17) · RIGHT → VOICE CTRL 4 (NRPN 18) |
| ZYNTH2  Envelope | FWD → ATTACK (NRPN 29) · BACK → RELEASE (NRPN 41) · LEFT → DECAY (NRPN 2) · RIGHT → SUSTAIN (NRPN 163) |
| ZYNTH2  Mod + FX | FWD → MOD DEPTH (NRPN 10) · BACK → MOD RATE (NRPN 9) · TWIST → CHAOS (NRPN 183) · SHAKE → SHIFT MIX (NRPN 187) |
| ZYNTH2  Delay Throw | FWD → DRY/WET (NRPN 47) · BACK → FEEDBACK (NRPN 46) · TWIST → DELAY TIME (NRPN 44) |
| ZYNTH2  Lab | F/B → TABLE SPEED (NRPN 205) · L/R → TABLE DEPTH (NRPN 206) · TWIST → SEQ GLIDE (NRPN 230) · SHAKE → BEND GLITCH (NRPN 231) |
| ZYNTH2  Bend | SHAKE → BEND GLITCH (NRPN 231) · FWD → BEND BIT ERROR (NRPN 232) · BACK → BEND SAG (NRPN 235) · TWIST → BEND CLOCK (NRPN 234) |
| LXRXXL BAZZLINE  Filter | F/B → CUTOFF (NRPN 5) · L/R → RESONANCE (NRPN 4) · TWIST → VCF ENV (NRPN 3) · SHAKE → DRIVE (NRPN 0) |
| LXRXXL BAZZLINE  Acid | FWD → ACCENT (NRPN 20) · BACK → SWEEP (NRPN 21) · L/R → SLIDE TIME (NRPN 22) · TWIST → VCF DEC (NRPN 24) |
| LXRXXL BAZZLINE  FX | FWD → DRY/WET (NRPN 42) · BACK → FEEDBACK (NRPN 41) · TWIST → DELAY TIME (NRPN 39) · SHAKE → SWARM MIX (NRPN 33) |
| GAIAXXL  Filter (all tones) | F/B → T1 CUTOFF (20) · F/B → T2 CUTOFF (21) · F/B → T3 CUTOFF (22) · L/R → T1 RESONANCE (23) · L/R → T2 RESONANCE (24) · L/R → T3 RESONANCE (25) · TWIST → T1 FILTER ENV DEPTH (26) |
| GAIAXXL  Tone 1 Mod | FWD → T1 LFO PITCH DEPTH (20) · BACK → T1 LFO FILTER DEPTH (21) · TWIST → T1 LFO RATE (22) · SHAKE → T1 LFO AMP DEPTH (23) |
| GAIAXXL  Tone 1 Envelope | FWD → T1 AMP ENV A (20) · BACK → T1 AMP ENV R (21) · LEFT → T1 FILTER ENV D (22) · RIGHT → T1 FILTER ENV S (23) |
| MS20XXL  Filter | F/B → LPF Cutoff Frequency (20) · L/R → LPF Peak (21) · TWIST → HPF Cutoff Frequency (22) · SHAKE → Filter Drive (23) |
| MS20XXL  Mod | FWD → LPF MG/T.EXT (20) · BACK → Freq Mod MG/T.EXT (21) · TWIST → MG Frequency (22) · L/R → PW Mod MG/EXT (23) |
| MS20XXL  Envelope | FWD → EG2 Attack Time (20) · BACK → EG2 Release Time (21) · LEFT → EG2 Decay Time (22) · RIGHT → EG2 Sustain Level (23) |
| MS20XXL  Sequencer | TWIST → Clock Speed (20) · L/R → Swing (21) · F/B → Gate (22) |
| PS3100XXL  Joystick | F/B → Y (20) · L/R → X (21) |
| PS3100XXL  Filter | F/B → Cutoff (20) · L/R → Peak (21) · TWIST → Expand (22) · SHAKE → filter MG 1 Intensity (23) |
| PS3100XXL  Resonators | FWD → Freq 1 (20) · BACK → Freq 2 (21) · LEFT → Freq 3 (22) · TWIST → Intensity (23) |
| PS3100XXL  Mod | TWIST → MG 1 Freq (20) · F/B → PWM Intensity (21) · L/R → signal MG 1 Intensity (22) |
| PrLogueXXL  Filter | F/B → CUTOFF (20) · L/R → RESONANCE (21) · TWIST → CUTOFF EG INT (22) · SHAKE → LFO INT (23) |
| PrLogueXXL  Oscillators | FWD → VCO1 SHAPE (20) · BACK → VCO2 SHAPE (21) · L/R → CROSS MOD (22) · TWIST → MULTI SHAPE (23) |
| PrLogueXXL  FX | L/R → MOD SPEED (20) · FWD → MOD DEPTH (21) · TWIST → DL/RV TIME (22) · BACK → DL/RV DEPTH (23) |
| SurgeXXL  Filter | F/B → Filter 1 Cutoff (20) · L/R → Filter 1 Resonance (21) · TWIST → Filter 1 FEG Amount (22) · SHAKE → Waveshaper Drive (23) |
| SurgeXXL  Oscillator | FWD → Osc Param 1 (20) · BACK → Osc Param 2 (21) · TWIST → FM Depth (22) · L/R → Filter Balance (23) |
| SurgeXXL  Envelope | FWD → Amp EG Attack (20) · BACK → Amp EG Release (21) · LEFT → Filter EG Decay (22) · RIGHT → Filter EG Sustain (23) |
| VADER  3D | F/B → 3D TILT (20) · L/R → 3D SPIN (21) · TWIST → ROTATE (22) |
| VADER  Orbit | F/B → ORBIT SIZE (20) · L/R → ORBIT SPEED (21) · TWIST → SUBORBIT SIZE (22) · SHAKE → SUBORBIT SPEED (23) |
| VADER  Filter | F/B → FILTER CUTOFF (20) · L/R → FILTER RESONANCE (21) · TWIST → OVERTONE BLEND (22) |
| VADER  Vibrato | FWD → VIBRATO DEPTH (20) · BACK → TREMOLO DEPTH (21) · TWIST → VIBRATO SPEED (22) |
| CSXXL  Filter (both layers) | F/B → A LPF FRQ (20) · F/B → B LPF FRQ (21) · L/R → A LPF RES (22) · L/R → B LPF RES (23) · TWIST → A HPF FRQ (24) · TWIST → B HPF FRQ (25) |
| CSXXL  Echo | FWD → A ECHO LVL (20) · BACK → A ECHO REP (21) · TWIST → A ECHO TIM (22) |
| InterzoneXXL  Filter | F/B → Filter Freq (20) · L/R → Filter Res (21) · TWIST → Filter Env (22) · SHAKE → Filter LFO (23) |
| InterzoneXXL  Oscillator | FWD → PWM Depth (20) · BACK → Pitch Mod (21) · TWIST → Pulse Width (22) · L/R → HPF Freq (23) |
| DroneXXL  Joystick | F/B → joystick Y (20) · L/R → joystick X (21) |
| DroneXXL  Filter | F/B → FREQ L (20) · F/B → FREQ R (21) · L/R → RES L (22) · L/R → RES R (23) · TWIST → BLEND (24) · SHAKE → DIST MOD (25) |
| DroneXXL  Macros | FWD → Macro 1 (20) · BACK → Macro 2 (21) · LEFT → Macro 3 (22) · RIGHT → Macro 4 (23) |
| AMGR  Grains | F/B → POS 1 (20) · L/R → SIZE 1 (21) · TWIST → DENS 1 (22) · SHAKE → JITTER (23) |
| AMGR  Filter | F/B → CUTOFF (20) · L/R → RES (21) · TWIST → DRIVE (22) |
| AMGR  Space | FWD → DLY MIX (20) · BACK → VB MIX (21) · TWIST → TIME (22) · L/R → WIDTH (23) |
| EVIL TUNER XXL  Grains | F/B → POSITION (20) · L/R → SIZE (21) · TWIST → PITCH (22) · SHAKE → CLOUD (23) |
| EVIL TUNER XXL  Filter | F/B → CUTOFF (20) · L/R → RESONANCE (21) · TWIST → FILTER ENV (22) |
| EVIL TUNER XXL  FX | FWD → DRY/WET (20) · BACK → VERB MIX (21) · TWIST → DELAY TIME (22) · SHAKE → SHIMMER (23) |
| CR1  Filter | F/B → CUTOFF (20) · L/R → RES (21) · TWIST → DRIVE (22) |
| CR1  Stretch | TWIST → SPEED (20) · F/B → FORMANT (21) · L/R → TUNE (22) |
| FM1EXXL  Selected Slot | FWD → SEL KNOB 1 (20) · BACK → SEL KNOB 2 (21) · LEFT → SEL KNOB 3 (22) · RIGHT → SEL KNOB 4 (23) |
| SQ8LMPC  Knobs | FWD → KNOB 1 (20) · BACK → KNOB 2 (21) · LEFT → KNOB 3 (22) · RIGHT → KNOB 4 (23) |
| Meta4MPCXXL  Knobs | FWD → Knob 1 (20) · BACK → Knob 2 (21) · LEFT → Knob 3 (22) · RIGHT → Knob 4 (23) · TWIST → Knob 5 (24) · SHAKE → Knob 6 (25) |
### L'CRONX DRUMS

| Preset | Movements → parameter (CC) |
|---|---|
| LXRXXL  Pots | FWD → POT 1 (20) · BACK → POT 2 (21) · LEFT → POT 3 (22) · RIGHT → POT 4 (23) |
| LXRXXL  Levels | FWD → DRUM1 (20) · BACK → SNARE (21) · LEFT → HIHATS (22) · RIGHT → CLP/CYM (23) · TWIST → VOLUME (24) |
| MAKINA  Sound | FWD → SOUND 1 (20) · BACK → SOUND 2 (21) · LEFT → SOUND 3 (22) · RIGHT → SOUND 4 (23) |
| MAKINA  Effects | FWD → EFFECT 1 (20) · BACK → EFFECT 2 (21) · LEFT → EFFECT 3 (22) · RIGHT → EFFECT 4 (23) |
| MAKINA  Voice A Filter | F/B → VOICE A FLTF (20) · L/R → VOICE A FLTQ (21) · TWIST → VOICE A FLTW (22) · SHAKE → VOICE A SRR (23) |
| DrLogueXXL  Kick | F/B → BD Tune (20) · L/R → BD Cutoff (21) · TWIST → BD Decay (22) · SHAKE → BD Drive (23) |
| DrLogueXXL  Snare | F/B → SD Tune (20) · L/R → SD Cutoff (21) · TWIST → SD Decay (22) · SHAKE → SD Snap.Lv (23) |
| DrLogueXXL  Hats | FWD → CH Decay (20) · BACK → OH Decay (21) · L/R → CH Cutoff (22) · L/R → OH Cutoff (23) · SHAKE → CH Redux (24) · SHAKE → OH Redux (25) |
| DrLogueXXL  Master | TWIST → Lim Drive (20) · F/B → Volume (21) |
| DINXXL  Drums | F/B → BD Carrier Tune (20) · L/R → Snare Tune (21) · TWIST → BD Carrier Fbk (22) · SHAKE → Hats Tom Cymb Dec (23) |
| DINXXL  FM | FWD → Op1 Fbk (20) · BACK → Op3 Fbk (21) · L/R → Op3 Tune (22) · TWIST → Op2 Vibra (23) |
| 303MPC  Acid | F/B → CUT OFF (20) · L/R → RES (21) · TWIST → ENV MOD (22) · SHAKE → ACCENT (23) · TURN → DECAY (24) |
| 808MPC  Tone | F/B → BD TONE (20) · L/R → SD TONE (21) · TWIST → BD DECAY (22) · SHAKE → ACCENT (23) · TURN → CY TONE (24) |
| 909MPC  Tone | F/B → BD TUNE (20) · L/R → SD TONE (21) · TWIST → BD DECAY (22) · SHAKE → TOTAL ACCENT (23) |
| 909MPC  Hats | FWD → CH DECAY (20) · BACK → OH DECAY (21) · TWIST → CRASH TUNE (22) · TWIST → RIDE TUNE (23) |
| HOMICIDE  Kick | F/B → PITCH (20) · L/R → COLOR (21) · TWIST → LENGTH (22) · SHAKE → FX (23) |
| HOMICIDE D  Duck | F/B → DEPTH (20) · TWIST → RELEASE (21) · L/R → SHAPE (22) |
| HOMICIDE S  Send | F/B → SEND (20) |
| BUSTEDXXL  Kompas | F/B → KOMPAS1 Latitude (20) · L/R → KOMPAS1 Longitude (21) · TWIST → KOMPAS1 Altitude (22) |
| BUSTEDXXL  Q-Links | FWD → Q-Link 1 (20) · BACK → Q-Link 2 (21) · LEFT → Q-Link 3 (22) · RIGHT → Q-Link 4 (23) |
### L'CRONX FX

| Preset | Movements → parameter (CC) |
|---|---|
| ALPHA  Voice | F/B → Pitch (20) · L/R → Formant (21) · TWIST → Gender (22) · SHAKE → Jitter (23) |
| ALPHA  Texture | FWD → Smear (20) · BACK → Density (21) · L/R → Stereo (22) · TWIST → Harmonics (23) |
| ALPHA  Mix | TWIST → Dry/Wet (20) |
| DISTRUCTION  Drive | F/B → Gain (20) · L/R → Bias (21) · TWIST → Mod (22) · SHAKE → Gain CV Amount (23) |
| DISTRUCTION  Tone | F/B → Crossover (20) · L/R → LPF In (21) · TWIST → LPF Out (22) |
| Loop-SaboteurXXL  Glitch | F/B → STUTTER (20) · L/R → PITCH (21) · TWIST → GLOBAL MIX (22) · SHAKE → CHANCE (23) |
| Loop-SaboteurXXL  Texture | FWD → DRIVE (20) · BACK → FOLD (21) · LEFT → TAPE (22) · RIGHT → SMEAR (23) |
| Loop-SaboteurXXL  Chaos | SHAKE → CHAOS (20) · TWIST → VARISPEED (21) · F/B → REVERSE (22) |
| MANTRA  Line A | F/B → A CUTOFF (20) · L/R → A FLT RES (21) · TWIST → A DLY MIX (22) · SHAKE → A DRIVE (23) |
| MANTRA  Line B | F/B → B CUTOFF (20) · L/R → B FLT RES (21) · TWIST → B DLY MIX (22) · SHAKE → B DRIVE (23) |
| MANTRA  Glitch | FWD → A GLT MIX (20) · BACK → A BUFFER (21) · TWIST → A STRETCH (22) · L/R → A LOF BIT (23) |
| MORI  Filter | F/B → CUTOFF (20) · L/R → RES (21) · TWIST → DLY (22) · SHAKE → TXT (23) |
| MORI  Grains | FWD → DENSITY (20) · BACK → GR SIZE (21) · TWIST → PITCH (22) · L/R → SPREAD (23) |
| MORI  Space | FWD → REV AMT (20) · BACK → AMNESIA (21) · TWIST → DUB (22) |
| PhyXXL  MS-20 | F/B → MS-20 Cutoff (20) · L/R → MS-20 LP Peak (21) · TWIST → MS-20 HP (22) · SHAKE → output Drive (23) |
| PhyXXL  WASP | F/B → WASP Cutoff (20) · L/R → WASP Peak (21) · TWIST → WASP In Drive (22) |
| PhyXXL  SEM | F/B → SEM Freq (20) · L/R → SEM Res (21) · TWIST → SEM Mode (22) |
| PhyXXL  Output | TWIST → output Dry / Wet (20) · FWD → Low Cut (21) · BACK → High Cut (22) |
| PlateauXXL  Space | F/B → Size (20) · L/R → Decay (21) · TWIST → Wet (22) · SHAKE → Mod Depth (23) |
| PlateauXXL  Tone | FWD → Reverb High (20) · BACK → Reverb Low (21) · TWIST → Pre-Delay (22) |
| RMXXXL  Perform | FWD → Build (20) · BACK → Break (21) · L/R → Filter (22) · TWIST → Echo (23) · SHAKE → Verb (24) |
| RMXXXL  Isolator | FWD → High (20) · BACK → Low (21) · TWIST → Mid (22) |
| RMXXXL  Cloud | F/B → Position (20) · L/R → Pitch (21) · TWIST → Density (22) · SHAKE → Texture (23) |
| SHER  Filters | F/B → FREQ 1 (20) · L/R → RESO 1 (21) · TWIST → FREQ 2 (22) · SHAKE → FM (23) |
| SHER  Mod | FWD → ENV 1 (20) · BACK → ENV 2 (21) · TWIST → SPEED (22) · L/R → DEPTH (23) |
| SHER  Mix | TWIST → WET (20) · F/B → INPUT (21) |
| Wreck  Filter | F/B → Flt Cut (20) · L/R → Flt Res (21) · TWIST → Ech Time (22) · SHAKE → Feedback (23) |
| Wreck  Mangle | FWD → Drv Drive (20) · BACK → Smr Mix (21) · TWIST → Sft Pitch (22) · L/R → Ech Mix (23) |
| XXL STRIP  Filters | F/B → LPF FRQ (20) · L/R → HPF FRQ (21) · TWIST → DRIVE (22) |
| XXL STRIP BUS  Squash | TWIST → THRESH (20) · F/B → MIX (21) · L/R → SC FRQ (22) |
| XXL STRIP MASTER  Master | F/B → DRIVE (20) · L/R → WIDTH (21) · TWIST → SPACE (22) · SHAKE → DENSITY (23) |
| XXL Pro  Tape | FWD → tape Wow (20) · BACK → tape Flutter (21) · TWIST → tape Rec Level (22) |
| reMixXXL  Deck 1 | F/B → deck 1 FILTER (20) · L/R → CROSSFADER (21) · TWIST → deck 1 FX 1 (22) |
| reMixXXL  Deck 1 EQ | FWD → deck 1 HIGH (20) · BACK → deck 1 LOW (21) · TWIST → deck 1 MID (22) |

## 8. Changing anything

- **A movement:** MENU > MOTION, tap it.
- **A control:** EDIT, tap the control, then its line under SENDS.

Each mapping screen has the channel, type, number, range, curve, invert, sensitivity, rise and fall speeds, dead zone, and for notes the note-on point and velocity. SAVE keeps your version as a new preset.

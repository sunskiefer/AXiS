# Changelog

## 0.1.15
- AXiS has its own icon: a gyroscope. Nothing else changed from 0.1.14.

## 0.1.14
- Built from 0.1.12. The Bluetooth sending is exactly 0.1.12's again: the tighter packing from 0.1.13 is removed.
- A hand held still no longer keeps the controls moving: a movement sends a new value only when it has really changed (about half a percent), and both ends of the range are always reached.
- The L'Cronx plugin presets keep 0.1.12's dead zone (so rest stays centred) with slightly less smoothing, so they follow the hand a little faster.

## 0.1.13
- Faster response over Bluetooth: messages are packed tighter (running status), so twice as many parameter moves fit in each Bluetooth packet (nine times as many for plain CCs).
- The L'Cronx plugin presets follow the hand more closely: less smoothing and a smaller dead zone. TUNING still sets this per movement.
- Confirmed on an Akai Force (3.9.1) with LXRXXL BAZZLINE 0.2.11: the phone's movements move the plugin's knobs with no MIDI Learn.

## 0.1.12
- Connection that worked for a minute and then dropped: when a device connects without a finished pairing, AXiS now starts the pairing itself from the open app, so the request is answered on the spot instead of timing out unseen. A finished pairing is what lets the other device recognise the phone again later.
- The "look again" nudge never runs while pairing is in progress, and is available again on every new connection.
- CONNECT shows the pairing state: paired YES / NO / PAIRING NOW.

## 0.1.11
- MOTION screen: every movement has its own big ON / OFF button, so you choose which movements send and which stay silent without opening each one.

## 0.1.10
- Fixed: the connection could drop and come back over and over. The "look again" nudge from 0.1.9 fired too soon and too often; it now waits 8 seconds after a device connects, gives it 6 seconds to answer, tries 3 times at most, and never fires again once a device has found MIDI.

## 0.1.9
- For a device that connects but never looks at the phone's MIDI (CONNECT showed "found MIDI on the phone: NO" while packets were delivered): AXiS now re-registers its MIDI service, which makes Android tell the device its services changed so it looks again. Up to 3 tries per connection; CONNECT shows how many.

## 0.1.8
- Fixed: 0.1.7 could stop a device from connecting to the phone at all. The Bluetooth start-up is back exactly as in 0.1.6. The CONNECT readout (found MIDI, switched MIDI on, delivered) stays.

## 0.1.7
- Bluetooth MIDI start-up follows the proven order: old services cleared, MIDI service registered first, and the phone only becomes visible once it is really there (before, a device could connect a moment too early and find no MIDI).
- MENU > CONNECT now shows what the other device actually did: found MIDI on the phone (YES/NO), switched MIDI on (YES/NO), and how many packets were delivered.

## 0.1.6
- Fixed: Bluetooth MIDI sent nothing to an already paired Force. AXiS waited for the Force to switch notifications on again, which a paired device does not do on reconnect, so every message (test note included) was thrown away. AXiS now sends to every device connected to it.

## 0.1.5
- LXRXXL BAZZLINE, LXRXXL ZYNTH and ZYNTH2 presets now send each plugin's own NRPN numbers, so moving the phone moves the knobs straight away with no MIDI Learn (needs LXRXXL BAZZLINE 0.2.11, LXRXXL ZYNTH 0.2.3, ZYNTH2 0.2.1, which switch MIDI control back on).
- All L'Cronx plugin presets are ALWAYS ON: moving the phone sends at once; FREEZE stops it.
- Bluetooth MIDI keeps each NRPN (CC 99, 98, 6, 38) together as one unit, so two parameters can never get mixed up.

## 0.1.4
- Bluetooth MIDI fixed: AXiS sent faster than Android allows (one packet in flight at a time), so most messages, test note included, were thrown away. Now one packet goes at a time, several messages per packet, and a CC / bend / pressure that changes again before it is sent keeps only its newest value.
- Bluetooth MIDI no longer demands an encrypted link, which hosts like the Force may never finish (they showed Connected but got nothing). It still only sends; anything a device sends to the phone is ignored.
- MENU > CONNECT shows DEVICE LISTENING: YES / NO and how many packets were sent and dropped.
- A preset written by hand without a channel now uses channel 16, not 1.

## 0.1.3
- Screen-down fixed: it is only for holding the phone without touching the screen. While screen-down every touch is ignored (SCREEN LOCKED), so a palm can't change a setting. SCREEN DOWN is no longer a movement you can map, and the Flip Screen-Down Switch preset is gone (old presets that used it send nothing for it).
- Channels: nothing uses MIDI channel 1 except the presets made for the Force's own pitch bend, mod wheel, breath, expression, foot, pressure and sustain (Mod Breath Exp Foot, Tilt Bend + Vibrato, Tilt Pressure + Bend, Theremin, the sustain in Light + Hand, Voice Follower). Every other preset and every new control or movement starts on channel 16; drums stay on 10; the CH 1-8 presets keep their named channels.
- L'Cronx plugin presets: 112 presets for the L'Cronx synths, drum machines and effects (groups L'CRONX SYNTHS / DRUMS / FX). Each movement sends its own CC from 20 up on channel 16 and shows the parameter it is meant for; link them with the Force's MIDI Learn and SEND ONE.
- Every movement and control mapping has a MEANT FOR name (the parameter it is meant to drive), shown in MOTION and editable.

## 0.1.2
- Mouse mode (Android 9+): the phone as a Bluetooth mouse: touchpad, LEFT / RIGHT click, scroll strip, AIR (pointer by turning the phone), pointer speed, MAKE VISIBLE and paired-device connect.
- AXiS receiver back as an optional extra, only for Wi-Fi straight into a Force / MPC; Bluetooth MIDI stays first and needs nothing installed.

## 0.1.1
- Removed the Wi-Fi receiver add-on: AXiS sends MIDI straight from the phone, nothing is installed on the other device.
- Bluetooth MIDI is now the main connection (first in SETUP, on by default there) for the Force, MPC and anything with Bluetooth MIDI.

## 0.1.0
- First build: motion sources (tilt, twist, shake, spin, push, compass with N/E/S/W, screen-down, lift, proximity, light, mic), touch controls, mapping per movement with sensitivity and rise/fall speeds, unlimited presets and factory bank, start-up setup and test, AXiS LINK (Wi-Fi to the AXiS receiver), network MIDI (RTP-MIDI), Bluetooth MIDI, home-network-only safety.
- AXiS receiver 0.1.0 for the Akai Force / MPC (MockbaMod add-on).

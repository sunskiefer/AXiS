AXiS 0.1.15

- AXiS-0.1.15-android.apk: the app for Android phones. Open it on the phone to install.
- AXiS-receiver-0.1.15-mpc-armv7.zip: optional, only for Wi-Fi straight into an Akai Force / MPC (MockbaMod). Bluetooth MIDI needs nothing installed.

Fully tested on an Akai Force (3.9.1) with an Android phone, 2026-12-19.

New in 0.1.15:
- AXiS has its own icon: a gyroscope. Nothing else changed from 0.1.14.

New in 0.1.14:
- Built from 0.1.12: the Bluetooth sending is 0.1.12's again (0.1.13's tighter packing is removed).
- A hand held still no longer keeps the controls moving; both ends of the range are always reached.
- L'Cronx plugin presets: 0.1.12's dead zone, slightly less smoothing.

New in 0.1.12:
- Pairing is started from the app when a device connects unpaired, and CONNECT shows paired YES / NO / PAIRING NOW. The nudge never runs during pairing.

New in 0.1.11:
- MOTION screen: an ON / OFF button on every movement.

Fixed in 0.1.10:
- The connection could drop and come back repeatedly. The "look again" nudge now waits 8 seconds, tries at most 3 times, and stops for good once the device has found MIDI.

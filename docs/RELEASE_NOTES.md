AXiS 0.1.12 (pre-release)

- AXiS-0.1.12-android.apk: the app for Android phones. Open it on the phone to install over the last version (presets kept).
- AXiS-receiver-0.1.12-mpc-armv7.zip: optional, only for Wi-Fi straight into an Akai Force / MPC (MockbaMod). Bluetooth MIDI needs nothing installed.

Bluetooth MIDI into an Akai Force works from 0.1.9 (test note and notes confirmed on a Force, 2026-12-19).

New in 0.1.12:
- Pairing is started from the app when a device connects unpaired, and CONNECT shows paired YES / NO / PAIRING NOW. The nudge never runs during pairing.

New in 0.1.11:
- MOTION screen: an ON / OFF button on every movement.

Fixed in 0.1.10:
- The connection could drop and come back repeatedly. The "look again" nudge now waits 8 seconds, tries at most 3 times, and stops for good once the device has found MIDI.

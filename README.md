# zig~zag pitch fader

A turntable-style pitch fader for [zig~zag](https://www.zig-zag.fm). Speed the music up or slow it down like a record, right from zig~zag's player bar.

## Video
[zig\~zag pitch fader on ZigZag FM, watch on YouTube](https://youtu.be/djQ3p8uqfiA)

## Screenshots
<img width="352" height="612" alt="Screenshot 2026-12-18 135526" src="https://github.com/user-attachments/assets/698cf777-106b-421e-a632-0dd12bf55317" />

## Features
- **Pitch fader** with **±8%** and **±16%** ranges, like a Technics deck (double-click it for 0)
- **Nudge buttons**: −1, −0.1, +0.1, +1 (the mouse wheel over the fader nudges too)
- **Key lock**: change the tempo but keep the key, like a CDJ's master tempo
- **Adjusted BPM** readout when zig~zag shows the track's BPM
- **Back to 0 on each new track** (optional)
- **Move it anywhere**: drag the fader by its handle; tick *keep open* to leave it out while you browse
- **Boat parties**: switches itself off so you stay in sync with everyone on the boat

## Why it's off in boat parties
In a boat party everyone hears the same track at the same moment. Speeding up or slowing down would put you out of sync with the boat, so the fader pauses while you're on board and picks up again when you leave.

A "key only" mode (change the pitch, keep the speed) was tested, but it isn't possible to do cleanly from a userscript: it means processing the sound inside YouTube's player, and YouTube's security rules block the clean way to do that. The only method left caused crackling, even when it didn't change the sound at all.

## Keys
| Windows | Mac | |
|---|---|---|
| Ctrl+Alt+↑ / ↓ | Ctrl+Option+↑ / ↓ | nudge ±0.1% (hold Shift for 1%) |
| Ctrl+Alt+0 | Ctrl+Option+0 | back to 0 |

## Install
1. Install [Tampermonkey](https://www.tampermonkey.net/) (or Violentmonkey).
2. Open `zigzag-pitch.user.js` from the latest release and click **Install**.
3. Reload zig~zag. The **±0.0%** button appears just left of the volume.

The script runs on zig\~zag and inside its YouTube player (that's how it changes the speed), so keep both of its @match lines if you edit its settings.

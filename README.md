# zig~zag pitch fader

A turntable-style pitch fader for [zig~zag](https://www.zig-zag.fm). Speed the music up or slow it down like a record, right from zig~zag's player bar.

## Video
[zig~zag pitch fader on ZigZag FM, watch on YouTube]([https://youtu.be/AMtiHZoUF2M](https://youtu.be/djQ3p8uqfiA))

##Screenshots
<img width="244" height="478" alt="Screenshot 2026-12-18 135513" src="https://github.com/user-attachments/assets/ddc2f506-7563-49da-a835-f9078b14efab" />
<img width="352" height="612" alt="Screenshot 2026-12-18 135526" src="https://github.com/user-attachments/assets/385469ee-1e4b-430e-aa1d-9a1978658672" />

## Features
- **Pitch fader** with **±8%** and **±16%** ranges, like a Technics deck (double-click it for 0)
- **Nudge buttons**: −1, −0.1, +0.1, +1 (the mouse wheel over the fader nudges too)
- **Key lock**: change the tempo but keep the key, like a CDJ's master tempo
- **Adjusted BPM** readout when zig~zag shows the track's BPM
- **Back to 0 on each new track** (optional)
- **Move it anywhere**: drag the fader by its handle; tick *keep open* to leave it out while you browse
- **Boat parties**: switches itself off so you stay in sync with everyone on the boat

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

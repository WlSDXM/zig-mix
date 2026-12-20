# zig\~deck

DJ tools for [zig\~zag](https://www.zig-zag.fm), right in its player bar. Formerly **zig\~zag pitch fader**.

## Screenshots
<table>
  <tr>
    <td align="center"><img height="300" alt="zig~deck panel" src="https://github.com/user-attachments/assets/2abeb466-7285-4c10-9bf3-a9a28ab8e832" /></td>
    <td align="center"><img height="300" alt="zig~deck full view" src="https://github.com/user-attachments/assets/bf565d4a-6f1c-4d95-9ba7-10d71bf01777" /></td>
  </tr>
  <tr>
    <td align="center"><sub>the panel</sub></td>
    <td align="center"><sub>full view ⤢</sub></td>
  </tr>
</table>

## Features
- **Pitch fader** with **±8%**, **±16%** and **±30%** ranges, nudge buttons, pitch bend and **slowed** / **sped up** presets
- **Key lock**: change the tempo but keep the key, like a CDJ's master tempo
- **BPM sync**: matches each new track to the tempo of the last one; beat detection finds the BPM and beat 1 when zig\~zag doesn't know it
- **Track info**: key in Camelot notation, whether it mixes with the last track, and a bar / phrase counter
- **Hot cues** (4 per track, remembered), **loops** (1 / 2 / 4 / 8 beats, halve / double), **beat jump**, **quantize**, **slip mode**, **tap tempo**, **auto-cue**
- **EQ**: bass / mid / treble with kills
- **Echo**: beat-synced, with **echo hold** and **echo out**
- **FX**: filter, reverb (6 spaces), flanger, phaser, trance gate, auto-pan, radio, saturation, bitcrush, vinyl crackle, riser, reverb out, tape stop, plus **snapshots** of your EQ + FX
- **Fades** between tracks and quick fades when you skip, **vinyl brake & spin-up**, a **countdown** and **beat light** on the button
- **Mix log** you can copy as a tracklist
- **MIDI controllers**: teach any pad, knob or jog wheel any action with *learn* (pad lights on controllers that have them)
- **Full view** with every section at once, a spinning boat logo, and a frosted look that follows your zig\~zag theme's colours
- **Boat parties**: the pitch fader waits while you're on a boat so you stay in sync; EQ, echo, FX and fades only change what *you* hear, so they keep working

## Keys
| Windows | Mac | |
|---|---|---|
| Ctrl+Alt+↑ / ↓ | Ctrl+Option+↑ / ↓ | nudge ±0.1% (hold Shift for 1%) |
| Ctrl+Alt+← / → (hold) | Ctrl+Option+← / → (hold) | pitch bend |
| Ctrl+Alt+1–4 | Ctrl+Option+1–4 | hot cue (Shift to clear) |
| Ctrl+Alt+L | Ctrl+Option+L | loop 4 beats / stop |
| Ctrl+Alt+E (hold) | Ctrl+Option+E (hold) | echo out |
| Ctrl+Alt+0 | Ctrl+Option+0 | back to 0 |

## Install
1. Install [Tampermonkey](https://www.tampermonkey.net/) (or Violentmonkey).
2. Open `zigzag-deck.user.js` from the latest release and click **Install**.
3. Reload zig\~zag. The **±0.0%** button appears just left of the volume.

Already have **zig\~zag pitch fader**? It updates to zig\~deck by itself, and your settings carry over.

The script runs in two places: on zig\~zag (the panel) and inside zig\~zag's YouTube player (for speed and sound), so leave all of its `@match` lines on.

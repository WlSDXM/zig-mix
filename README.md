# zig\~mix

DJ tools for [zig\~zag](https://www.zig-zag.fm), right in its player bar. Formerly **zig\~zag pitch fader** and **zig\~deck**.

## Demo
▶ [Watch zig\~mix in action on YouTube](https://youtu.be/fpxjiHh_NSo)

## Screenshots
<img width="601" height="520" alt="zig~mix panel" src="https://github.com/user-attachments/assets/cf1df50f-daf1-4039-97f5-32c46d471090" />

<img width="1366" height="767" alt="zig~mix full view" src="https://github.com/user-attachments/assets/b4951698-e594-4732-9fbc-a60c8726173f" />

## Features
- **Pitch fader** with **±8%**, **±16%** and **±30%** ranges, nudge buttons, pitch bend and **slowed** / **sped up** presets
- **Key lock**: change the tempo but keep the key, like a CDJ's master tempo
- **BPM sync**: matches each new track to the tempo of the last one; beat detection finds the BPM and beat 1 when zig\~zag doesn't know it
- **Track info**: key in Camelot notation, whether it mixes with the last track, and a bar / phrase counter
- **Hot cues** (4 per track, remembered), **loops** (1 / 2 / 4 / 8 beats, halve / double), **beat jump**, **quantize**, **slip mode**, **tap tempo**, **auto-cue**
- **EQ**: a DJ-mixer **isolator** or classic mixer EQ, bass / mid / treble with kills, plus a **gain** slider and **auto-gain** that evens out loud and quiet tracks
- **Echo**: beat-synced (1/8 to 2 beats) in four styles (digital, tape, dub, delay), with a tone knob, ping-pong, **echo hold** and **echo out**. Letting go fades the repeats out smoothly
- **FX**: 24 dB filter with resonance, reverb (6 real-sounding spaces), flanger, phaser, trance gate, auto-pan, radio, saturation, bitcrush, vinyl crackle, riser (it can fade out over a bar when you let go), reverb out, tape stop, **rewind** (the track spins backwards and drops back in), plus **snapshots** of your EQ + FX
- **Fades** between tracks and quick fades when you skip, **vinyl brake & spin-up**, a **countdown** and **beat light** on the button
- **Sample pads**: four pads for your own sounds (air horns welcome)
- **Mix log** you can copy as a tracklist
- **Backup**: export and import your settings, MIDI mappings, snapshots and cues as one file
- **MIDI controllers**: teach any pad, knob or jog wheel any action with *learn* (pad lights on controllers that have them)
- **Soundboard pads**: put zig\~zag's Captain Soundboard and siren on your MIDI pads, including a held pad for the siren's TRIG
- **Full view** with every section at once, a spinning boat logo, and a frosted look that follows your zig\~zag theme's colours
- **Pop-out window**: put the panel in its own window, on another monitor if you like (your browser may ask to allow pop-ups)
- **Boat parties**: the pitch fader, tape stop and rewind wait while you're on a boat so you stay in sync; EQ, echo, FX, samples and fades only change what *you* hear, so they keep working

## Why the pitch fader pauses in boat parties
- **Everyone on a boat hears the same moment of the same track.** zig\~zag keeps every passenger in sync with the captain. Speeding up or slowing down would drift you away from everyone else, and zig\~zag would keep pulling you back.
- **A "key only" mode doesn't work either.** Changing the key without changing the speed means processing the sound inside YouTube's player. YouTube's security rules block the clean way to do that, and the only way left adds crackles, even when it changes nothing.
- **So on a boat, the fader waits** and comes back as soon as you're on your own again. EQ, echo, FX and fades still work, because they only change what *you* hear.

## Maybe someday: captain FX
Right now zig\~mix only changes what *you* hear. On a boat, the other passengers hear the plain track.

A future idea is **captain FX**: when you're captain, your EQ, filter, FX, echo and sample hits would play for everyone on the boat. That works best built into zig\~zag itself, so if enough people are interested, I'll ask the zig\~zag devs about it. Want it? Star the repo or open an issue saying so.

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
2. Open `zigzag-mix.user.js` from the latest release and click **Install**.
3. Reload zig\~zag. The **±0.0%** button appears just left of the volume.
   
Already have **zig\~zag pitch fader**? It updates to zig\~mix itself, and your settings carry over.

The script runs in two places: on zig\~zag (the panel) and inside zig\~zag's YouTube player (for speed and sound), so leave all of its `@match` lines on.

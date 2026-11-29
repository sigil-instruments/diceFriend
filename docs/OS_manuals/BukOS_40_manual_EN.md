# Buk_OS - LEFT manual

Version: 2026-11-29 (v6.2). Hardware: diceFriend LEFT, Teensy 4.0.

Buk_OS is a percussive complex oscillator with a loose West Coast accent. A carrier with a sub octave is phase-modulated by a second oscillator, pushed through a three-stage wavefolder and played through a vactrol-style low pass gate. Every strike opens the gate, so the sound is bright and folded at the attack and dark and round in the tail, then silence until the next strike. A chaotic shift register (rungler) chooses the next pitch and nudges the timbre and FM on every step, so AS plays its own wandering, microtonal melodies.

In TS the instrument becomes a clean voice: pads strike it, and MIDI notes play it exactly as written.

## Quick start

1. Start in AS with the switch on the NS layer. Buk_OS plays by itself from its internal clock.
2. P1 sets the pitch, P5 how often it strikes (with an external clock: how many of the steps it strikes), P4 how long each strike rings.
3. Raise P2 (FM) and P3 (FOLD) for brighter, harder strikes. Raise P6 for drive and a short metallic space.
4. Switch to SHIFT. P1 sets how far the melody jumps, P5 how restless it is. P3 above about 60% opens the cross-feedback: this is the noisy end of the instrument.
5. Tap DICE for a new melody seed and the next octave.

## Modes and layers

Hold DICE without SHIFT for about 3 seconds to switch between:

- AS: the internal clock (or CV / MIDI Clock) strikes the voice; the rungler picks the notes.
- TS: silent at rest. The pads and MIDI notes play the voice.

The lower switch position selects the NS layer, the upper position the SHIFT layer. After changing layer, mode, DICE or a MIDI CC, each knob keeps its stored value until it is moved by about 8% of its range; it then glides to the knob position over 200 ms, without a jump.

## Controls

| Knob | NS layer | SHIFT layer |
|---|---|---|
| P1 | PITCH: base note, about C2-C5 (plus the DICE octave) | RANGE: how far the rungler melody jumps, up to about ±19 semitones |
| P2 | FM: depth of the phase modulation | RATIO: modulator ratio, from slow sub-audio wobble through harmonic to inharmonic (about 7.4×) |
| P3 | FOLD: wavefolder drive | SYMMETRY: fold bias; above about 60% it also opens the cross-feedback (folder back into the modulator) |
| P4 | DECAY: ring time of the low pass gate | GATE: from a plain VCA to a resonant low pass |
| P5 | RATE: internal clock, about one strike every 1.6 s up to about 15 per second. With an external clock: DENSITY, from about one step in 16 to every step | CHAOS: rungler randomness, timing jitter and (external clock) random rests |
| P6 | DRIVE / SPACE: saturation and a short stereo comb space | MICRO: microtonal grid of the melody (12 to 31 steps per octave) and stereo spread |

FM, FOLD and the gate are linked the way a low pass gate is linked to its source: the brighter the strike, the more of the FM and fold you hear at the attack, and both close as the strike dies away.

## AS mode

With the internal clock, every tick of P5 strikes the voice. On every step the rungler shifts its register: it picks the next note within RANGE on the MICRO grid and shifts the timbre and FM a little. CHAOS decides how often the register is disturbed and how unevenly the clock runs.

With an external clock (CV or MIDI Clock) the clock is a grid. The rungler steps on every clock, so the melody stays locked to the tempo, but not every step is struck: the rungler register decides which steps play, and P5 becomes DENSITY. At the top every step plays, in the middle about a third to a half, at the bottom about one step in 16. With low CHAOS the register repeats, so the rhythm becomes a recognisable, irregular figure; CHAOS loosens it and adds random rests.

The pads work as live modulators:

- T1 (hold): bends the pitch up (up to a fifth) and adds fold.
- T2 (hold): bends the pitch down (up to a fourth) and adds cross-modulation.
- T3: tap for an extra strike and a rungler step; holding adds FM.

Pressure (how much of the pad you cover) sets the depth.

## TS mode

TS is silent at rest.

- Pads: T1 strikes the current melody note, T2 a fifth above it, T3 an octave above it and steps the rungler. A held pad keeps the gate open; release lets the strike ring out.
- MIDI notes play the voice cleanly: the exact note, no rungler offset and no rungler timbre changes. The gate stays open while the key is held (also beyond 30 seconds), Note Off lets it ring out, and the pitch is kept through the release. Velocity sets the strike strength. Buk_OS is monophonic: a new note takes over the voice.
- A pad strike returns the pitch to the rungler melody until the next MIDI note.

## DICE

- Tap DICE (NS): new rungler seed, next octave (+0, +1, +2 and back) and a strike.
- Hold DICE (NS) for about 3 seconds: AS / TS.
- Hold SHIFT + DICE for about 3 seconds: panic. All knob values return to their defaults, mutes are cleared, the voice and its space are reset.
- With SHIFT up, hold DICE and tap a pad: mute or unmute that pad (in TS a mute also cuts the tail). The pad LED goes dark while muted.
- Hold SHIFT + DICE for 10 seconds: Teensy bootloader (the panic fires on the way).

## Level

Every strike is levelled by a gentle stabiliser that listens only to the first 150 ms of each strike and then holds, so strikes sit at a steady level while the natural decay of the gate stays intact.

## Clocking

Clock priority is CV1, then CV2, then MIDI Clock, then the internal clock.

- CV1: a pulse counts only if it is at least 50 µs long; CV1 takes over after two edges 1 ms to 10 s apart. Every edge then steps the rungler; DENSITY (P5) decides whether it strikes. Single spikes on an unpatched CV1 are ignored.
- CV2: rising edges are a second clock (the first edge must follow another within 50 ms to 3 s; once CV2 leads, edges at least 20 ms apart count).
- MIDI Clock is received at 24 PPQN; every 6 clocks (a 16th) is one step in AS, struck according to DENSITY (P5). It is blocked for 20 seconds after the last CV edge.
- The internal clock returns after 30 seconds without an active external source.

## CV inputs

- CV1: priority clock (see above).
- CV2: the level adds FM and fold (below about 3% it does nothing); rising edges are a second clock.

## USB MIDI

Buk_OS appears over USB as `diceFriend v.01`.

In:

- AS: Note On sets the base pitch while the key is held and forces a strike plus a rungler step.
- TS: Note On plays the note cleanly; Note Off (or Note On with velocity 0) releases it.
- MIDI Clock 24 PPQN, Start and Continue reset the clock count.
- CC20-25: NS P1-P6. CC26-31: SHIFT P1-P6. CC123: release the note.

Out (channel 1):

- One short note per strike from the internal clock, CV or a pad, at most one note every 22 ms. Silent steps send nothing.
- Strikes caused by incoming MIDI are never sent back, and incoming data is not echoed to the USB port.

## LEDs

- NS LED / SHIFT LED: active layer.
- LED 0: output activity.
- LEDs 1-3: full brightness while pad T1-T3 is touched; otherwise they show the rungler bits. Dark when the pad is muted.
- DICE: a short flash of LED 3.

## Patch ideas

### Wooden strikes

FM and FOLD low, DECAY short, GATE high, RATE around 40%, RANGE around 30%. Dry, round, wooden strikes walking through a small melody.

### Metal

RATIO above 70%, FM high, DECAY long, DRIVE / SPACE around 60%. Inharmonic, bell-like strikes that bloom at the attack and close into a dark ring.

### Noise end

SYMMETRY at the top, FOLD and FM high, CHAOS high. The cross-feedback turns every strike into a burst of folded noise.

### Play from the score

Switch to TS, send MIDI notes from a sequencer, set DECAY and GATE to taste: a clean, percussive voice that plays exactly what is written.

## Bootloader

Hold SHIFT + DICE for 10 seconds to enter the Teensy bootloader, then load `BukOS_40_L.hex` with Teensy Loader.

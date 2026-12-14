# 8b_OS - LEFT manual

Version: 2026-12-14 (v0.3). Hardware: diceFriend LEFT, Teensy 4.0.

8b_OS is a lo-fi sampler that lives its own life. Two 8-bit loopers are read by a granular player and crushed by DUSICIEL (Polish for "the strangler"): an absurdly over-driven compressor that lifts every bit of noise, crackle and hiss between the sounds by up to 56 dB. A collector makes the raw material: shreds of chip tunes and melodies, 1-bit noise, field sounds, objects in a room and radio. Dirt and fog finish it off.

## Quick start

1. Start in AS with the switch on the NS layer. Both loops are already filled with collector material and play through the grains.
2. Turn P1 SOURCE to choose what the collector makes. Turn P5 DUSICIEL up and listen to the silences come alive.
3. Touch T1 to start recording a new loop A; touch it again to close it. Do the same with T2 for loop B.
4. Hold T3 to CHOKE everything into DUSICIEL.
5. Tap DICE for a storm and new settings.

## Touch and hold

- **Touch** is the moment a finger lands on a pad.
- **Hold** means the finger stays on the pad. A held action lasts exactly as long as the hold and ends on release.
- A record or overdub touch held for 350 ms or longer works only while held (momentary).

## Modes and layers

Hold DICE without SHIFT for about 3 seconds to switch between:

- AS: both loops and the collector play by themselves.
- TS: each source sounds only while its pad is held (or while a MIDI note or a clock pulse opens it).

Switching modes releases the pads and the choke.

The lower switch position selects the NS layer, the upper position the SHIFT layer. After changing layer, mode, DICE or a MIDI CC, each knob keeps its stored value until it is moved by about 8% of its range; it then glides to the knob position over 200 ms, without a jump.

## Controls

| Knob | NS layer | SHIFT layer |
|---|---|---|
| P1 | SOURCE: what the collector makes, left to right: chip, melody shreds, noise, field, objects, radio | BREATH: DUSICIEL attack and release, from a fast snap to a slow breath (about 0.1 ms / 30 ms to 60 ms / 3 s) |
| P2 | TIME A: playhead speed of loop A. Centre: frozen (the grains keep playing). Right: forward, 0.25x to 2x. Left: reverse | WHO CHOKES WHOM: centre: nobody. Right: loop A ducks loop B. Left: loop B ducks loop A |
| P3 | TIME B: the same for loop B | DIRT: hiss, mains hum, crackle, dropouts and bit flips written into the loops |
| P4 | GRAIN: grain size, about 8 ms to 600 ms; small grains also jump around more | FEEDBACK: the output is written back into the loops; with PITCH away from the centre it climbs or falls on every pass |
| P5 | DUSICIEL: threshold, ratio and make-up on one knob, up to about +56 dB in the silences | DENSITY: how often the collector makes new events, and the speed of the internal steps (0.5 to 12 per second) |
| P6 | FOG: bit depth (8 down to 3 bits), sample rate (16 down to 2 kHz) and a dull low-pass | PITCH: grain pitch, ±24 semitones in semitone steps |

## The sound

Three parts make the sound: the collector makes the material, the loops and grains hold and replay it, and DUSICIEL strangles the result.

### Collector

The collector makes short events at 16 kHz, drawn around the SOURCE knob:

- CHIP: pulse arpeggios, laser drops, 4-bit triangles.
- MELODY: shreds of melodies on a music box, toy organ or whistle, detuned and wobbling like an old tape, cut off mid-phrase.
- NOISE: pitched 1-bit noise, falling noise sweeps, stepped data.
- FIELD: birds, water drops, insects, frogs, over a bed of wind, rain or rumble.
- OBJECTS: creaks, metal clanks, muffled voices behind a wall, a clock.
- RADIO: jumping squares, tuning whistles, morse.

Melodies and chip are kept short, quiet and buried in the fog.

### Loops and grains

Loops A and B hold up to 8 seconds each, in signed 8 bits at 16 kHz. At power-up both are pre-recorded from the collector (about 3 and 5 seconds). Eight grains per loop read them. TIME moves the playhead, PITCH transposes the grains separately from TIME, and GRAIN sets their size.

### DUSICIEL

A compressor pushed to absurdity. The quieter the moment, the more it lifts it: noise, crackle and bit flips between the sounds come forward. Its threshold drifts slowly by itself. Its gain reduction shrinks the grains, bends their pitch and wakes up the dirt. CV2 is its external side-chain.

## AS mode

NS layer:

- T1 / T2: loop A / B. An empty loop: touch starts a new recording, the next touch closes it (8 s at most). A full loop: touch toggles overdub. A touch held 350 ms or longer records or overdubs only while held.
- T3 hold: CHOKE. DUSICIEL goes to the end and the grains freeze.

SHIFT layer:

- T1 / T2 touch: chop loop A / B (jump to one of 8 slices).
- T3 touch: a collector event now.

## TS mode

NS layer:

- T1 / T2 hold: loop A / B sounds while held; the touch also chops.
- T3 hold: the collector sounds while held; the touch makes a new event.

SHIFT layer:

- T1 / T2: record / overdub, as on the AS NS layer.
- T3 hold: CHOKE.

## DICE

- Tap DICE (NS): new NS knob values, the playheads scattered, the MIDI pitch reset and a storm of about 1.5 seconds: dense jumping grains, heads thrown around, a hit into DUSICIEL, two or three collector events and bit flips into the loops.
- With SHIFT up, tap DICE (shorter than 1 s): new SHIFT knob values and a smaller storm.
- With SHIFT up, hold DICE and touch a pad: clear loop A (T1), loop B (T2) or both (T3). Releasing DICE then does nothing else.
- Hold DICE (NS) for about 3 seconds: AS / TS.
- Hold SHIFT + DICE for 10 seconds: Teensy bootloader.

## Clocking and triggers

- Priority: CV1, then MIDI Clock, then the internal clock. MIDI Clock is blocked for 20 seconds after the last CV1 edge. The internal clock returns only after 30 seconds without an external clock.
- One step = a chance of a collector event and a push to the grains. In TS a step also opens all sources for 220 ms.
- The internal clock runs in AS only, at the DENSITY rate.
- CV1: a pulse counts only if it is at least 50 µs long; CV1 takes over after two edges 1 ms to 10 s apart. Single spikes on an unpatched CV1 are ignored. This also means the first pulse after a long silence is skipped.
- MIDI Clock is received at 24 PPQN; every 6 clocks (a 16th) is one step. Stop stops the steps; Start or Continue resumes.

## CV inputs

- CV1: priority step trigger (see above).
- CV2: external side-chain level for DUSICIEL: the higher the voltage, the harder it ducks. Below about 3% it does nothing, so an unpatched input has no effect.

## USB MIDI

8b_OS appears over USB as `diceFriend v.01`. Notes are received on every channel except 16.

In:

- AS: Note On transposes the grains to the note, makes a collector event at that pitch and hits DUSICIEL. It is always audible.
- TS: Note On sets the pitch and opens all three sources. Note Off (or velocity 0) closes them.
- MIDI Clock 24 PPQN, Start, Continue, Stop.
- CC20-25: NS P1-P6. CC26-31: SHIFT P1-P6. CC74: like CV2 (the higher of the two counts, for 30 seconds after the last CC74). CC117 on channel 1: Remote DICE (a NS roll). CC120 / CC123: release the note.

Out:

- Channel 16: collector events as short notes, at most one note every 20 ms. Notes on channel 16 coming in are ignored (echo protection).
- Channel 1: knob changes as CC20-31, CV2 as CC74, the DUSICIEL gain reduction as CC75.
- 8b_OS sends no MIDI Clock. Incoming data is never echoed to the USB port.

## LEDs

- NS LED / SHIFT LED: active layer.
- LED 0 / LED 1: loop A / loop B. Blinking: recording a new loop. Steady: overdub. Otherwise the loop level. A full flash on a clear.
- LED 2: DUSICIEL breathing; dark = crushed.
- LED 3: crackles and bit flips; full on DICE, dim on MIDI or CV input.
- Mode change: two flashes of LED 0+1 (TS) or LED 2+3 (AS).

## Level

A slow stabiliser at the end keeps the long-term level steady (+8 / -6 dB at most). DUSICIEL makes the loudness of the moments; the stabiliser only keeps the overall level in place.

## Patch ideas

### Radio in the next room

SOURCE on radio, FOG around 60%, DUSICIEL high, BREATH slow. The tuning whistles come and go through the noise.

### Birds on a broken tape

SOURCE on field, TIME A slightly reversed, GRAIN large, DIRT around 50%. Record a few seconds into loop B and let both loops drift.

### Rising staircase

FEEDBACK around 50%, PITCH +12. Each pass of the loop climbs an octave higher into the fog.

### Strangled duet

WHO CHOKES WHOM fully right, DUSICIEL at maximum. Loop A pushes loop B down, and DUSICIEL lifts what is left.

## SetlistOS

8b_OS can run as a SetlistOS slot. DICE + pad on the NS layer belongs to the setlist selector; the 8b_OS clear gestures are on the SHIFT layer.

## Bootloader

Hold SHIFT + DICE for 10 seconds to enter the Teensy bootloader, then load `8b_OS_40_L.hex` with Teensy Loader.

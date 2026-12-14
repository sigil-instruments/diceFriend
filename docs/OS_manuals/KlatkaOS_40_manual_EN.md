# KlatkaOS - LEFT manual

Version: 2026-12-14 (v0.4). Hardware: diceFriend LEFT, Teensy 4.0.

KlatkaOS ("klatka" is Polish for cage) sits somewhere between a burst generator and a Geiger counter on steroids. It has very little source sound and a lot of what happens to it. Avalanches of soft, organic noise grains strike a resonant object tuned by random voltages, not notes. The object is pushed into fixed resonant bands that start talking by themselves, then into a long delay with a spring in the loop, where the tails mutate on every pass. Parasitic crosstalk adds beatings and ghost oscillators. At the end, the CAGE holds it all back: the harder the sound pushes, the tighter the bars. It is made to be played from a modular system through CV.

## Quick start

1. Start in AS with the switch on the NS layer. KlatkaOS clicks, rings and echoes by itself.
2. Touch T1 for an avalanche. Hold T1 and the avalanche keeps going and grows for 2 seconds.
3. Turn up P4 FEEDBACK and P5 TIME for long tails. Turn P6 CAGE to the right and listen to the sound being held down.
4. Tap T2 to freeze the loop. Tap it again to let it go.
5. Tap DICE for new settings and new voltages.

## Touch and hold

- **Touch** is the moment a finger lands on a pad.
- **Hold** means the finger stays on the pad. A held action lasts exactly as long as the hold and ends on release.
- The pads do the same thing on the NS and SHIFT layers.

## Modes and layers

Hold DICE without SHIFT for about 3 seconds to switch between:

- AS: the Geiger process runs by itself, with avalanches and silences. Pads and CV shape it.
- TS: no clicks at rest. Clicks flow only while a gate is open: T1 held, CV1 high, a held MIDI note or a clock pulse. The loop tails keep ringing after the gate closes.

Switching modes releases the pads and the freeze.

The lower switch position selects the NS layer, the upper position the SHIFT layer. After changing layer, mode, DICE or a MIDI CC, each knob keeps its stored value until it is moved by about 8% of its range; it then glides to the knob position over 200 ms, without a jump.

## Controls

| Knob | NS layer | SHIFT layer |
|---|---|---|
| P1 | RATE: base click density, from one click every few seconds to about 60 per second; it drifts slowly by itself | GRAIN: length and colour of each click, from a bright 0.4 ms tick to a dark 30 ms puff of noise |
| P2 | AVALANCHE: how much each click raises the chance of the next. Left: even, separate clicks. Right: long avalanches and deep silences | STRUCTURE: the ÷N counter (every 1 to 16 clicks) and the number of voltage stages (2 to 8). Left: jumpy, right: slow evolution |
| P3 | Q: the struck object, from a dry knock (Q about 1.5) to long ringing (Q about 300) | EQ DRIVE: how hard the object is pushed into the fixed resonant bands; past halfway the bands feed themselves and start talking |
| P4 | FEEDBACK: delay feedback; the top of the range goes past unity, held by the inner cage | SPRING: spring reverb inside the delay loop, metal and dirt |
| P5 | TIME: delay time, 20 ms to 2.9 s; changes glide like tape and bend the pitch | MUTATION: how much the tails change on each pass: tone and time drift, grains read from the loop memory, octaves and reverse at the top |
| P6 | CAGE: how tightly the sound is held, from loose to a deep, breathing squeeze; the overall level stays about the same | BLEED: crosstalk between the parts, ground-return modulation and ghost oscillators |

## How the sound is made

### Geiger

Clicks fire at random. Each click raises the chance of the next for a short time, so they come in avalanches, then die out. AVALANCHE sets how strong and how long this chain reaction is. Every click is a short grain of noise with its own colour, envelope and stereo position. Short grains also carry a tiny tick.

### The struck object

Each grain strikes one of three band-pass filters with variable Q. Their frequencies come from random voltages stored in a stage sequencer. A ÷N counter counts the clicks, and every N-th click moves to the next stage. Now and then a stage redraws one of its voltages, so the structure slowly changes. A click can also give one filter a small random voltage jump, a ping. A comparator watches the object's energy and drives a 3-bit binary counter. Its bits shift filter frequencies, lengthen the grains and change the spring. Structure comes out of voltages, not notes.

### Fixed resonant bands

Six fixed, non-harmonic resonant bands sit after the object. EQ DRIVE pushes the object into them. Past about halfway the bank feeds itself back and resonances appear without any new clicks. The amount breathes slowly, so the talking comes and goes.

### Loop

A delay of up to 2.9 seconds with a spring in its loop: each echo comes back more metallic. The tone and the delay time wander slowly. A granular reader takes short pieces from the loop memory, sometimes an octave up, an octave down or reversed, and mixes them back in. MUTATION sets how much of this happens. An inner limiter keeps the loop from running away, even with FEEDBACK past unity.

### Bleed

The level of each filter modulates its neighbour's frequency. A shared "ground return", a low-passed sum of everything, leaks back into the object, wobbles the delay time and slightly modulates the output level. When the system gets loud, BLEED brings in a pair of nearly equal ghost oscillators on one of the fixed bands, and they beat against each other.

### Cage

The output passes through a breathing compressor. The louder the sound pushes, the deeper it is pressed down, the darker it gets and the more it trembles. CAGE does not turn the volume down: an automatic make-up keeps the overall level about the same, so turning it up flattens the sound instead. Clicks and avalanches hit the bars, the quiet bed between them swells up, and the sound breathes. A quiet organic bed of brown noise whispers through the object in AS, so the cage always has something to hold.

## AS mode

- T1 touch: an avalanche now. T1 hold: the avalanche is sustained and grows denser for 2 seconds; on release it dies out naturally.
- T2: FREEZE (see below).
- T3 touch: scatter: new voltages for the current stage, a ping on every filter and new reads of the tails. T3 hold: shake: the voltages are redrawn about every 120 ms while you hold.
- CV1 edges move the stage sequencer and add a small burst. MIDI Clock steps only move the stages: the object changes in time with the DAW, but the clock does not tap the beat.

## TS mode

- T1 hold: a gate. Clicks flow while you hold; the touch itself fires a burst. On release the clicks stop almost at once and the tails stay.
- T2: FREEZE (see below).
- T3 hold: SQUEEZE: the cage slams shut within about 30 ms. On release it springs open over about 300 ms.
- CV1 is a gate: the clicks flow for as long as CV1 stays high, at least 25 ms and at most 10 seconds. Gate length = avalanche length.
- A MIDI clock step opens the gate for 120 ms.

## Freeze

T2 freezes the loop in both modes: new sound is cut from the delay input, and what is in the loop keeps circulating without fading. Mutation drops to 30%, so the frozen loop still moves a little.

- A short tap (under 350 ms) latches the freeze on or off.
- A hold of 350 ms or longer freezes only while held.

LED 1 is fully lit while the loop is frozen.

## DICE

- Tap DICE (NS): new NS knob values within safe ranges, new voltages for every stage, and MIDI tuning released.
- With SHIFT up, tap DICE: new SHIFT knob values and a scatter.
- With SHIFT up, hold DICE and touch any pad: clear the loop memory and release the freeze. Releasing DICE then does nothing else.
- Hold DICE (NS) for about 3 seconds: AS / TS.
- Hold SHIFT + DICE for 10 seconds: Teensy bootloader.
- The loop memory is cleared and the voltages are new at every start.

## Clocking and triggers

KlatkaOS has no internal tempo: in AS its own clock is the ÷N click counter.

- Priority: CV1, then MIDI Clock. MIDI Clock is blocked for 20 seconds after the last CV1 edge.
- While an external clock leads, and for 30 seconds after it stops, the ÷N counter does not move the stages. Only the external steps do.
- AS: a CV1 edge = one stage step + a small burst; a MIDI Clock step = one stage step, with no strike of its own. TS: a CV1 edge opens the gate; a MIDI clock step opens it for 120 ms.
- CV1: a pulse counts only if it is at least 50 µs long; CV1 takes over after two edges 1 ms to 10 s apart. Single spikes on an unpatched CV1 are ignored. This also means the first pulse or gate after a long silence is skipped.
- MIDI Clock is received at 24 PPQN; every 6 clocks (a 16th) is one step. Stop stops the steps and closes the gates; Start or Continue resumes.

## CV inputs

- CV1: priority trigger in AS, gate in TS (see above).
- CV2: pressure. The level raises the click density up to 8 times and tightens the cage. Below about 3% it does nothing, so an unpatched input has no effect.

## USB MIDI

KlatkaOS appears over USB as `diceFriend v.01`. Notes are received on every channel except 16.

In:

- AS: Note On re-tunes the object to the note (its three filters at non-harmonic ratios from half to about five times the note) and strikes it with an avalanche. It is always audible. The tuning stays until a DICE tap on NS or a Remote DICE.
- TS: Note On tunes the object and opens the gate. Note Off (or velocity 0) for the same note closes it. A note held longer than 30 seconds without Note Off is released.
- MIDI Clock 24 PPQN, Start, Continue, Stop.
- CC20-25: NS P1-P6. CC26-31: SHIFT P1-P6. CC74: like CV2 (the higher of the two counts, for 30 seconds after the last CC74). CC117 on channel 1: Remote DICE (a NS roll). CC120 / CC123: release the note.

Out:

- Channel 16: clicks as short notes at the pitch of the struck filter, at most one note every 20 ms. Notes on channel 16 coming in are ignored (echo protection).
- Channel 1: knob changes as CC20-31, CV2 as CC74, the cage squeeze as CC75, loop energy as CC76.
- KlatkaOS sends no MIDI Clock. Incoming data is never echoed to the USB port.

## LEDs

- NS LED / SHIFT LED: active layer.
- LED 0: glows with every click.
- LED 1: loop energy; fully lit while frozen.
- LED 2: how hard the cage is squeezing.
- LED 3: full on DICE and on a clear, medium on a stage step, dim on MIDI or CV input.
- Mode change: two flashes of LED 0+1 (TS) or LED 2+3 (AS).

## Level

After the cage, a slow stabiliser keeps the long-term level steady (+8 / -6 dB at most). KlatkaOS is meant to be quiet and delicate: a sound held back, not a wall. In TS the stabiliser stops adjusting while the gate is closed and the loop is quiet, so silence is not pumped up.

## Patch ideas

### Geiger in a jar

RATE around 30%, AVALANCHE high, Q around 40%, FEEDBACK low, CAGE around 70%. Sparse clicks, sudden avalanches, long silences.

### Talking metal

EQ DRIVE above 70%, SPRING high, FEEDBACK around 60%. Hold T1 for a few seconds, then let go and listen to the bands keep talking.

### Pressure

Patch a slow envelope into CV2 and set CAGE high. The density rises with the envelope, and the cage holds it down.

### Burst generator

TS, gates from a sequencer into CV1. Short gates give short bursts, long gates give long avalanches. FEEDBACK and MUTATION make every tail different.

### Frozen room

Build up a dense loop, tap T2 to freeze it, then turn MUTATION and BLEED up and play T3 SQUEEZE in TS.

## SetlistOS

KlatkaOS can run as a SetlistOS slot. DICE + pad on the NS layer belongs to the setlist selector; the KlatkaOS clear gesture is on the SHIFT layer.

## Bootloader

Hold SHIFT + DICE for 10 seconds to enter the Teensy bootloader, then load `KlatkaOS_40_L.hex` with Teensy Loader.

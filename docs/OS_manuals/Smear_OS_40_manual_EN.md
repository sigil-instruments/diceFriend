# Smear_OS - LEFT manual

Version: 2026-11-30 (v0.2). Hardware: diceFriend LEFT, Teensy 4.0.

Smear_OS is experimental broken ambient: it lives and breathes, and it surprises gently. Three engines, one per pad. A noisy smear is the base: resonant noise that slowly walks a scale, with a melody fragment surfacing out of it now and then and sinking back. Rare ghosts sit behind it: singing bowls, short glass bars, specks of noise, crackle, small bells, now and then gently glitched. A delicate glitch pulse of 16ths and 32nds steps in, stays, and only slowly evolves, its colour shifting as it plays.

## Quick start

1. Start in AS with the switch on the NS layer. Smear_OS plays by itself.
2. Touch a pad to switch its engine off or on: T1 smear, T2 ghosts, T3 pulse.
3. P2 moves the smear between tone and noise, P1 sets how often the ghosts come, P5 balances the smear against the pulse.
4. Switch to SHIFT. P1 sets how deep the ghosts sit under the smear, P4 how often the smear surprises, P5 how glitchy the pulse is.
5. Tap DICE for a new pulse motif and a new chord.

## Modes and layers

Hold DICE without SHIFT for about 3 seconds to switch between:

- AS: all three engines play by themselves. A pad touch switches its engine off or on.
- TS: an engine sounds only while its pad is held. MIDI notes play over the smear.

The lower switch position selects the NS layer, the upper position the SHIFT layer. After changing layer, mode, DICE or a MIDI CC, each knob keeps its stored value until it is moved by about 8% of its range; it then glides to the knob position over 200 ms, without a jump.

## Controls

| Knob | NS layer | SHIFT layer |
|---|---|---|
| P1 | DENSITY: how often the ghosts come (on average about one every 10 s up to about one per second), and how much crackle | GHOST DEPTH: how deep the ghosts sit under the smear. Left: in front, dry and bright. Three quarters: in the background (default). Right: buried, dark, mostly reverb |
| P2 | TONE / NOISE: the smear from mostly filtered noise to mostly resonant tone | SCALE: aeolian / dorian / minor pentatonic / whole tone |
| P3 | TEMPO: internal pulse tempo, 60-140 BPM (ignored on an external clock) | REGISTER: root from about A0 to A2 |
| P4 | EVOLUTION: speed of every slow change (resonators, breathing, melody, pulse morphing) | SURPRISES: how often the smear surprises; fully left = never |
| P5 | BALANCE: left = the smear alone (pulse -9 dB), middle = even, right = pulse forward (+9 dB), smear -5 dB | GLITCH: 32nd flams, pauses, ratchets, corrupted hits, step stutters, hit variation and echo send in the pulse |
| P6 | SPACE: reverb | WIDTH: stereo spread and tape wow |

## The smear (T1)

Noise runs through three sharp resonators tuned to the scale. Each one walks the scale on its own, a small step at a time. Under them is a filtered noise bed. TONE / NOISE sets the balance between them, and it keeps wandering around the knob position.

The smear breathes. Its level drifts slowly, and sometimes it drops almost to silence for a few seconds before it comes back. That is intended: Smear_OS is not a drone wall.

Now and then a melody fragment of three to six notes surfaces out of the noise and sinks back, sometimes bit-crushed. Dust and short bursts of crackle run through everything.

### Surprises

At the default, every 7 to 20 seconds the smear does one of these (SURPRISES sets how often, up to about three times as often):

- stutter: a short piece of itself loops, the loop getting shorter,
- tape stop: it slows down into silence, then fades back in,
- reverse: a short piece plays backwards as a swell,
- crush: the sample rate and bit depth drop for a moment,
- octave: the resonators jump an octave up (sometimes down) and glide back.

LED 3 lights while a surprise is playing.

## The ghosts (T2)

Single rare events: singing bowls with a long tail (a slow beat in the tone), short struck glass bars, noise specks, crackle clusters and small FM bells. Each one is different, from one palette. They are never pulled to the clock grid.

About one ghost in three gets a delicate glitch somewhere in its first half: a short stutter of itself, a moment of rate and bit crush, a tape-dropout chop or a short backwards flicker. GHOST DEPTH sets how far behind the smear they are: at the default they sit in the background, darker and in the reverb, sometimes hard to recognise.

## The pulse (T3)

A delicate glitch rhythm on a 32nd grid, with most hits on 16ths. Nine small voices: click, tick, blip, soft sub tick, noise snap, an inharmonic FM ping, a crushed noise grain, a falling zap, and a 15-60 ms grain cut from the smear itself (sometimes backwards or an octave off). Once a motif is drawn, it stays. It morphs slowly (at most one step per bar, sometimes keeping the place and changing the sound), and now and then a whole or half bar goes silent.

The pulse is never quite the same twice: every hit varies a little in pitch, length and level; a slow colour walk moves the resonances, decays and the darkness of the echo; the mix of voices drifts from bar to bar. A small dub echo (three steps, with a wobbling time) trails behind it.

GLITCH also sets how often a hit comes out corrupted (rate and bit crush for one step) and how often the last half or whole step stutters two to four times, sometimes an octave up.

Every 3 to 6 minutes (faster with EVOLUTION up) the motif evolves into a derivative of itself: one bar of silence, then about a quarter of the steps change and the motif may shift by a 16th or an 8th. The hits on each quarter never vanish, so the skeleton stays.

## AS mode

Everything plays by itself. A pad touch switches its engine off or on with a short fade. Switching the pulse back on (T3) draws a new motif.

## TS mode

TS is silent at rest. An engine sounds only while its pad is held:

- T1: the smear comes in (it keeps running underneath, a touch reveals it).
- T2: a ghost answers the touch at once; while you hold, ghosts come three times as often.
- T3: the pulse; it keeps its place underneath, a touch reveals it. A CV1 edge also opens it briefly.
- MIDI notes play a soft voice at the note's pitch until Note Off, with the smear opening under it. One resonator moves to the note.

## DICE

- Tap DICE (NS): a new pulse motif, a new chord in the resonators, a melody fragment soon.
- With SHIFT up, tap DICE (shorter than 1 s): the pulse evolves now (a derivative of the motif, after one silent bar).
- Hold DICE (NS) for about 3 seconds: AS / TS.
- Hold SHIFT + DICE for 10 seconds: Teensy bootloader.
- Every start of Smear_OS begins with a different motif and chord.

## Clocking

Only the pulse follows a clock. The smear and the ghosts always run free. Clock priority is CV1, then CV2, then MIDI Clock, then the internal clock.

- CV1: a pulse counts only if it is at least 50 µs long; CV1 takes over after two edges 1 ms to 10 s apart. Every edge is a 16th (two 32nd steps). Single spikes on an unpatched CV1 are ignored.
- CV2: rising edges are a second clock (the first edge must follow another within 50 ms to 3 s; once CV2 leads, edges at least 20 ms apart count).
- MIDI Clock is received at 24 PPQN; every 3 clocks is one 32nd step. Start restarts the bar, Stop stops the pulse (the smear and the ghosts keep playing). MIDI Clock is blocked for 20 seconds after the last CV edge.
- The internal clock returns after 30 seconds without an active external source.

## CV inputs

- CV1: priority clock (see above).
- CV2: the level pushes the smear towards tone (below about 3% it does nothing); rising edges are a second clock.

## USB MIDI

Smear_OS appears over USB as `diceFriend v.01`.

In:

- AS: Note On plays a soft note that rings about 1.4 s, and one resonator moves to it. Notes are folded by octaves into range.
- TS: Note On plays the note until Note Off, with the smear opening under it.
- MIDI Clock 24 PPQN, Start, Continue, Stop.
- CC20-25: NS P1-P6. CC26-31: SHIFT P1-P6. CC74: like CV2. CC117 on channel 1: Remote DICE. CC120 / CC123: release the note.

Out:

- Channel 16: one short note per melody note surfacing from the smear and per ghost; at most one note every 20 ms. Notes on channel 16 coming in are ignored (echo protection).
- Channel 1: knob changes as CC20-31, CV2 as CC74.
- MIDI Clock 24 PPQN from the internal clock, and from CV (6 clocks per edge). No Clock out while MIDI Clock leads.
- Incoming data is never echoed to the USB port.

## LEDs

- NS LED / SHIFT LED: active layer.
- LED 0: the smear breathing (dark when it is off).
- LED 1: ghosts.
- LED 2: pulse hits.
- LED 3: full on DICE, half while a surprise plays, dim on MIDI or CV input.
- Mode change: two flashes of LED 0+1 (TS) or LED 2+3 (AS).

## Level

A slow stabiliser keeps the long-term level steady (+8 / -6 dB at most), so knobs, mutes and DICE change the sound, not the loudness. It is slow on purpose: the smear's breathing dips stay audible.

## Patch ideas

### Under the floor

GHOST DEPTH fully right, SPACE high, BALANCE left, TONE / NOISE low. Only the noise and something moving far behind it.

### Glass pulse

BALANCE right, GLITCH around 70%, TEMPO around 60%, SCALE on whole tone, SURPRISES low. A clear little rhythm with the smear thin under it.

### Close ghosts

GHOST DEPTH fully left, DENSITY around 70%, SURPRISES around 70%, switch the pulse off (T3 in AS).

### Played

TS, hold T1 and play MIDI notes; touch T2 for ghosts and T3 to let the pulse through.

## Bootloader

Hold SHIFT + DICE for 10 seconds to enter the Teensy bootloader, then load `Smear_OS_40_L.hex` with Teensy Loader.

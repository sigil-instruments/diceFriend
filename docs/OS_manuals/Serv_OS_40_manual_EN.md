# Serv_OS - LEFT manual

Version: 2026-12-08 (v0.1). Hardware: diceFriend LEFT, Teensy 4.0.

Serv_OS is a small Serge-style patch in a box. It is not one timbre but a closed patch of slope generators, pinged resonant filters, a wave multiplier, smooth and stepped randomness and a resonant EQ bank, all cross-modulating each other. Three engines, one per pad: CHIRP twitters, RATTLE bounces and rattles, STATIC cracks and burbles. DICE re-patches the cables between them.

## Quick start

1. Start in AS with the switch on the NS layer. Serv_OS plays by itself.
2. Tap a pad: T1 pings CHIRP, T2 starts a RATTLE bounce, T3 cracks STATIC. Hold a pad and its engine winds up.
3. P5 INSTABILITY takes the patch from steady to the edge of chaos. P3 FOLD adds meat.
4. Tap DICE for a new patch: new cables, rates and colours.
5. Switch to SHIFT. P4 PATCH sets how strongly the engines push each other; a pad touch mutes or unmutes its engine.

## Modes and layers

Hold DICE without SHIFT for about 3 seconds to switch between:

- AS: all three engines play by themselves. A pad touch is a trigger.
- TS: an engine sounds only while its pad is held. MIDI notes set the pitch.

The lower switch position selects the NS layer, the upper position the SHIFT layer. After changing layer, mode, DICE or a MIDI CC, each knob keeps its stored value until it is moved by about 8% of its range; it then glides to the knob position over 200 ms, without a jump.

## Controls

| Knob | NS layer | SHIFT layer |
|---|---|---|
| P1 | RATE: speed of every slope (pings, slow modulator, bounces, Rungler, sampler), about 5 octaves | CHIRP level (fully left = off) |
| P2 | PITCH: CHIRP filters and the RATTLE oscillator, about 3 octaves | RATTLE level (fully left = off) |
| P3 | FOLD: the wave multiplier on RATTLE, drive of the CHIRP filters, grit of STATIC (stepped rather than smooth) | STATIC level (fully left = off) |
| P4 | RING: resonance and ring time of the CHIRP filters, RATTLE decay, Q of the EQ bank | PATCH: depth of all cables between the engines; fully left = three independent engines |
| P5 | INSTABILITY: drift, mutual modulation of the slopes, more trills, Rungler bit flips | WIDTH: stereo spread |
| P6 | DENSITY: how many pings fire, how often bounce series start, how many cracks, flutter speed | SPACE: a small dark room |

## The three engines

### CHIRP (T1)

A cycling slope pings two high-Q band-pass filters. Each ping also fires a fast slope that sweeps the filter, so the ring glides: that glide is the chirp. A second, slower slope bends the ping rate and the pitch; with INSTABILITY up the first slope bends the second one back. Now and then CHIRP breaks into a short trill. A ring modulator follows the sweep at an inharmonic ratio and gives the ring a metallic edge.

### RATTLE (T2)

A bouncing ball: each series of strikes gets faster and quieter, and its tail turns into a buzz, the rattle. Each strike hits a saw-to-triangle oscillator folded by a wave multiplier through a vactrol-like gate that opens bright and closes dark. The pitch steps on a Rungler (two triangle oscillators, a comparator and a shift register). Some patches add a flutter that keeps rattling after the series and dies away.

### STATIC (T3)

Sparse cracks of random size and short bursts of stepped burble from a sampler running at audio rate, all ringing a fixed bank of eight resonators. It sounds like a small metal room full of radio static.

## The patch and the cables

DICE rolls which cables are plugged in and how deep:

| CC | Cable |
|---|---|
| 40 | a CHIRP ping starts a RATTLE bounce series |
| 41 | a RATTLE strike pings CHIRP |
| 42 | a big STATIC crack resets CHIRP's slow slope |
| 43 | the CHIRP sweep opens the STATIC comparator (more cracks) |
| 44 | a RATTLE strike bends the CHIRP pitch |
| 45 | the STATIC stepped value detunes RATTLE |
| 46 | CHIRP's slow slope folds RATTLE |
| 47 | the Rungler moves the STATIC sampler rate |

About half of the cables are plugged in after each roll. PATCH (SHIFT P4) scales all of them together. MIDI CC 40-47 set the depth of one cable directly (0 = unplugged), regardless of PATCH, until the next DICE.

## AS mode

Everything plays by itself.

- NS, pad touch: a trigger. T1 pings CHIRP, T2 starts a bounce series, T3 fires one big crack and a burst of burble. The touch goes on through the plugged cables, so a tap on one engine can set off another. A muted engine opens for 2 seconds under the touch.
- NS, pad held: the engine winds up while you hold it. CHIRP trills, RATTLE flutters and keeps restarting series, STATIC opens its burble gate and cracks five times as often.
- SHIFT, pad touch: mutes or unmutes that engine (its LED dims while muted).

## TS mode

TS is silent at rest. An engine sounds only while its pad is held, and touching the pad fires its trigger at once. A CV1 edge opens CHIRP briefly. A held MIDI note sets the pitch and opens CHIRP and RATTLE until Note Off.

## DICE

- Tap DICE (NS): a new patch (cables, rates, colours). CC 40-47 settings are cleared.
- With SHIFT up, tap DICE (shorter than 1 s): back to the previous patch. Tap again to swap back.
- With SHIFT up, hold DICE and touch a pad: re-patch only that engine (its cables and its colour). The rest stays. Releasing DICE then does nothing else.
- Hold DICE (NS) for about 3 seconds: AS / TS.
- Hold SHIFT + DICE for 10 seconds: Teensy bootloader.
- Every start of Serv_OS begins with a different patch.

## Clocking and triggers

Serv_OS runs free, like a patch of slope generators. External clocks and MIDI notes act as triggers only. In AS they never change the pitch.

- One external step = a CHIRP ping, and sometimes a bounce series.
- While an external clock leads, CHIRP pings only on its steps. When it stops, CHIRP returns to its own slope.
- Priority: CV1, then CV2, then MIDI Clock.
- CV1: a pulse counts only if it is at least 50 µs long; CV1 takes over after two edges 1 ms to 10 s apart. Every edge is one step. Single spikes on an unpatched CV1 are ignored.
- CV2: rising edges are a second trigger input (the first edge must follow another within 50 ms to 3 s; once CV2 leads, edges at least 20 ms apart count).
- MIDI Clock is received at 24 PPQN; every 12 clocks (an 8th) is one step. Stop stops the steps. MIDI Clock is blocked for 20 seconds after the last CV edge.

## CV inputs

- CV1: priority trigger / clock (see above).
- CV2: the level pushes INSTABILITY up (below about 3% it does nothing); rising edges are a second trigger.

## USB MIDI

Serv_OS appears over USB as `diceFriend v.01`.

In:

- AS: Note On is a trigger only (CHIRP ping + bounce series). The pitch does not change.
- TS: Note On sets the pitch of CHIRP and RATTLE (folded by octaves into range) and opens both until Note Off.
- MIDI Clock 24 PPQN, Start, Continue, Stop.
- CC20-25: NS P1-P6. CC26-31: SHIFT P1-P6. CC40-47: cable depths. CC74: like CV2. CC117 on channel 1: Remote DICE. CC120 / CC123: release the note.

Out:

- Channel 16: short notes from some CHIRP pings and RATTLE series; at most one note every 20 ms. Notes on channel 16 coming in are ignored (echo protection).
- Channel 1: knob changes as CC20-31, CV2 as CC74.
- MIDI Clock only while CV leads (6 clocks per edge). Serv_OS has no internal clock to send.
- Incoming data is never echoed to the USB port.

## LEDs

- NS LED / SHIFT LED: active layer.
- LED 0: CHIRP. LED 1: RATTLE. LED 2: STATIC. Dim when the engine is muted in AS; a full flash when the engine is re-patched.
- LED 3: full on DICE, dim on MIDI or CV input.
- Mode change: two flashes of LED 0+1 (TS) or LED 2+3 (AS).

## Level

A slow stabiliser keeps the long-term level steady (+12 / -6 dB at most), so knobs, mutes and DICE change the sound more than the loudness. Gaps between sparse events stay gaps.

## Patch ideas

### Birds in a tin

RATTLE and STATIC levels low, RING high, DENSITY around 60%, INSTABILITY around 50%. Tap DICE until the chirps fall from high up.

### Falling ball

PATCH fully left, CHIRP off, RATE low, FOLD around 70%. Tap T2 and listen to each series run down into its buzz.

### Edge of chaos

INSTABILITY fully right, PATCH right, DENSITY high. Hold T1 for trills; feed CV2 with a slow LFO to push it further.

### Clocked

Send MIDI Clock or a CV pulse: CHIRP pings on every step and the rest of the patch answers.

## Bootloader

Hold SHIFT + DICE for 10 seconds to enter the Teensy bootloader, then load `Serv_OS_40_L.hex` with Teensy Loader.

# Szmer_OS - LEFT manual

Version: 2026-11-29 (v0.8). Hardware: diceFriend LEFT, Teensy 4.0.

Szmer_OS is a quiet instrument of chimes and silence, with a light Buchla accent. Each strike is a small complex oscillator played through a vactrol-style low pass gate: bright at the attack, darkening as it rings, then gone. Strikes arrive in gusts, like wind through hanging chimes. One strike may set off the next, quieter one, a neighbour in the scale, after a short irregular pause, and that one may set off another: a short chain that dies away on its own. A second layer of chimes, in another register and material, answers the first. Between the gusts there is real silence.

The name is Polish for a murmur or a rustle.

## Quick start

1. Start in AS with the switch on the NS layer. Szmer_OS plays by itself from its internal clock.
2. P1 sets the pitch, P5 how often a gust comes, P4 how long the chimes ring.
3. P2 makes the strikes brighter, P3 brings in the second layer, P6 adds a small airy space.
4. Switch to SHIFT. P1 picks the scale, P2 the material, P4 how far a gust cascades, P5 how fragile everything is.
5. Tap DICE for a new gust and the next register.

## Modes and layers

Hold DICE without SHIFT for about 3 seconds to switch between:

- AS: gusts come by themselves from the internal clock, CV or MIDI Clock.
- TS: silent at rest. The pads and MIDI notes play the chimes.

The lower switch position selects the NS layer, the upper position the SHIFT layer. After changing layer, mode, DICE or a MIDI CC, each knob keeps its stored value until it is moved by about 8% of its range; it then glides to the knob position over 200 ms, without a jump.

## Controls

| Knob | NS layer | SHIFT layer |
|---|---|---|
| P1 | PITCH: root note, about C3-C6 (plus the DICE register) | SCALE: open pentatonic chimes / whole-tone air / bent tubes (not 12-tone) |
| P2 | BRIGHT: strike brightness (FM depth and a soft fold that follow the gate) | MATERIAL: wood (pure) through glass to metal (inharmonic) |
| P3 | LAYER 2: how often and how loud the second layer answers; zero = off | LAYER 2 VOICE: low wood an octave down / glass an octave up / high metal tines |
| P4 | DECAY: ring time of the gate, up to about 1.8 s | CASCADE: how far one strike sets off the next; the chain may fork near the top |
| P5 | GUST RATE: about one gust every 1.9 s up to about nine per second. With an external clock: DENSITY, the chance that a clock step starts a gust | FRAGILITY: gusts that do not come, links that break, scattered timing, a slight detune |
| P6 | SPACE: a small airy echo with a bright edge | STEREO: how widely the strikes spread across the stereo field |

## The gust

A gust picks the next chime from the scale: mostly a step up or down, sometimes a leap. That chime is struck on the first layer. With LAYER 2 up, the second layer answers it a moment later, somewhere else in the scale, in its own register and material, with its own shorter chain.

CASCADE sets the chain: every strike may set off the next one, a neighbour in the scale, quieter, after a short irregular pause. Low CASCADE gives single strikes, the top gives short trickling chains that may fork. Each link is quieter than the last, so a chain always dies away by itself.

FRAGILITY makes everything less certain: some gusts never come, some links break off early, the pauses scatter and the strikes drift slightly off pitch.

## The strike

Each strike is a sine carrier phase-modulated by a second oscillator at a ratio set by MATERIAL, with a soft fold, through a low pass gate. A hard strike opens the gate wide and sounds bright; a soft one stays darker. Brightness closes with the ring, so every chime darkens as it fades.

Every gust is levelled by a narrow stabiliser (±4 dB) that listens only to the first strike of the gust, so quieter links of a chain stay quieter and the decay stays natural.

## AS mode

With the internal clock, P5 sets how often a gust comes. With an external clock (CV or MIDI Clock) the clock is a grid and P5 becomes DENSITY: the chance that a clock step starts a gust, from every step at the top, through about one step in four in the middle, to an occasional gust at the bottom. Gusts always land on the clock. The pads play on top:

- T1: a single strike on the first layer.
- T2: a single strike on the second layer.
- T3: a whole gust with its chain.

Pressure (how much of the pad you cover) sets the strike strength.

## TS mode

TS is silent at rest.

- Pads: T1 strikes the first layer, T2 the second layer, T3 strikes and lets the chain run.
- MIDI notes play a single first-layer chime at the note's pitch, without chains. Note Off (or Note On with velocity 0) damps it. Velocity sets the strike strength. FRAGILITY still adds its slight detune.

## DICE

- Tap DICE (NS): a new gust, and the next register (+0, +1, +2 octaves and back).
- Hold DICE (NS) for about 3 seconds: AS / TS.
- Hold SHIFT + DICE for about 3 seconds: panic. All knob values return to their defaults, mutes are cleared, all chimes, chains and the space are cleared.
- With SHIFT up, hold DICE and tap a pad: mute or unmute that pad's part (T1 = first layer, T2 = second layer, T3 = gusts from the pad). The pad LED goes dark while muted.
- Hold SHIFT + DICE for 10 seconds: Teensy bootloader (the panic fires on the way).

## Clocking

Clock priority is CV1, then CV2, then MIDI Clock, then the internal clock.

- CV1: a pulse counts only if it is at least 50 µs long; CV1 takes over after two edges 1 ms to 10 s apart. Every edge is then a step that may start a gust (DENSITY, P5). Single spikes on an unpatched CV1 are ignored.
- CV2: rising edges are a second clock (the first edge must follow another within 50 ms to 3 s; once CV2 leads, edges at least 20 ms apart count).
- MIDI Clock is received at 24 PPQN; every 6 clocks (a 16th) is one step in AS that may start a gust (DENSITY, P5). It is blocked for 20 seconds after the last CV edge.
- The internal clock returns after 30 seconds without an active external source.

## CV inputs

- CV1: priority clock (see above).
- CV2: the level adds brightness and second-layer answers (below about 3% it does nothing); rising edges are a second clock.

## USB MIDI

Szmer_OS appears over USB as `diceFriend v.01`.

In:

- AS: Note On sets the root while the key is held and starts a gust.
- TS: Note On plays one clean chime at the note's pitch; Note Off damps it.
- MIDI Clock 24 PPQN, Start and Continue reset the clock count.
- CC20-25: NS P1-P6. CC26-31: SHIFT P1-P6. CC123: release the note.

Out (channel 1):

- One short note per gust (the first chime) from the internal clock, CV or pad T3, and one per pad strike in TS; at most one note every 25 ms. Chains and second-layer answers send nothing.
- Strikes caused by incoming MIDI are never sent back, and incoming data is not echoed to the USB port.

## LEDs

- NS LED / SHIFT LED: active layer.
- LED 0: output activity.
- LEDs 1-3: full brightness while pad T1-T3 is touched; otherwise a dim pattern of the current scale step. Dark when the pad is muted.
- DICE: a short flash of LED 3.

## Patch ideas

### Glass in the wind

SCALE low (pentatonic), MATERIAL around 45%, CASCADE around 70%, LAYER 2 around 40% with LAYER 2 VOICE on glass, GUST RATE around 30%, SPACE around 50%.

### Wooden murmur

MATERIAL at zero, BRIGHT low, DECAY short, LAYER 2 VOICE on low wood, GUST RATE around 50%, FRAGILITY around 60%. Soft wooden knocks that come and go.

### Bent tubes

SCALE at the top, MATERIAL at the top, LAYER 2 VOICE on metal tines, DECAY long, CASCADE high, GUST RATE low. Sparse inharmonic chains, long silences.

### Chimes from the score

Switch to TS and send MIDI notes: single clean chimes at the written pitch. Set MATERIAL and DECAY to taste.

## Bootloader

Hold SHIFT + DICE for 10 seconds to enter the Teensy bootloader, then load `Szmer_OS_40_L.hex` with Teensy Loader.

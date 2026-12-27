# Betr_OS - LEFT manual

Version: 2026-12-27 (v0.2). Hardware: diceFriend LEFT, Teensy 4.0.

Betr_OS teaches you what to expect and then betrays you. Three points wander over a map of just-intonation notes, led by loops of 5, 7 and 11 steps. They repeat, they settle, you get used to them. Then, after an uneven stretch of calm, the instrument breaks its own pattern: a wrong note that stays, a collapse, a shifted ground, a stutter. The longer the calm, the harder the blow. Constant chaos soon becomes predictable; this is unpredictability that needs your trust first.

## Quick start

1. Start in AS with the switch on the NS layer. Betr_OS plays by itself.
2. Turn P2 SWARM slowly from left to right. Three separate voices drift, then pull together and strike as one.
3. Turn P3 BETRAY up and wait. A bright flash of LED 3 marks each betrayal.
4. Touch T3 to betray now. Touch T1 to call all three points into one chord.
5. Tap DICE for new settings and new loops. They flow in over about 1.5 seconds, without a jump.

## Touch and hold

- **Touch** is the moment a finger lands on a pad.
- **Hold** means the finger stays on the pad. A held action lasts as long as the hold and ends on release.
- The pads do the same thing on the NS and SHIFT layers.

## Modes and layers

Hold DICE without SHIFT for about 3 seconds to switch between:

- AS: the three points play by themselves. Pads, CV and MIDI push them around.
- TS: silent at rest. Each pad plays one of the three points, and the others answer.

Switching modes releases the pads and the freeze.

The lower switch position selects the NS layer, the upper position the SHIFT layer. After changing layer, mode, DICE or a MIDI CC, each knob keeps its stored value until it is moved by about 8% of its range; it then glides to the knob position over 200 ms, without a jump.

## Controls

| Knob | NS layer | SHIFT layer |
|---|---|---|
| P1 | SPEED: from one step in about 15 seconds to about 10 steps per second. With an external clock: ÷8, ÷4, ÷2, ×1, ×2, ×3, ×4 | VOICE: bell, string, throat, metal, rasp. Turning it up also spreads different voices over the three points |
| P2 | SWARM: from three points on their own to all of them locked together | FOLD: clean, folded, asymmetric, crushed at the top |
| P3 | BETRAY: how often and how hard the pattern is broken. Fully left: never | PHASE: stereo phaser, deeper and faster to the right, with ring modulation at the top |
| P4 | MEMORY: right = the loops repeat faithfully. Left = the points improvise from the moves they have learned | EROSION: how fast steps of a loop wear away and grow back, sometimes changed |
| P5 | BODY: from soft drones and long bells to short, dirty strikes | SCALE: fifths, then intervals of 5, 7 and 11, then a crooked tuning |
| P6 | SPACE: a crossed stereo delay on the left half, growing into a huge reverb | ROOT: one octave down to one octave up |

## How it works

Everything you hear comes from three moving points and the habits they build up.

### The map

The notes lie on a small map: fifths run across it, other pure intervals run up and down. Each of the three points glides from note to note. A note sounds softly when a point comes near it and is struck when the point arrives. With BODY to the left you mostly hear the notes glowing in and out; to the right you hear the strikes.

### The loops

The points follow loops of 5, 7 and 11 steps. Each loop is simple, but together they hardly ever line up the same way again.

### The swarm

The points pull on each other. With SWARM low each keeps its own pace. Past a certain amount they catch each other, and three lines become one chord. Hold T1 to force this at any time.

### Memory and erosion

Betr_OS counts which note follows which. With MEMORY lower, the points leave their loops and choose from those habits instead. EROSION wears down the steps: a worn step goes silent, and later grows back, sometimes as a neighbouring note.

### Betrayals

There are six kinds. The same kind rarely comes twice in a row.

- Wrong note: the least expected note, high and harsh. It also stays in the loop like a scar.
- Hollow: the source drops away for one to two and a half seconds and only its frozen tail is left.
- Ground: the root of the whole map jumps to another interval and stays there.
- Stutter: the last fragment repeats, slows down and shortens, sometimes backwards.
- Fall: all three points strike at once on foreign notes, with a hit from below.
- Skin: the voice, fold and phaser suddenly change, then slowly return.

The wait between betrayals is uneven: usually about 5 to 30 seconds at medium settings, sometimes a second blow right after the first. Faster SPEED shortens the wait.

## AS mode

- T1 touch: SUMMON. The three points land on one chord, and the chord is written into their loops. T1 hold: they stay pulled together.
- T2: FREEZE (see below).
- T3 touch: BETRAY now, also with P3 fully left. T3 hold: more betrayals at uneven moments until you let go.

## TS mode

- T1, T2 and T3 each play one point: a touch strikes the next note of its loop, and a hold keeps that note sounding.
- After you play, the other points may answer in the rhythm of your last two touches. MEMORY sets how likely this is and how many answers come, up to four. Betrayals can creep into the answers.
- SPEED sets the length of the strikes and the delay time. SWARM has no effect in TS.

## Freeze

T2 freezes the AS mode: the points stop where they are, the notes hold and the reverb hardly fades.

- A short tap (under 350 ms) latches the freeze on or off.
- A hold of 350 ms or longer freezes only while held.

LEDs 0 to 2 glow dimly while frozen. In TS, T2 plays the second point instead.

## DICE

- Tap DICE (NS): new NS knob values and new loops, step by step. The root returns to the ROOT knob.
- With SHIFT up, tap DICE: new SHIFT knob values: voice, effects, scale and root.
- With SHIFT up, hold DICE and touch any pad: new loops at once, empty memory, cleared delay and reverb, freeze off. Releasing DICE then does nothing else.
- Hold DICE (NS) for about 3 seconds: AS / TS.
- Hold SHIFT + DICE for 10 seconds: Teensy bootloader.
- The loops are new at every start.

## Clocking and triggers

- Priority: CV1, then MIDI Clock, then the internal clock. MIDI Clock is blocked for 20 seconds after the last CV1 edge. The internal clock returns 30 seconds after the last external one; until then the loops wait.
- AS: an external clock leads the loops. SPEED becomes a divider or multiplier: ÷8, ÷4, ÷2, ×1, ×2, ×3, ×4.
- With SWARM low the points run at 1, 3/4 and 1/2 of that rate and sit a little loosely around the beat. From the middle up they sit tightly on it; past about 70% all three run at the same rate.
- CV1: one edge = one step at ×1. In TS an edge plays the next point and holds it for as long as CV1 stays high, at least 25 ms and at most 10 seconds.
- MIDI Clock: 24 PPQN, a quarter note = one step at ×1. The clock leads the loops but adds no strikes of its own. In TS it does not play notes.
- MIDI Start restarts the loops from the first step. Stop makes them wait, Continue lets them go on.
- CV1: a pulse counts only if it is at least 50 µs long; CV1 takes over after two edges 1 ms to 10 s apart. Single spikes on an unpatched CV1 are ignored. This also means the first pulse or gate after a long silence is skipped.

## CV inputs

- CV1: clock in AS, trigger and gate in TS (see above).
- CV2: temptation. The higher the level, the more often and the harder Betr_OS betrays, on top of the BETRAY knob. Below about 3% it does nothing, so an unpatched input has no effect.

## USB MIDI

Betr_OS appears over USB as `diceFriend v.01`. Notes are received on every channel except 16.

In:

- AS: Note On moves the root of the whole map to the note and strikes it. It is always audible. The root stays until the ROOT knob moves, a DICE tap or a Remote DICE.
- TS: the same, and the note is held until Note Off (or velocity 0). A note held longer than 30 seconds without Note Off is released.
- MIDI Clock 24 PPQN, Start, Continue, Stop.
- CC20-25: NS P1-P6. CC26-31: SHIFT P1-P6. CC74: like CV2 (the higher of the two counts, for 30 seconds after the last CC74). CC117 on channel 1: Remote DICE (a NS roll). CC120 / CC123: release the note.

Out:

- Channel 16: strikes as short notes, rounded to the nearest semitone, at most one every 80 ms. Notes on channel 16 coming in are ignored (echo protection).
- Channel 1: knob changes as CC20-31, CV2 as CC74, how closely the points agree as CC76. Each betrayal sends its strength as CC75, then 0 after 200 ms, so other gear can react to it.
- Betr_OS sends no MIDI Clock. Incoming data is never echoed to the USB port.

## LEDs

- NS LED / SHIFT LED: active layer.
- LED 0, 1, 2: the three points; each flashes on its strike. All glow dimly while frozen.
- LED 3: full on a betrayal, DICE and clear, dim on MIDI or CV input.
- Mode change: two flashes of LED 0+1 (TS) or LED 2+3 (AS).

## Patch ideas

### False security

SPEED around 40%, SWARM 30%, MEMORY fully right, EROSION fully left, BETRAY around 30%. Let the loops settle until you know them by heart.

### One body

SWARM past 80%, BODY around 60%, VOICE at the string. Three points strike like one instrument, until BETRAY pulls them apart.

### Fading motif

EROSION above 70%, BODY left, SPACE above 70%. Phrases thin out, disappear and come back slightly wrong.

### Dirty engine

SPEED above 80%, BODY, FOLD and PHASE past 75%. Short, crushed, ring-modulated strikes. Tap T2 to hold a moment of it.

### Temptation

Patch a slow envelope or random voltage into CV2 and leave BETRAY near zero. The voltage decides when the instrument can be trusted.

### Question and answer

TS, MEMORY high. Play a short rhythm on one pad and stop. The other two points reply.

## SetlistOS

Betr_OS can run as a SetlistOS slot. DICE + pad on the NS layer belongs to the setlist selector; the Betr_OS clear gesture is on the SHIFT layer.

## Bootloader

Hold SHIFT + DICE for 10 seconds to enter the Teensy bootloader, then load `Betr_OS_40_L.hex` with Teensy Loader.

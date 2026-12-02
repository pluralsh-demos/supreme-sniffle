# Epicycle

A neon arcade game about Fourier series. Every shape is a sum of spinning circles, and you are one of them: your weapon is the pen at the tip of your own chain of rotating arms. Clear four stages, unravel four bosses, and gain a new frequency each time.

The whole game is a single file, `index.html`, with no build step and no dependencies beyond two Google Fonts.

## Running it

Open `index.html` in Chrome, Safari, Firefox or Edge. That is all.

Turn the sound on: the hum you hear is your own spectrum.

## How to play

You steer a **core** (the hexagon). A chain of arms spins around it on its own, and the glowing **pen** at the tip slices enemies. You never draw anything: just move.

- Only the core can be hurt. The arm shoves and chips enemies, and the pen does the real cutting.
- The faint outline around you shows the path your pen will trace.
- A faster pen hits harder.

### Each stage

1. **Destroy the noise.** Fill the bar at the top of the screen.
2. **Unravel the boss.** A boss appears and draws itself with epicycles. Each hit on its glowing pen strips one harmonic, and you watch its shape simplify until nothing is left. Avoid its fresh ink trail and its bullets.
3. **Gain a frequency.** Your series gains a new harmonic, your pen traces a more intricate path, and your hearts refill.

Clear stage 4 to win. Endless mode then continues with harder loops of the bosses and unlocks your last three harmonics.

### Stages

| Stage | Your pen | New harmonic | Enemies | Boss | Hits to beat | Boss bullets |
|---|---|---|---|---|---|---|
| 1 | Circle | k = +1 | Chasers | The Orb | 2 | 4 per burst |
| 2 | Trefoil | k = −2 | + Splitters | The Triangle | 4 | 4 per burst, with other enemies |
| 3 | Triquetra | k = +4 | + Chargers, Shooters | The Pentagram | 6 | 6 per burst |
| 4 | Triskelion | k = −5 | + Brutes, Ghosts | The Bleeding Heart | 8 | 8 per burst, plus aimed shots |

### Enemies

| Enemy | Colour | Behaviour |
|---|---|---|
| Chaser | Pink | Walks straight at you |
| Splitter | Green | Breaks into three chasers when it dies |
| Charger | Yellow | Flashes a dotted line, then dashes along it |
| Shooter | Purple | Circles you and fires slow bullets, which your pen can cut |
| Brute | Orange | Slow and tough, and often drops a heart |
| Ghost | Blue | Fades out of phase; hit it while it is solid |

The first time each type appears, a label above it says what it does.

### Boosters

Enemies drop boosters. Touch one with your core or pen to grab it. Each lasts 10 seconds and works by itself.

- **INK:** your pen leaves a glowing trail that burns everything it touches.
- **PULSE:** the shape your pen traces fills up, and each full spin blasts everything inside it.

### Controls

| Action | Keyboard and mouse | Touch |
|---|---|---|
| Move | WASD, arrow keys, or hold the mouse button | Drag anywhere |
| Dash | Space, Shift or right-click | DASH button |
| Pause | P or Esc | PAUSE button |
| Mute | M | |
| Continue / confirm | Enter | |

## Saving

The game saves when you reach a new stage, together with your score at that point. The title screen then offers **Continue**, **New Game** and **Replay** for any stage you have unlocked. Your best score is saved too.

Progress lives in your browser's local storage on this device. Some embedded previews block storage for local files; a normal browser tab keeps it.

## The maths on screen

Your pen's position relative to the core is a complex Fourier series:

$$z(t) = \sum_k r_k \, e^{i(k t + \varphi_k)}$$

Each term is one spinning arm of radius $r_k$ turning $k$ times per revolution (negative $k$ spins the other way). The panels in the bottom corners show the live equation for you and for the boss, a small xy plane with the dot tracing the path, and the current coordinates.

Every harmonic you gain satisfies $k \equiv 1 \pmod 3$, so your path keeps its three-fold symmetry while growing more intricate.

Each boss comes from a real discrete Fourier transform: the game samples the outline of a shape (an ellipse, triangle, star or heart), computes its DFT, and keeps the largest terms. Every hit removes the smallest remaining term, so the shape loses detail one harmonic at a time. In the boss panel, the term your next hit removes is shown in white. You can also hear it: each boss hums its own harmonics, and the sound thins out as you strip them.

## Tuning

The main dials sit near the top of the script in `index.html`:

| Constant | Controls |
|---|---|
| `STAGES` | Kills needed per stage, which enemies spawn, and the stage-clear text |
| `BOSSES` | Boss shape, number of harmonics (hits), spin period and colour |
| `HARMONICS` | The harmonic gained each stage and its radius |
| `ETYPES` | Enemy size, health, speed, colour and first-sight label |
| `BOOST_TIME` | Booster duration in seconds |
| `omega` in `newPlayer` | How fast your arms spin |

Boss bullet counts and timing live in `updateBoss`, and spawn rates in `director`.


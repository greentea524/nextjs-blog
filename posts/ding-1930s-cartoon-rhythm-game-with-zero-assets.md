---
title: "No images, no audio files, no engine: building Ding! as a 1930s cartoon rhythm fight"
date: "2026-12-28"
excerpt: "Ding! is an eight-boss rhythm game across two hotel floors in the style of a 1930s cartoon — drawn with boiling ink over watercolor washes, scored by a Web Audio dance band on virtual film, and balanced by simulated human bots in ~191 kB of TypeScript."
tags: ["Game Dev", "Web Audio", "Canvas", "Testing", "Architecture"]
---

The [Web Games](https://github.com/greentea524/games) repository started with [five Game Boy–styled Phaser cartridges](/nextjs-blog/posts/building-5-game-boy-games-in-one-web-shell/) and later grew [six 3D games on three.js](/nextjs-blog/posts/six-3d-games-on-one-threejs-stage/). The newest addition — **[Ding!](https://greentea524.github.io/games/ding/)**, a rhythm boss rush styled after a 1930s rubber-hose cartoon — drops both engines.

It runs on a plain HTML5 2D canvas and the Web Audio API. There are no PNG spritesheets, no MP3 tracks, no web fonts, and no physics or audio libraries. Everything — eight hotel rooms across two floors, nine animated characters, eight original 1930s dance-band arrangements, sound effects, film grain, storybook stills, and custom title lettering — lives in 33 TypeScript modules (~9,800 lines) that compile down to a single **~191 kB** JavaScript bundle.

Building a stylized cartoon rhythm game under that constraint forced four interesting design decisions: how to stretch one mechanic across eight bosses, how to fake 1930s cel animation on a 2D canvas, how to synthesize a period dance band that will not stutter on a phone, and how to unit-test both fairness and music theory without opening a browser.

## One rule, stretched across eight bosses

You play a brass hotel desk bell wearing a bellhop's hat (the hat is the plunger) standing on one of three inlaid brass spots on the floor. Every fight in the game obeys one rule:

- **Small things** are rung back at the boss on the beat.
- **Big things** are hopped away from.

Pressing ring within `±75 ms` of the beat scores a **Perfect** (`DING!`) and deals double damage. Ringing on nothing leaves the bell dizzy for `0.66 s`, so mashing fails.

Everything about a stage lives in compact beat tables inside `ding/stages.ts`. The hotel is split into two floors — four rooms upstairs and four staff rooms downstairs — and each stage after the first adds one distinct twist to that rule without changing the controls:

### Upstairs

| Stage | Room & rhythm | Twist added to the rule |
|---|---|---|
| **The Trunk** | The lobby — hot foxtrot in C (4/4) | Establishes the ring/hop rule, pair hazards, and lane-blocking slams |
| **The Lift** | The lift hall — soft-shoe in F (4/4) | Calls upcoming attacks on floor-dial lamps (yellow circle vs. red square, never color alone) and ascending pitches, then shortens flight time to 1 beat so ignoring the call hurts |
| **The Chandelier** | The ballroom — waltz in D minor (3/4) | Swings on a ceiling chain and sweeps across lanes a beat apart, always starting on beat 1 of a waltz bar |
| **The Bill** | The checkout — stomp in A minor (4/4) | **Interest**: rung-back items are stamped and sent back two beats later, sometimes grown into big hazards; in round 3 it folds into a paper dart with two rallies in the air at once |

### Downstairs

| Stage | Room & rhythm | Twist added to the rule |
|---|---|---|
| **The Washing Machine** | The laundry — washboard polka in G (4/4) | **A clothesline**: items ride in overhead along a moving line (reversing direction in round 2) so you read them far ahead before they drop onto their spots; in round 3 the machine climbs onto the line itself |
| **The Switchboard** | The phone room — quickstep in B♭ (4/4) | **Crossed lines**: plugs a cord in over a target spot, then may unplug and move it to another spot before throwing — only the last plug counts |
| **The Boiler** | The boiler room — 12-bar boogie in D (4/4) | **A hot floor**: steam jets shut off floor spots for several beats, shrinking your escape room before the lid blows off in round 3 and bounces across the floor |
| **The Fire Bell** | The fire door — chase in G minor (4/4) | **Echo rhythm**: *"The lift asks where, and this asks when."* Lamps stay lit so the lane is clear, while flight time shrinks to `0.6–0.75` beats — faster than visual reaction — so you answer by repeating the exact syncopated rhythm clanged a bar earlier |

Every boss still compiles down to the same four-element step tuple (`[beat, kind, where, how]`), whether `'back'` flags a returning Bill volley, `{ first: 'a' }` marks a Switchboard cord's initial plug before a swap, or a number sets how many beats a Boiler steam jet locks down a spot:

```ts
// From ding/stages.ts — the same table syntax drives both floors
// The Bill, round 2 ("And now with interest")
[[0, 'small', 'a'], [2, 'small', 'b', 'back'], [4, 'big', 'b', 'back'], [5, 'small', 'a']]

// The Switchboard, round 2 (two cords swapping places)
[[0, 'small', 'a', { first: 'b' }], [0, 'big', 'b', { first: 'a' }], [2, 'small', 'a']]

// The Boiler, round 2 (both outer spots shut by steam for 5 beats)
[[0, 'steam', 'near', 5], [0, 'steam', 'far', 5], [1, 'small', 1], [2, 'small', 1], [4, 'small', 1]]
```

### Easy teaches Hard

Rather than writing separate easy patterns, **Easy** transforms the same stage tables in `stageOf()`: it scales tempo to `0.82×` (so Easy's final round runs near Hard's opening pace), trims hits per phase, widens late-ring forgiveness from `100 ms` to `150 ms`, extends post-hit invulnerability, and mends all three hearts between phases instead of one. Because the patterns never change, everything a player learns on Easy transfers directly to Hard.

All of `ding/rules.ts` imports nothing from the DOM or audio layer and sub-steps internally at `1/120 s` (`Math.min(dt, 1 / 120)`). That keeps timing windows identical whether a screen runs at 20, 60, or 240 fps — and makes all eight fights playable headless in Node.

## Faking 1930s film on a 2D canvas

The visual target was a 1930s Fleischer or early Disney short: thick, slightly unsteady ink characters moving over soft, low-contrast watercolor rooms, viewed through a dusty projector lens.

### Two clocks on purpose

Old cartoons were animated on twos (12 drawings per second), which gives them their punchy silhouette rhythm — but stepping *position* at 12 fps makes a rhythm game feel sticky. `ding/poses.ts` separates the two clocks:

```ts
/** The drawing that is up, for something that began `age` ago. */
export const held = (age: number, rate = 12) => Math.floor(age * rate + 1e-6) / rate
```

Where the bell or a flying projectile *is* interpolates smoothly every frame because that is what the player reacts to. How a character is *posed* — squash, stretch, eyes, gloves, mouth — quantizes to 12 drawings per second, anchored to the moment an action started (`held(time - f.ring.at)`) so a keypress lands on drawing zero immediately instead of waiting for a global twelfth.

On top of that, `ding/ink.ts` gives every outline a **boiling line**: `newDrawing(Math.floor(clock * 9), calm)` advances a deterministic hash (`wob()`) nine times a second so closed Bézier contours (`smooth()`) and ellipses jitter slightly as if traced fresh on every cel. Under `prefers-reduced-motion` — or when toggled off in the Options panel (`ding/options.ts`) — `wob()` returns `0` and screen shake or film grain disable cleanly.

### Cel-shaded ink over half-resolution watercolor

Readability comes from treating characters and rooms with opposite rendering rules:

- **Foreground (`ink.ts`, `art.ts`, boss files):** flat saturated fills, thick round-capped ink strokes (`LW = 6.5`), rubber-hose limbs drawn as single quadratic curves with no elbows (`hose()`), pie-cut eyes (a wedge cut out of the pupil for the glint), and cel shading rendered by clipping to the shape and re-filling it offset by `[-12, -12]` (`cel()`). Every character carries cream highlights so silhouettes stay legible against red or blue rooms.
- **Background (`paint.ts`, `rooms.ts`, `downstairs.ts`):** no black ink anywhere, muted palette, pale behind the boss so its outline reads cleanly. Each of the eight rooms is painted **once per viewport resize** onto an offscreen canvas at `0.62×` resolution: polygons receive three slightly jittered translucent coats (`wash()`), radial pigment pools (`dry()`), and per-pixel paper grain, then a single `drawImage()` blits the room each frame.
- **Storybook stills (`story.ts`, `stills.ts`):** the Story menu's chapter cards carry no image assets either — `drawStill()` composites the same `paintRoom()` backdrop and each boss's `portrait()` into a held 640×360 frame with multiply/screen lighting tints (midnight blue for the opening, warm morning gold for each floor's ending), so any art update keeps the storybook in sync automatically.

### Stroke lettering and procedural dust

Loading a display web font adds a network dependency and a flash of fallback text. `ding/lettering.ts` sidesteps fonts altogether by defining `A–Z`, `0–9`, and punctuation as single-stroke SVG paths on a 10-unit grid, stroked three times with round caps for an ink outline, drop shadow, and cream/brass fill.

Because canvas text is invisible to DOM queries, `letter()` also pushes every non-decorative string and its transformed screen bounds into an exported `lettered[]` array. Automated visual checks read words and overlap bounds straight off that list.

Finally, `main.ts` paints one 220×220 canvas of translucent warm speckles into a data URL and shifts it over the stage every 90 ms beneath a CSS radial vignette (`#dark`), giving the whole frame projector grain without touching the main render loop.

## A 1930s hotel dance band in Web Audio

Every stage has its own original 32-bar arrangement in `ding/songs.ts` — `foxtrot`, `softshoe`, `waltz`, and `stomp` upstairs, followed by a washboard `polka`, typewriter `quickstep`, 12-bar `boogie`, and frantic G-minor `chase` downstairs — written as chord symbols and half-beat melody strings:

```ts
// From ding/songs.ts — opening bars of the lobby foxtrot
const LOBBY = [
  ['C6', 'G5 . G5 . . E5 F5 F#5'],
  ['A7', 'G5 - E5 C#5 - A4 . .'],
  ['D7', 'A5 . A5 . . F#5 G5 G#5'],
  ['G7', 'A5 - F5 D5 - B4 . .'],
]
```

Every tune hides the same two short repeated notes (`ding, ding`) somewhere in its chorus, and each boss phase brings more players into the room: round 1 starts sparse, round 2 adds off-beat banjo chops, trombone slides, adding-machine woodblocks, or knocking boiler pipes, and round 3 layers clarinets, xylophone rolls, and growling brass. On **The Fire Bell**, the `chase` rhythm section drops down to just a quiet tuba pulse while the boss clangs its pattern so the player can lock onto the rhythm by ear.

### Putting the band on film, leaving cues dry

What makes `ding/instruments.ts` sound like 1930 rather than a generic chiptune is mostly what it throws away. All band instruments — a plunger-muted trumpet (`horn()` sweeping a bandpass filter for the "wah" plus a 27 Hz throat-growl LFO), a square-wave clarinet, a sliding trombone, a three-harmonic musical saw, a Karplus-Strong plucked banjo (`string()` + `chop()`), and rolling xylophone bars (`bones()`) — route through `onFilm()`:

- A `190 Hz` high-pass and `4.4 kHz` low-pass (matching early optical soundtracks — and keeping bass audible via overtones on phone speakers).
- An asymmetric `WaveShaperNode` (`tanh(x + 0.12)`) for warm valve saturation.
- A `DelayNode` modulated by two oscillators: `0.65 Hz` for reel wow and `9.3 Hz` for sprocket flutter.
- A short 0.32 s exponentially decaying noise convolver for a small recording room.

Crucially, **gameplay sound effects bypass `onFilm()`** and go straight to the room bus (with separate music and sound-effect volume sliders in `options.ts` scaled on a perceptual `step^1.5` curve). The player's desk bell (`strike()`), warning calls, and impact hits stay crisp above the warm, compressed band — and the bell is never dissonant because `band.ts` pitches every ring to the current bar's chord (`chordAt(n).notes[2] + 24`). Even better, the chord voicings in `songs.ts` are constructed so that across *all* chords, lane 0's note is always lower than lane 1's, and lane 1's is always lower than lane 2's — meaning The Lift's audio calls climb left to right even when the harmony shifts underneath.

### Keeping Web Audio smooth on slow phones

Two practical tricks in `band.ts` and `instruments.ts` prevent audio scheduling from causing frame drops:

1. **Pre-baked percussion and strings:** Karplus-Strong banjo strums, xylophone bars, woodblocks, and toms are synthesized once into cached `AudioBuffer`s (`once()`), and a stage's banjo chords are pre-warmed on `restart()` rather than on beat 1.
2. **Clock-driven lookahead with per-frame budgets:** The band follows the fight's clock (compensating for `ctx.outputLatency || ctx.baseLatency`) and queues scheduled notes into `waiting[]`, instantiating at most `A_FRAME = 4` notes per frame unless a note is due within `120 ms`. A busy 20-note beat spreads its Web Audio node creation smoothly across several frames instead of spiking one.

## Proving a rhythm game is fair (and in tune) in CI

Because `rules.ts`, `stages.ts`, `songs.ts`, `save.ts`, `story.ts`, and `options.ts` have zero browser dependencies, six headless test suites treat game balance, progression, and musicality as executable invariants.

### Playing hundreds of fights with simulated humans (`ding/rules_test.ts`)

Instead of testing only single-tick edge cases, `rules_test.ts` simulates full fights across all eight stages and both difficulties using parameterized players:

- **`reader()` (perfect)** at **240, 60, and 20 fps** — must win 100% of runs with all 3 hearts intact at every frame rate.
- **`DECENT` and `BEGINNER`** — Gaussian timing spread (`bell()`), reaction delay, occasional slips, and forgotten calls — must land inside calibrated win-rate, heart, and duration bands (`50–120 s` per fight, Easy friendly to beginners without being a free pass, Hard demanding real mastery while still letting beginners reach the final round often enough to unlock the next stage).
- **Degenerate bots** (`idle`, `masher`, `dodger`, `mashingDodger`, `stander`) — every single one must win `< 5%` of fights, proving you cannot cheese any boss by hopping well and mashing space.
- **Per-boss mechanic proofs:**
  - **The Lift:** a `DECENT` bot with `forgets: 1` (never reading the lamps) must lose at least 20 percentage points of win rate.
  - **The Bill:** a bot with `trusts: true` (ignoring returned items) must drop by at least 30 percentage points.
  - **The Washing Machine:** checks >1,000 clothesline items to ensure no two ever overlap closer than `0.4` of a spot and every item stays in view for at least `1.2 s` before landing.
  - **The Switchboard:** a bot acting on the first plug (`fixed: true`) must drop >30 percentage points, 25–75% of cords must move, and every swap must leave >`0.9 s` to react.
  - **The Boiler:** ignoring steam warnings (`steamed: true`) must drop win rate by >20 percentage points — and across >1,000 landings, `boxed === 0` proves steam never traps the bell under an unavoidable big hazard.
  - **The Fire Bell:** a bot playing strictly by eye (`deaf: true`, ignoring the clanged rhythm) must drop >30 percentage points, and every item must land *exact* to the beat one bar after its clang.
- **SHA-256 regression lock:** `TRUNK_AS_IT_WAS` hashes the full event stream of 8 seeded Trunk fights so refactors cannot subtly alter timing on the original boss.

### Unit-testing music theory (`ding/songs_test.ts`)

You cannot listen to a unit test, so `songs_test.ts` checks everything that can be verified on paper across all eight 32-bar tunes:

- Every sustained or chord-change melody note belongs to the active chord (including the 9th) or steps directly into a chord tone on the next note.
- Every tune stays within trumpet range (MIDI `69–88`), carries the two-note `ding, ding` motif, and keeps playing through band breaks.
- Every lane call climbs monotonically from left to right across *any* pair of chords in the song.

### Retune-proof saves (`ding/save.ts`)

When you rebalance a boss's BPM, hit count, or telegraph timing, old speed records become unbeatable or meaningless. `save.ts` stores a structural fingerprint — `fightKey()` (hits, BPM, gap, call/echo timings, clothesline mark lead, and switchboard plug/swap timings per phase) — beside each saved best time. If a stage is retuned, incomparable speed records are quietly set aside while keeping the player's unlocks and completion count intact.

## What the constraint bought

Dropping engines and external media did not cap **Ding!** at a small prototype — doubling the hotel from four bosses to eight did not require a single new asset pipeline. Boss behavior stayed a table of beats, animation stayed two clocks and a wobble function, storybook stills reused the existing room painters and character portraits, the band grew to eight 32-bar ASCII charts through the same virtual film strip, and every new downstairs gimmick shipped with a simulated-bot proof that it works.

You can play it right now at **[greentea524.github.io/games/ding](https://greentea524.github.io/games/ding/)** or browse the source in the [Web Games repository](https://github.com/greentea524/games).

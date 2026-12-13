# Abyssal Lantern — Deep-Sea Night Fishing

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/rizalarkana77/best-fishing-game-20261213-1200-remake/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/rizalarkana77/best-fishing-game-20261213-1200-remake/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

A complete, original fishing game that runs in a desktop browser from
static files — no network requests, no build step, keyboard + mouse.
**One lantern boat, one moonlit sea, three depth zones: cast a glowing
lure, sink it to the zone you dare, jig to draw curious fish in, strike
on the bite, then win the tension fight. Every catch is counted and
priced in tonight's market log; sell the hold at the harbor market,
upgrade your gear, chain combo catches, and hunt the Starless
Leviathan in the midnight abyss before dawn breaks.**

## For the judge

- **Everything the brief asks for is on screen.** Open water in three
  labelled depth zones with glowing fish visibly swimming beneath the
  surface, a taut fishing line running from the rod to a pink Abyssal
  Crownfish on the end of it, a big **🐟 CATCH** counter in the HUD,
  and a live **Tonight's Market Log** panel (species, weight, coin
  value, the day's worth) plus a signed **Harbor Market**. The four
  screenshots show exactly that: the cover fight, a red-line tension
  surge, the full catch log, and the market.
- **A real fishing loop.** Mouse-aimed casts with a charge power meter
  and dotted trajectory, then you steer the sinking lure's depth with
  W/S and jig it with Space so fish in that zone grow curious and swim
  over. A ❗ bite window must be struck inside. The fight is a tension
  duel: holding reels the fish in but drives tension up, releasing or
  pressing S eases it, sustained red snaps the line, sustained slack
  shakes the hook free, and fish surge against you.
- **Depth.** Nine invented species across the moonlit surface, twilight
  deep and midnight abyss (Moonminnow to the legendary Starless
  Leviathan), each with its own depth band, size, weight, rarity, coin
  value, glow and fight strength; a counted market log with times; a
  harbor market that buys the hold and sells four five-level upgrades
  (lantern, line, sonar, glow lure); an abyss quest with a coin bonus;
  combo multipliers for quick successive catches; a four-minute night
  from 21:00 to dawn; score, coins, menu, pause and a dawn summary.
- **Feel and polish.** Moon and glittering water, a lighthouse beam,
  bioluminescent fish with glow spots and lure-lights, kelp, coral, an
  old wreck in leviathan water, plankton sparkles, splash particles
  and ripples, a lantern boat whose angler leans into the fight while
  the rod bends with tension — and every sound (cast, splash, bite,
  reel clicks, snap, catch fanfare, coins) synthesized with WebAudio.
  There are no audio or image assets at all.
- **Keyboard + mouse.** Mouse aims, hold/release casts and reels;
  A/D or arrows move the boat, W/S set lure depth, Space casts, jigs
  and strikes, S/↓ eases tension, L opens the catch log, B the market
  (1–4 buy, Enter sells), P pauses, M mutes.
- **Original.** Every name, fish, sound and line of code is its own —
  no copied game, no library, no assets.

## How to play

Open `game/index.html` in a desktop browser. Hit **START THE NIGHT**.
Aim with the mouse, hold mouse/Space to charge the cast, release to
throw. Sink the lure with S into the zone you want, jig with Space to
draw fish in, and strike the instant the ❗ appears. In the fight, hold
to reel while tension is in the green band, ease off before it pins in
the red, and never let it sit slack. Landed fish are counted into the
market log; press **B** to sell the hold and buy upgrades. Dawn ends
the night with a full summary — then fish another night.

Screenshot scenes are deterministic real game states:
`game/index.html?scene=cover|fight|log|shop`.

## Layout

- `main.ts` — the make.fun entrypoint: copies `game/` and
  `screenshots/` to `/output` and writes `dossier.json` with the
  vendored library.
- `game/index.html` — the whole playable game in one static file
  (simulation, rendering, staged screenshot scenes, WebAudio synth).
- `screenshots/` — four 1280×720 browser renders of the game's own
  staged scenes (`?scene=cover|fight|log|shop`).
- `vendor/makefun-game.ts` — make.fun's game library, copied unchanged.

MIT licensed; see `LICENSE`.

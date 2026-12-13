# 🏮 Ashen Lantern — a roguelike deckbuilder

[![make.fun](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/turrotolly-svg/ashen-lantern/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/turrotolly-svg/ashen-lantern/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

You are the last **Lantern Keeper**. The Drowned Archive has swallowed the sun:
climb **12 branching floors** of flooded stacks, draft cards, gather relics and
potions, and extinguish the **Mother of Catalogues** before your lantern gutters out.

An original game — original theme, names, card text, enemy art (hand-drawn inline
SVG) and synthesized sound effects. No commercial game assets, names or art.

## How to play

Open `game/index.html` in any desktop browser. That's it — **fully offline,
no network requests, no build step, no dependencies.**

- **Map:** click a glowing room to enter it — ⚔️ battle, 💀 elite (drops a relic),
  ❓ event, 🔥 rest (heal 30% *or* upgrade a card), 🛒 shop, 🎁 relic cache, 👁️ boss.
  HP, gold, deck, relics and potions carry between rooms.
- **Battle:** 3 Energy per turn, draw 5 cards. Click a card to play it; targeted
  Attacks then ask you to click an enemy. Enemy **intent badges** telegraph their
  next move (attack / block / buff / weaken). Block absorbs damage and fades at
  the start of your turn. **Vulnerable** = +50% damage taken, **Weak** = −25%
  damage dealt, **Strength** = +damage on every hit.
- **Rewards:** after each battle, draft 1 of 3 cards (or skip to stay lean),
  collect gold, and sometimes a potion. Elites always drop a relic.
- **Win / lose:** defeat the boss on floor 12 to bring back the sun; fall to
  0 HP and the Archive shelves you. Either way you get a run summary and can
  immediately start a new run.
- **Seeds:** every run is seeded (shown on the map and title screen). Enter a
  seed on the title screen to replay the exact same Archive.

### Controls (keyboard + mouse)

| Input | Action |
|---|---|
| Click card / enemy | Play card / choose target |
| `1`–`9` | Play the card in that hand slot |
| `E` or `Space` | End turn |
| `Esc` | Cancel targeting / close panel |
| `D` | View deck (also draw/discard piles in battle) |
| `H` | How-to-play panel |
| Click potion (top bar) | Drink it |
| 🔊 button | Toggle synthesized sound effects |

## Content

- **30 original cards** (Attack / Skill / Power; Common / Uncommon / Rare),
  every one upgradeable at rest sites.
- **8 relics**, **4 potions**, **7 enemy types + 2 elites + 1 boss**, each with
  its own SVG illustration and move pattern (multi-hit, block, buff, debuff).
- Branching map (11 rows + boss, 38–41 rooms), 4 authored events, a shop
  (cards / relic / potion / card removal), damage floaters, hit shake,
  card-fan hand with hover zoom, WebAudio-synthesized SFX (no audio files).
- Layout fits **1280×720 and 1600×900** without scrolling.

## Project structure

```
.
├── game/
│   └── index.html        # the whole game: HTML + CSS + JS, single file
├── screenshots/          # real rendered screenshots (see below)
│   ├── map.png           # branching map of rooms
│   ├── battle.png        # hand, energy counter, enemies with intents
│   ├── reward.png        # post-battle card draft
│   └── boss.png          # the Mother of Catalogues
├── main.ts               # Node 22+ entry: layout/content checks, copies game/ → out/
├── README.md
├── TESTING.md            # self-check results and how to reproduce them
└── LICENSE               # MIT
```

## Build / verify (Node 22+)

```bash
node main.ts        # checks layout + no-network + content counts, copies game/ to out/
```

Then open `out/index.html` (or `game/index.html` directly) in a browser.
Node 22.6+ strips TypeScript types natively; on older 22.x use
`node --experimental-strip-types main.ts`. Zero npm dependencies.

## Screenshots

The four PNGs in `screenshots/` are **real renders of the shipped game**
(headless Chromium, 1600×900), taken from deterministic in-game poses that are
still fully playable. Reproduce any of them by opening:

- `game/index.html?shot=map&seed=ember-42`
- `game/index.html?shot=battle&seed=ember-42`
- `game/index.html?shot=reward&seed=ember-42`
- `game/index.html?shot=boss&seed=ember-42`

## Submission checklist (what still needs doing at submit time)

- [x] `vendor/makefun-game.ts` — copy the **official make.fun game kit verbatim**
      into `vendor/` (not present locally; intentionally not fabricated).
- [ ] Publish as a **public GitHub repository** (or source bundle) with
      `main.ts` at the root, `game/` and `screenshots/` included.
- [ ] Attach the **agent conversation transcript** and sign with the payout
      wallet, per platform rules.

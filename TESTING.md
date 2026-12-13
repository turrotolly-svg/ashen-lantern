# Self-check results — Ashen Lantern

All checks below were run locally against the shipped files
(Node v24.22.1; game code itself only needs a desktop browser, and
`main.ts` targets Node 22+).

## 1. Syntax

Extracted the inline `<script>` from `game/index.html` and ran
`node --check` on it: **OK, no syntax errors.**

## 2. No network

Grepped `game/index.html` for `http://`, `https://`, `fetch(`,
`XMLHttpRequest`, `WebSocket`, `<link`, `<img`: **zero matches.**
The game is a single self-contained file (HTML + CSS + JS, inline SVG
enemy art, WebAudio-synthesized sound) and plays fully offline.

## 3. Headless logic tests (19/19 passed)

Loaded the game script in a Node `vm` with minimal DOM stubs and tested
the exposed pure helpers (`window.__ASHEN__`):

- 30 cards, every card renders rules text in both normal and upgraded form;
  Common/Uncommon/Rare all present.
- 8 relics, 4 potions, 9 enemy templates (7 regular/elite + boss).
- Damage math: base + Strength; Weak = −25%; Vulnerable = +50%.
- Block absorbs damage before HP, including full absorption.
- Shuffle is a true permutation (draw/discard/reshuffle building block).
- Map generation across 4 seeds: always 12 rows ending in the boss,
  **every room reachable** from the first row, and every room type
  (battle/elite/event/rest/shop/relic/boss) present.
- Same seed ⇒ identical map (deterministic runs).

## 4. Real-browser playthroughs (headless Chromium via Playwright)

An automated player (focus-fire lowest-HP foe, play Block into big
intents, rest when hurt, draft highest-rarity reward, buy relics/cards)
played complete runs from the title screen through map → battles →
rewards → rest/shop/event rooms to a win/lose settlement:

- Full runs terminate correctly on the victory/defeat screen with a run
  summary; **zero page errors** across all runs.
- Balance was tuned from these runs (player HP, encounter sizes, enemy
  HP/damage, small post-battle heal) so a sensible line of play can win.

## 5. Layout

- 1600×900: screenshots in `screenshots/` (map, battle, reward, boss),
  real renders of the shipped game from `?shot=…&seed=ember-42` poses.
- 1280×720: `scrollWidth/scrollHeight` equal the viewport (no scrolling)
  and the fanned hand's lowest card bottom is inside the viewport.

## 6. `node main.ts`

Verifies layout, screenshot count (4), no external references, content
counts (30 cards), then copies `game/` → `out/`: **all checks passed,
exit code 0.** It also reports that `vendor/makefun-game.ts` is not yet
present (official kit to be added verbatim at submission time).

## Packaging pass (2026-12-13, pre-submission)

- Screenshots palette-quantized to stay under the 512 KiB cap:
  battle 232 KiB, boss 222 KiB, map 137 KiB, reward 146 KiB
  (was 803/782/411/393 KiB). Same 1600×900 real renders.
- `main.ts` made grader-compatible: honors `MAKEFUN_OUTPUT_DIR`,
  copies `game/` + `screenshots/` to the output directory with
  0644/0755 modes, checks screenshot caps, and writes `dossier.json`
  via `vendor/makefun-game.ts` `buildDossier` when that official kit
  file is present. Local run: all checks pass, exit 0.
- LICENSE gained the `SPDX-License-Identifier: MIT` line.
- Still missing: `vendor/makefun-game.ts` (official kit, verbatim) —
  after adding it, re-run `node main.ts` to confirm `dossier.json`.

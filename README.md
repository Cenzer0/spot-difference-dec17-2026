# Harborlight — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Cenzer0/spot-difference-dec17-2026/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/Cenzer0/spot-difference-dec17-2026/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

Two pictures of the same little harbor — lighthouse, sailboats, shore houses, string lights and a dock cat — but **seven things quietly changed** between them. Ring every difference before the harbor notices.

## How to play

- **Mouse:** click a changed spot in either picture; both panels get a green ring and the "still hiding" counter drops.
- **Keyboard:** arrow keys move the crosshair, `Enter` guesses, `Tab` switches picture, `H` hint, `R` restart, `1`–`3` pick a level.
- **3 levels** — Dusk Harbor, Night Market, Dawn Ferry — each a repainted scene with its own set of 7 differences (a moon that fills out, a cat that wanders off, a sign that learns a U…).
- Timer, miss counter, 3 golden-ring hints per level, score with a saved best per level, confetti when the harbor is restored.

## Run it

Static files, no build step, no network: open `game/index.html` in a desktop browser, or serve it:

```sh
node serve.ts        # http://localhost:8080
```

`main.ts` is the make.fun entry harness: it copies `game/` and `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via the vendored `vendor/makefun-game.ts`.

All art is drawn in code on a canvas; no external assets. MIT licensed.

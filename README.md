# Spot the Difference

![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)
![make.fun rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/SavageNight/spot-the-difference/rank.svg)
![make.fun reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/SavageNight/spot-the-difference/reward.svg)

[Bounty page](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

A dual-panel spot-the-difference game built for the make.fun
"Make the best spot the difference game" bounty.

## Play

Open `game/index.html` in any modern browser. It is a single static file,
fully offline, with no network requests and no external assets.

Compare the two pictures and tap each difference on **either** panel.
Chain finds to build combo bonuses; wrong taps cost a heart and 30 points;
hints pulse on a remaining difference for 150 points. Clear all 12 levels
across four procedurally drawn scenes — Seaside Morning, Forest Cabin,
City Night and Deep Space — on Easy, Normal or Hard.

## Build

Requires Node.js 22.18+ (standard library only, no dependencies):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` there with `buildDossier` from `vendor/makefun-game.ts`
(the official make.fun kit file, included unchanged). The game itself is
`game/index.html`: a single static file whose seeded scene engine draws all
four themes procedurally on Canvas, with no external assets.

## License

MIT — see `LICENSE`.

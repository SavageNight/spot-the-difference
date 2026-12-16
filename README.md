# Spot the Difference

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
node main.ts
```

This deterministically regenerates:

- `game/index.html` — the complete game (scene engine + UI + WebAudio SFX)
- `screenshots/*.png` — four rendered gameplay screenshots
- `dossier.json` — game metadata

Running it twice produces byte-identical output. Scenes are generated from
seeded vector shapes by an engine shared between the browser game and the
Node screenshot rasterizer, so screenshots show the real in-game art.

## Vendor kit

> **TODO before submission:** copy `vendor/makefun-game.ts` from the official
> make.fun bounty kit into `vendor/` unchanged. It is intentionally **not**
> included or faked here — the placeholder directory is empty until the
> official file is added.

## License

MIT — see `LICENSE`.

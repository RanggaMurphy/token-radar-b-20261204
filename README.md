# Token Radar — pre-token protocols ranked by implied value

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/RanggaMurphy/token-radar-b-20261204/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/RanggaMurphy/token-radar-b-20261204/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A dashboard that ranks the protocols most likely to launch a token next, from a sealed
DefiLlama snapshot dated 14 November 2026. It scores every protocol the snapshot records
as having no token and that is not a wrapped, staked or bridged product of a token that
already trades, and it ranks them by implied value: a model of TVL, seven-day growth, age
with no token, and chain breadth.

## What it hands in

- `board.json` — 178 ranked rows: the 40-protocol watchlist plus 138 pre-token protocols
  below the $50M floor. Each row carries its implied value, the model's four multipliers,
  and an eight-step farm plan with a cost and a time per step.
- `dashboard/` — a static page with no network: the board, full search and filters
  (category, chain, seven-day growth, watchlist only), sorting on every column, a
  per-protocol detail view with the model's inputs, a farm plan and risk notes, a
  side-by-side comparison of up to three protocols, a live model sandbox that re-ranks
  the board, a transparent methodology section, and the live-token protocols set aside
  with their market caps.
- `screenshots/` — three screenshots: the board, a detail view, and a filtered view.
- `dossier.json` — the dossier the judge reads, built from the dashboard and screenshots.

## The model (radar-2)

```
implied = round( tvl_usd x 0.25
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (0.9 + min(chains, 10) / 10 x 0.2) )
```

TVL is the economic weight, seven-day growth is momentum, age with no token is
overdue-ness, and chain breadth is reach. The growth clamp keeps one wild week from
deciding the ranking. No protocol name is ever special-cased: one function scores every
row, and the dashboard recomputes each row live from the same snapshot figures.

## What is left out, and why

A protocol is left out when it is a wrapped, staked or bridged product of a token that
already trades: a category of Bridge, Canonical Bridge, Liquid Staking, Liquid
Restaking, Restaked BTC or CEX; a name carrying the whole word wrapped, staked or
staking; a name beginning with an exchange name; or a name ending in a version marker.
That is why 92 pre-token protocols above the floor are not ranked, among them the
largest wrapped bitcoin, staked ether and bridged stablecoin products in the snapshot.
Ranking them as launch candidates would mistake a product for a protocol.

## Run it

Node 22, standard library only, no install:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

The program reads the sealed snapshot, writes `board.json`, `data.js`, `dashboard/`,
`screenshots/` and `dossier.json` to the output directory, and runs twice to the same
bytes. Inside the grader the snapshot is mounted at `/input` and the output is
`/output`.

## Files

- `main.ts` — the entrypoint: read the snapshot, build the board, write the outputs.
- `lib/model.ts` — the value model, the board builder, the farm plans, and the
  dashboard dataset.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit.
- `dashboard/index.html`, `dashboard/app.css`, `dashboard/app.js` — the page.
- `screenshots/` — the three screenshots the dossier carries.
- `METHODOLOGY.md` — the full write-up: the model, the exclusions, the farm plans.

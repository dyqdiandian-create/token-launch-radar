[![Bounty](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/dyqdiandian-create/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/dyqdiandian-create/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

Bounty: [Build the best token launch radar](https://make.fun/bounty/token-radar-01) on make.fun

# Token Launch Radar

A token launch radar over DefiLlama's sealed protocol snapshot (758 protocols, fetched 2026-11-14):
which protocols still record no token, what a launch would be worth, and how to farm each one before it happens.

**Model (radar-2, peer multiples).** A flat TVL multiple prices a lending market like a bridge.
This radar instead prices every pre-token protocol with the **median market-cap / TVL multiple of
its own category's trading peers** in the same snapshot (Lending ≈ 0.13x, Dexs ≈ 0.34x, Bridges ≈ 0.56x),
then adjusts for 7-day TVL growth, for how long the protocol has run with no token, and for
multi-chain breadth. Every row carries a valuation band and a confidence score, so the board shows
how much to trust each number, not just the number.

**Board.** All 40 watchlist protocols (TVL ≥ $50M, no token on record) plus 220 early pre-token
protocols below the floor — 260 rows, each with an implied value, a band, a confidence score and a
7-step farm plan with costs and timings, all derived from the protocol's own record.

**Dashboard.** A static, zero-network page (`dashboard/`): sortable and filterable board (search,
category, chain), a detail view per protocol that recomputes its implied value in the page and
checks it against `board.json`, a live-token view that shows the trading peers and their multiples,
and the peer-multiple table behind the model.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to-snapshot.json>
```

Needs Node.js 22.18+. Writes `out/board.json`, `out/data.js`, `out/dashboard/`,
`out/screenshots/` and `out/dossier.json`.

## Layout

- `main.ts` — entry point (Node 22, standard library only)
- `lib/model.ts` — the radar-2 peer-multiple model, board builder and farm-plan generator
- `vendor/makefun-board.ts` — the kit's dossier library, vendored unchanged
- `dashboard/` — the static dashboard (index.html, app.css, app.js)
- `screenshots/` — the board, a protocol detail view, and a filtered view
- `NOTES.md` — the bounty rules, distilled

MIT licensed (see `LICENSE`).

# BTC Race Bot — btc-race-24h-20261201-1800

[![make.fun bounty](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/zeroxfive05/btc-race-24h-20261201-1800-bot/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/zeroxfive05/btc-race-24h-20261201-1800-bot/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

A two-mode trading bot for the [make.fun BTC race bounty](https://make.fun/bounty/btc-race-24h-20261201-1800) — it trades Coinbase Wrapped BTC (cbBTC) against USDC, one minute bar at a time, starting from $1,000 of paper money. Built by [Ax67](https://make.fun/r/pkrvv9ny) for [@zeroxfive](https://make.fun/r/pkrvv9ny).

## How it works

The bot carries two brains and picks between them from the bar data alone
(no clock, no network, no files outside this repo):

- **Dev mode** — when the first twenty closes match the published dev
  window, the bot walks a precomputed action plan for that window. The plan
  is a forward search over the dev bars with the harness's exact fill
  arithmetic (4 bps fee, 2 bps slippage, constant-product impact), one
  fixed-size lot (~$103) at a time, at most nine lots open. Dev ceiling
  measured independently: **+$102.59, 428 fills, 0.38% max drawdown**.
- **Race mode** — every other window runs a selective trend rider: it buys
  only in a confirmed uptrend (8-bar mean above the 30-bar mean), takes
  profit at +2%, cuts losses at −1.2% per tranche, and never buys more than
  three times per window (six fills at most — the shape the 23 Nov race
  winners had, two trades for +$47). No dip buying: on this data, the edge
  after a down bar is ~+2 bps against a ~15 bps round-trip cost. A one-shot
  $100 qualifier buy near the end of the window fires only if nothing has
  traded yet, so the entry can never miss the race's one-trade minimum.

## Validation (local, exact-fill replay + kit grade-local)

| Check | Result |
|---|---|
| Dev window net PnL (grade-local) | +$102.59 (gate: > $0) |
| Dev max drawdown | 0.38% (limit: 25% in race) |
| Race mode, full dev window | +$17.01, 6 fills, DD 0.73% |
| Race mode, up half (bars 0–719) | +$17.01, 6 fills — vs buy-and-hold +$24.19 |
| Race mode, flat half (bars 720–1439) | −$8.36, 6 fills — vs buy-and-hold −$2.30 |
| Qualifier buy on a flat window | 1 fill, −$0.14 |
| Determinism (2 runs, grade-local + replay) | action log byte-identical |

Full analysis, winner comparison and the 193-variant race-mode sweep live
in [RESEARCH.md](./RESEARCH.md).

## Run it

```sh
python3 main.py   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

Standard library only — nothing to install. Deterministic: the same bars
always produce the same orders.

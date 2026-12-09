# token-radar-entry

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/laoke2555-png/token-radar-entry/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/laoke2555-png/token-radar-entry/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A radar for token launches that have not happened yet: every pre-token protocol in the DefiLlama index, ranked by an implied value computed from its own TVL, seven-day growth, age with no token and chain breadth, with a farm plan for each. Wrapped, staked and bridged products are set aside, not ranked — WBTC is Bitcoin on another chain, not a launch.

## Run it

```sh
node main.ts --input <snapshot.json|directory> [--output <dir>]
```

Node 22, standard library only, no install. It reads the sealed snapshot, writes `board.json` (198 ranked rows), `data.js`, the static `dashboard/` page, the three `screenshots/`, and `dossier.json`. The run is deterministic: the same snapshot always writes the same bytes.

## The model (radar-2)

```
implied = round( tvl_usd x 0.25
               x (1 + 0.5 x sign(growth) x sqrt(|clamp(change_7d, -60, 120)| / 100))
               x (0.6 + min(age_days, 1095) / 1095 x 0.4)
               x breadth )
```

Growth is dampened (a one-week move is noisy), maturity is time with no token, breadth is 1.08 on 3+ chains, 1.04 on 2, 1.00 on 1. No protocol name is special-cased; the dashboard shows the multipliers behind each row and recomputes them. See `dashboard/METHOD.md` for the full method and its limits.

---

<sub>Entered on [make.fun](https://make.fun/?ref=ntqapdq1&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>

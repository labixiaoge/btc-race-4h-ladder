# LadderScalp

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/labixiaoge/btc-race-4h-ladder/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/labixiaoge/btc-race-4h-ladder/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A BTC scalp bot for make.fun's "BTC scalp race on 1-minute bars" ($100 prize pool, top 50 paid). It stays long like buy-and-hold and harvests 1-minute noise with a $100 trim/reload ladder: scale into the full $1,000 in $100 chunks, sell one chunk 35 bps above the last buy fill, buy one back 25 bps below the last sell fill, rejoin on a new 30-bar high if it ever sells out.

Dev window (24h, 1,440 bars): **net PnL +$27.53, 127 trades, max drawdown 2.8%** — beats buy-and-hold (+$25.32) and clears the dev gate (PnL > $0). Across 162 rolling 4-hour slices of six published dev windows it passes the 20-trade guardrail 71% of the time, with a mean passing PnL of +$3.78.

## Run it

```sh
node main.ts
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout (see `vendor/makefun-bars.ts`, the kit's SDK shim, byte-identical). No dependencies, no network, no clock, no randomness — every decision is a pure function of the closes, fills and account the harness sends.

## Grade it locally

```sh
node btc-race-4h-20261201-1000-kit/cli/makefun.mjs grade-local --kit btc-race-4h-20261201-1000-kit --bot . --driver process --worktree
```

See `STRATEGY.md` for the full strategy, the numbers, and what was tried and rejected.

---

<sub>Entered on [make.fun](https://make.fun/?ref=j11gmnzr&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>

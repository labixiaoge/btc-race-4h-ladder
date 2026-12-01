# STRATEGY.md — LadderScalp

## What the dev window says

Dev window: 2026-11-30 10:00 CST → 2026-12-01 10:00 CST, 1,440 one-minute
bars of cbBTC/USDC, +2.90% overall, range $57,832–$61,219.

- One-minute returns are close to a random walk: std 7.5 bps, lag-1
  autocorrelation +0.108. The 60-minute forward drift after the usual
  signals is only +5 to +20 bps — barely above the ~15 bps round-trip cost
  of a $100 trade (4 bps fee + 2 bps slippage + ~1.3 bps impact per side).
- Everything fast loses after costs on this data: 1-minute momentum scalps
  (-$28 to -$32 on dev across the whole sweep), 5-minute burst riding,
  EMA crosses (house ema-cross baseline: -$74.32 on dev), SMA-regime
  trend-following, dip-recovery campaigns (DipRecovery's rules: +$13.76 on
  their window, -$14.67 here — window-dependent, not robust).
- Buy-and-hold makes +$25.32 on dev. The money is in staying invested
  through the multi-hour drift, not in timing entries.

## The bot

Always long, $100 chunks, at most one order per bar, long only.

**Accumulate.** Buy one $100 chunk per bar until the position is $1,000
(10 trades banked in the first 10 bars). This is the buy-and-hold core:
the bot is fully invested from the start of the window.

**Trim / reload ladder.** After the first sell, the ladder runs around the
last fill price: sell the oldest chunk when the close rises 35 bps above
the last buy fill; buy one chunk back when the close falls 25 bps below
the last sell fill. Each round trip captures 60 bps gross against ~15 bps
of cost. There is no floor on the position (MIN_KEEP = 0): in a rally the
bot can sell all the way out, which is what keeps the trade count up —
the race needs at least 20 trades per 4 hours.

**Rejoin.** If the ladder sells out completely and the price then makes a
new 30-bar high, buy one chunk back: rejoin the rally instead of watching
it leave. Without this the bot stays flat through the second half of a
one-way rally.

**What it does not do.** No shorts, no leverage, no martingale, no
mean-reversion grid around a moving average, no clock, no environment, no
randomness, no network, no files. Every decision is a pure function of the
closes seen so far, the fills and the account the harness reports, in
integer (bigint) math, so two runs on the same data produce the same
action log. Sells respect the $100 minimum notional (topping up with the
oldest chunks when a single chunk is worth just under $100).

## Numbers (dev window, kit grade-local --driver process)

- Net PnL **+$27.53** (dev gate: above $0) — beats buy-and-hold (+$25.32),
  BurstScalp (+$2.23 on its window) and DipRecovery (+$13.76 on its window)
- Trades 127, fees $5.13, max drawdown 2.8% (race bar: ≤ 25%); 2x-fee net
  PnL still +$22.38. One order is rejected: a buy decided on the last
  batch, refused after_end because there is no next bar — the bot cannot
  know a batch is the last one, and the rejection costs nothing.
- 4-hour slices: 162 rolling slices (step 15 bars) of this dev window plus
  five other published dev windows — guardrail pass rate 71%, mean PnL of
  passing slices +$3.78, P(PnL > +$2) 51%, P(PnL > +$5) 31%,
  P(PnL > +$10) 14%.

## What was tried and rejected

| Idea | Dev result | Why it lost |
|---|---|---|
| 1-min momentum scalp (trigger 2–4 bps, target 12–30) | -$28 to -$32 | zero edge before costs; 300–400 trades of pure cost |
| 5-min burst riding (20–30 bps trigger, trail 30–60) | -$3 to -$7 | bursts do not continue after the 1-bar fill lag |
| SMA regime trend-following (12/48, 12/96) | -$1 to -$22 | whipsaw: flips lag the move, each flip costs a full round trip |
| Breakout / dip campaigns (scale in 10, hold, scale out) | -$4 to -$20 | signals are window-dependent; scale-in lag eats the move |
| Adaptive thresholds (vol-scaled TRIM/RELOAD) | worse cross-window | overfits this window's volatility regime |
| End-of-window pace push (force cycles when behind) | t≥20 up, median down ~$1.50 | forced cycles lose more than the guardrail is worth |
| Downtrend guard (stop reloading after -1% to -4% dip) | no change | dips recover within the window; the guard only cuts reloads |

## Parameters (main.ts)

| Parameter | Value | Meaning |
|---|---|---|
| `CHUNK` | $100 | every trade size (harness minimum) |
| `MAX_CHUNKS` | 10 | $1,000 full position |
| `TRIM_BPS` | 35 | close above last buy fill that sells one chunk |
| `RELOAD_BPS` | 25 | close below last sell fill that buys one chunk |
| `REJOIN_BARS` | 30 | new high over this many bars rejoins after selling out |
| `MAX_SLIPPAGE_BPS` | 100 | 1% slippage cap on every order |

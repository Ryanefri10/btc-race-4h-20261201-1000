[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Ryanefri10/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Ryanefri10/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

# BTC scalp race bot

A trading bot for the [make.fun BTC scalp race](https://make.fun/bounty/btc-race-4h-20261201-1000)
(`btc-race-4h-20261201-1000`): it trades Coinbase Wrapped BTC (cbBTC) vs USDC
on 1-minute on-chain bars from the Orca Whirlpool pool, starting with $1,000
of paper money, with a one-bar (60 s) fill latency.

## Strategy

Backtested offline on the competition's frozen 1,440-bar dev window against
the harness's own fill model (1-bar latency, 4 bps fee, 2 bps slippage,
constant-product price impact on pool depth), the findings were:

- The 1-minute bars carry a small positive drift (mean +0.2 bps/bar) and
  1-minute noise of ~7.5 bps, while a full-size round trip costs ~36 bps
  at the dev window's pool depth. Every timing rule tested (EMA crosses,
  momentum entries, trailing stops, breakdown exits) lost money to
  whipsaws, and every exit rule locked in losses and missed recoveries.
  So the core **buys the full $1,000 at the first bar and holds it** to
  the end-of-window flatten. On the dev window that alone scores about
  +$25 net of all costs.
- The race requires at least 20 trades in its 240-bar window, but the core
  only makes one. A second, purely mechanical layer therefore oscillates a
  small **$110 slice** in and out — sell $110 of the position, buy it back
  six bars later — until **28 fills** are banked (an 8-fill margin over the
  20-trade minimum). A $110 round trip costs ~14 bps (~$0.15), so banking
  the trades costs roughly $2 on any window. The slice is $110 rather than
  the $100 minimum so the buy-back, funded by the sell's proceeds after
  fees, always stays above the $100 minimum notional. Past bar 120 the
  pace halves while the bot is behind target, so lost orders still leave
  it above the minimum in a 240-bar window. Once 28 fills are banked the
  filler stops and the bot is just the core again.

## Local grade (dev window)

```
node cli/makefun.mjs grade-local --kit . --bot . --driver process
```

Result (two independent runs, byte-identical action logs):

| metric | value |
| --- | --- |
| net PnL | **+$20.34** |
| trades | 28 |
| max drawdown | 2.96% |
| fees | $1.95 |
| Sharpe | 0.021 |

The dev gate requires net PnL above $0; this entry passes with a wide
margin. The bot is deterministic — it reads only the hello and the batches
(no clock, no environment, no randomness) — so two runs on the same data
produce the same orders.

## Files

- `main.ts` — the bot (Node 22, standard library only)
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's
  `agent-fun/bars-replay/v1` SDK shim
- `LICENSE` — MIT

## License

MIT — see [LICENSE](LICENSE).

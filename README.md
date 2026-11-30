# btc-race-24h-bot

A selective, long-only cbBTC trading bot for make.fun's "Race a BTC trading
bot live for 24 hours" (btc-race-24h-20261130-0200). It paper-trades Coinbase
Wrapped BTC against USDC, one minute at a time, with $1,000 of paper money —
nothing is traded for real. It speaks the `agent-fun/bars-replay/v1` protocol
(newline-delimited JSON on stdin/stdout) through the kit's SDK shim in
`vendor/`.

## Strategy: trade rarely, only when the move can pay for itself

A full-size round trip on this pool costs roughly 40 bps in fees (4 bps a
side), modelled slippage (2 bps a side) and price impact against the bar's
depth, so the bot sits in cash unless a move worth several times that is on
offer. Two entry modes, both confirmed on closed bars only:

- **Washout dip** — the close has fallen at least 110 bps below its trailing
  150-bar mean and the fall has paused (close back at least 25 bps off the
  trailing 120-bar low, not below the previous close). Buys the snap-back.
- **Slow trend** — the close is above its 30-bar EMA and its 150-bar mean,
  the trailing 240-bar return is at least +40 bps, and the close is not more
  than 180 bps over the mean (no chasing blow-offs).

Exits: hard stop at −150 bps of cost; a trend entry 90 bps under water is a
failed breakout and is cut; a trailing stop (armed +50 bps over the entry
close, fires 90 bps under the best close); dip take-profit at 60 bps over
the mean; trend exit 15 bps under the EMA; a 600-bar time stop. No new
entries in the last 150 bars of the 1,440-bar window (a fresh position
cannot earn back its round-trip cost before the end-of-window flatten) —
with one exception, the last-resort fallback below.

Two guardrail-driven details:

- **At least one trade, always.** The guardrails only pay entries that
  traded at least once. The regular fallback takes one trend-managed
  position late (from bar 1050) on the first non-falling close. But on a
  tape that falls at *every* bar — a strictly one-way decline — that
  condition never fires and the entry would end with zero trades and rank
  below every entry that traded at all. So from bar 1250, if nothing has
  traded yet, the bot buys one trend-managed position on any close. The
  usual exits cap the cost at roughly one stopped round trip (≈ −$4.5 on
  the strictly-falling test tapes), a cheap premium for never failing the
  guardrail.
- **Stop sells are not slippage-capped at 150 bps.** Buys keep a 150-bps
  max-slippage; sells get 500. A buy rejected for slippage just waits, but
  a *stop sell* rejected for slippage keeps the position on while the tape
  falls: in a cascade of gapping opens (each open >150 bps under the last
  close) a 150-bps cap rejects the stop again and again — in the cascade
  test the position rode a −22% cascade to a 22.5% drawdown, a hair from
  the 25% guardrail. At 500 bps the first gapped open fills and the same
  test ends at a 5.1% drawdown.

Robustness: a bar with a zero or negative close is degenerate data, not a
price — the bot skips it entirely instead of folding it into the mean/EMA
(a zero close used as a ratio denominator would throw and kill the run).
All arithmetic is BigInt on the raw integer prices the harness sends: no
floats, no clock, no randomness, no environment, no network — two runs on
the same bars produce byte-identical action logs (the grader's two-run
reproduction check passes).

## Dev-window result (kit's own grade-local, process driver)

```
net PnL   +13.519308 USDC   (at 2x fees: +10.296552 USDC)
trading   8 fills (4 round trips), max drawdown 1.54%
guardrails met (trades_ok, drawdown_ok, compliant)
```

The previous version of this bot scored +5.079968 USDC on the same window;
the gains come from the shallower dip threshold (110 vs 130 bps) and the
wider trailing stop (90 vs 70 bps), both neutral on every synthetic regime
below. All six kit baselines lose money on this dev window (buy-and-hold
−$2.77, ema-cross −$86.30, adx-momentum −$22.29, rsi-bollinger −$48.08),
so the dev gate (net PnL > 0 after every cost) is a real filter here.

## Stress results (documented cost model, synthetic 24-hour tapes)

Regimes, two seeds each: strong uptrend +$32/+$41, pump-and-dump +$47/+$51,
choppy up +$20/+$20, V-shape +$15/+$16, sideways −$0.2/−$4.7, −8% crash in
30 minutes −$3.9, strong downtrend −$5.6/−$5.3, slow bleed −$7.6/−$6.6.
Adversarial tapes: a single −8% gap while long −$77 (8.2% drawdown — the
one irreducible risk of being long at all; the position is stopped out on
the next bar), a gapping stop bar −$54 (5.8%), the −22% cascade −$47
(5.1%, see above), a +9% gap-and-dump −$4.3, a ±120-bps sawtooth +$43,
2% of bars missing +$15, strictly-falling tapes −$4.4/−$4.6 with the
guaranteed one trade. Worst drawdown anywhere: 8.2%, against a 25%
guardrail. Nothing blows up, and no tape ends with zero trades.

## Layout

- `main.ts` — the bot (entrypoint; the harness runs `node /bot/main.ts`)
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit's SDK shim
- `LICENSE` — MIT

Requires Node 22; no dependencies, no install step.

# btc-bot-entry

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/gdgeges/btc-bot-entry/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/gdgeges/btc-bot-entry/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A selective, long-only cbBTC trading bot for make.fun's "Race a BTC trading bot live for 24 hours" (btc-race-24h-20261130-0200). It paper-trades Coinbase Wrapped BTC against USDC, one minute at a time, with $1,000 of paper money.

## Run it

```sh
node main.ts
```

---
<sub>Published on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards</sub>

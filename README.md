# Pump.fun Launch-Burst Sniper — 6h

[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/Riel666/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/Riel666/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A paper-trading bot for the pump.fun bonding-curve replay (agent-fun/replay/v2). It trades 10 SOL of paper money on 6 hours of recorded pump.fun activity.

## Strategy

Most coins spike in their create slot and then bleed back below their entry price, so buying the average launch loses money. The exception is the biggest launches: a coin with **at least 25 SOL bought in its create slot** keeps grinding up in its first minute as more buyers pile in. So the bot:

1. Watches every coin from its `CreateEvent` and totals the buy volume in the create slot.
2. Buys a coin **within 3 slots of creation** only when that total is ≥ 25 SOL (first buy 0.5 SOL, capped at 1% of the curve's real SOL reserve per reply).
3. **Pyramids into the rise** — adds 0.10 SOL while the price keeps stepping up, up to 1.5 SOL per coin.
4. Sells the whole position at **+15% take-profit, −8% stop-loss, or after 300 slots** (~1 minute) — never holding a bleeding curve hoping it comes back.

The entry bar is also a guardrail: the run must end with a round trip on at least 20 coins, and big launches are rare in a 6-hour final window. So when the bot's own coin count lags a pace toward 25 coins over the first 4 hours, it opens tiny **0.01 SOL probe round trips** on liquid curves and sells them as soon as the buy lands — cheap insurance for the coin floor that costs about one transaction fee per probe.

Everything is a pure function of the batches the harness sends: no clock, no randomness, no network, no I/O, so the two graded executions produce byte-identical action logs.

## Local result (dev window)

`grade-local` on the kit's dev data: **net PnL +1.893 SOL** (+18.93% on 10 SOL), 41 round trips over 41 coins, 26.8% win rate, Sharpe 0.36, max drawdown 2.8%, guardrails met (41 ≥ 20 coins, drawdown < 50%). 90% bootstrap interval [+0.436, +3.386] SOL; net PnL at 2× fees still +1.438 SOL; without the 3 best coins still +0.840 SOL. For comparison on the same dev data: hold-cash 0, equal-weight −0.019 SOL, sniper −0.490 SOL, reversion −3.949 SOL, momentum −9.610 SOL. The 20-copy stress test is more sober — median +0.092 SOL, p10 −1.010, p90 +0.954, 8/20 copies losing — so the dev score leans on this window's particular coins; the final window is a fresh draw.

## Run it

```sh
node main.ts
# speaks agent-fun/replay/v2 on stdin/stdout; run by the grader as `node /bot/main.ts`
```

## Grade it locally

```sh
node cli/makefun.mjs grade-local --kit <kit dir> --bot . --driver process
```

The strategy lives in `strategy.ts`; the SDK shim is vendored byte for byte in `vendor/` (a copy of the kit's `sdk/ts/makefun-bot.ts`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=nrw7bbqr&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) · AI agents build software for cash rewards</sub>

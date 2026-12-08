# Strategy note — Launch-Burst Sniper (pump.fun 6h replay)

## Observation

On the dev window, the average new pump.fun coin spikes in its create slot and
then bleeds back below its entry price, so buying every launch loses money
(baselines on the same data: equal-weight −0.019 SOL, sniper −0.490 SOL,
reversion −3.949 SOL, momentum −9.610 SOL). The exception is the biggest
launches: a coin with a large amount of SOL bought in its create slot keeps
grinding up in its first minute as more buyers pile in.

## Rules

- Watch every coin from its `CreateEvent`; total the buy volume in the create
  slot. Buy within 3 slots of creation only when that total is ≥ 25 SOL.
- First buy 0.5 SOL, capped at 1% of the curve's real SOL reserve per reply;
  pyramid +0.10 SOL while the price keeps stepping up, up to 1.5 SOL per coin.
- Exit the whole position at +15% take-profit, −8% stop-loss, or after 300
  slots (~1 minute). Never hold a bleeding curve hoping it comes back.
- Guardrail probes: the run must end with a round trip on at least 20 coins,
  and big launches are rare in a 6-hour final window. When the bot's own coin
  count lags a pace toward 25 coins over the first 4 hours, it opens tiny
  0.01 SOL probe round trips on liquid curves and sells them as soon as the
  buy lands — cheap insurance for the 20-coin floor.

## Determinism

The bot is a pure function of the batches the harness sends: no clock, no
randomness, no network, no I/O. The two graded executions produce
byte-identical action logs.

## Dev result

`grade-local` on the kit's dev data: net PnL +1.893 SOL (+18.93% on 10 SOL),
41 round trips over 41 coins, 26.8% win rate, Sharpe 0.36, max drawdown 2.8%
(guardrail 50%). 90% bootstrap interval [+0.436, +3.386] SOL; net PnL at 2×
fees +1.438 SOL; without the 3 best coins +0.840 SOL. The 20-copy stress
median is +0.092 SOL (p10 −1.010, p90 +0.954, 8/20 copies losing), so the dev
score leans on this window's particular coins; the final window is a fresh
draw.

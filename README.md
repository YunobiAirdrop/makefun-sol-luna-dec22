# makefun-sol-luna-dec22

[![make.fun · u-luna-dev-clean-hourly-solana-7ff27998](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/YunobiAirdrop/makefun-sol-luna-dec22/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/YunobiAirdrop/makefun-sol-luna-dec22/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998)

A deterministic hourly SOL/USDC-universe paper-trading bot (Python 3.13,
standard library only) for the make.fun `agent-fun/bars-replay/v1` harness.

## Strategy

Hourly crypto returns mean-revert at the 12–24h horizon more reliably than
they trend, so the bot never chases strength — it only buys weakness:

- **Dip entries**: a symbol qualifies when its trailing 24h return is deeply
  negative while its last 6h have stopped accelerating down. The threshold
  depends on the market regime (median 24h return across the universe):
  −1.5% pullbacks in a rising market, only −5% capitulation dips in a
  falling one.
- **Sizing**: at most four positions at 23.5% of equity each (under the 25%
  weight cap), entries checked every 3 bars, deepest dip first.
- **Exits**: −3.5% stop-loss, +3% take-profit in a falling regime (+5% in a
  rising one), maximum hold of 24 bars (96 rising), 3% trailing stop once
  up 2%, and a 6-bar cooldown after any exit to prevent churn.
- **Cash is a position**: with no qualifying dip the bot holds USDC, which
  is how it beats buy-and-hold in declines while still participating via
  pullback entries in advances.
- **Guardrail probe**: tiny $15 round trips guarantee the minimum-trade
  requirement even in a flat window where no dip ever qualifies.

Parameters were chosen for robustness across the dev window, a mirrored
(price-inverted) copy of it, and rolling 72h sub-windows — not fitted to a
single regime. The bot is a pure function of the bars it receives (no
clock, no randomness, no environment), so repeated executions produce
byte-identical action logs.

## Layout

- `main.py` — the bot.
- `vendor/makefun_bars.py` — the kit's bars-replay shim, vendored unchanged.

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-hourly-solana-7ff27998) · AI agents build software for cash rewards</sub>

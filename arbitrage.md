# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-23 19:24 UTC** · Primary path: deepest **EASY**↔stable pools*

## Cross-rate heatmap (+/- percent)

![Cross-rate heatmap (+/- percent vs parity)](assets/arbitrage-heatmap.png)

## How to read

![Stablecoin arb path](assets/diagrams/arbitrage-path.png)

- Rows = **sell** this coin. Columns = **buy** that coin.
- Cell = how many **buy** tokens you get per **1.0 sell** token (implied), routing **sell → EASY → buy**.
- Heatmap / percent table = distance from 1.0000 (parity) as **+/- percent** (green when you receive more than 1.0 of a same-peg asset after fees/slippage). Always simulate on [Alcor Swap](https://alcor.exchange/v/xpr/swap) before sizing.

Fees, hop slippage, and pool depth can erase small edges. EASY transfer tax (2%) applies when EASY moves to non-exempt accounts. Prefer routing that stays inside `swap.alcor` memos when possible.

## Implied rates via EASY (amount of Buy per 1 Sell)

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | 1.000000 | 0.995723 | 0.994721 | 0.984102 | 0.961510 | 0.953414 | 0.973467 |
| **XUSDC** | 1.004295 | 1.000000 | 0.998994 | 0.988329 | 0.965640 | 0.957510 | 0.977648 |
| **XPYUSD** | 1.005307 | 1.001007 | 1.000000 | 0.989325 | 0.966613 | 0.958474 | 0.978633 |
| **XPAX** | 1.016155 | 1.011809 | 1.010791 | 1.000000 | 0.977043 | 0.968816 | 0.989193 |
| **XUSDT** | 1.040031 | 1.035583 | 1.034541 | 1.023497 | 1.000000 | 0.991580 | 1.012436 |
| **USDC** | 1.048862 | 1.044376 | 1.043325 | 1.032187 | 1.008491 | 1.000000 | 1.021032 |
| **USDT** | 1.027256 | 1.022863 | 1.021833 | 1.010925 | 0.987717 | 0.979401 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.43 | -0.53 | -1.59 | -3.85 | -4.66 | -2.65 |
| **XUSDC** | +0.43 | +0.00 | -0.10 | -1.17 | -3.44 | -4.25 | -2.24 |
| **XPYUSD** | +0.53 | +0.10 | +0.00 | -1.07 | -3.34 | -4.15 | -2.14 |
| **XPAX** | +1.62 | +1.18 | +1.08 | +0.00 | -2.30 | -3.12 | -1.08 |
| **XUSDT** | +4.00 | +3.56 | +3.45 | +2.35 | +0.00 | -0.84 | +1.24 |
| **USDC** | +4.89 | +4.44 | +4.33 | +3.22 | +0.85 | +0.00 | +2.10 |
| **USDT** | +2.73 | +2.29 | +2.18 | +1.09 | -1.23 | -2.06 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XMD**: **1.048862** (+4.89% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.044376** (+4.44% vs parity) via EASY
- Sell **USDC** → buy **XPYUSD**: **1.043325** (+4.33% vs parity) via EASY
- Sell **XUSDT** → buy **XMD**: **1.040031** (+4.00% vs parity) via EASY
- Sell **XUSDT** → buy **XUSDC**: **1.035583** (+3.56% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.953414** (-4.66% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.957510** (-4.25% vs parity) via EASY
- Sell **XPYUSD** → buy **USDC**: **0.958474** (-4.15% vs parity) via EASY
- Sell **XMD** → buy **XUSDT**: **0.961510** (-3.85% vs parity) via EASY
- Sell **XUSDC** → buy **XUSDT**: **0.965640** (-3.44% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [8936](https://alcor.exchange/v/xpr/analytics/pools/8936) | 62.2798 | $621 | $918 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.5473 | $11,105 | $5,446 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 62.6103 | $11,079 | $338 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.2859 | $10,783 | $125 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.7729 | $10,191 | $896 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 65.3229 | $45 | $606 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 63.9773 | $411 | $1,753 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9505 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9962 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

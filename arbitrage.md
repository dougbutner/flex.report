# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-08 02:42 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.000150 | 0.994267 | 0.991847 | 0.969735 | 0.964972 | 0.969196 |
| **XUSDC** | 0.999850 | 1.000000 | 0.994119 | 0.991698 | 0.969590 | 0.964828 | 0.969051 |
| **XPYUSD** | 1.005766 | 1.005916 | 1.000000 | 0.997565 | 0.975327 | 0.970536 | 0.974784 |
| **XPAX** | 1.008220 | 1.008371 | 1.002441 | 1.000000 | 0.977707 | 0.972905 | 0.977163 |
| **XUSDT** | 1.031209 | 1.031364 | 1.025298 | 1.022802 | 1.000000 | 0.995088 | 0.999444 |
| **USDC** | 1.036299 | 1.036454 | 1.030359 | 1.027850 | 1.004936 | 1.000000 | 1.004377 |
| **USDT** | 1.031783 | 1.031937 | 1.025868 | 1.023371 | 1.000556 | 0.995642 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.01 | -0.57 | -0.82 | -3.03 | -3.50 | -3.08 |
| **XUSDC** | -0.01 | +0.00 | -0.59 | -0.83 | -3.04 | -3.52 | -3.09 |
| **XPYUSD** | +0.58 | +0.59 | +0.00 | -0.24 | -2.47 | -2.95 | -2.52 |
| **XPAX** | +0.82 | +0.84 | +0.24 | +0.00 | -2.23 | -2.71 | -2.28 |
| **XUSDT** | +3.12 | +3.14 | +2.53 | +2.28 | +0.00 | -0.49 | -0.06 |
| **USDC** | +3.63 | +3.65 | +3.04 | +2.79 | +0.49 | +0.00 | +0.44 |
| **USDT** | +3.18 | +3.19 | +2.59 | +2.34 | +0.06 | -0.44 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XUSDC**: **1.036454** (+3.65% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.036299** (+3.63% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.031937** (+3.19% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.031783** (+3.18% vs parity) via EASY
- Sell **XUSDT** → buy **XUSDC**: **1.031364** (+3.14% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.964828** (-3.52% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.964972** (-3.50% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.969051** (-3.09% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.969196** (-3.08% vs parity) via EASY
- Sell **XUSDC** → buy **XUSDT**: **0.969590** (-3.04% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 60.8249 | $475 | $295 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 60.8158 | $11,855 | $4,523 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 61.1756 | $11,698 | $438 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 61.3249 | $11,631 | $28 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 62.7232 | $11,037 | $1,448 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 63.0328 | $195 | $965 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 62.7581 | $44 | $14 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9745 |
| XUSDC | $1.0000 |
| XPYUSD | $0.9999 |
| XPAX | $0.9973 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

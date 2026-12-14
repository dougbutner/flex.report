# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-14 04:03 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.001473 | 0.963115 | 0.988715 | 0.972228 | 0.973474 | 0.971052 |
| **XUSDC** | 0.998530 | 1.000000 | 0.961699 | 0.987261 | 0.970798 | 0.972042 | 0.969624 |
| **XPYUSD** | 1.038297 | 1.039826 | 1.000000 | 1.026580 | 1.009461 | 1.010755 | 1.008240 |
| **XPAX** | 1.011414 | 1.012903 | 0.974108 | 1.000000 | 0.983325 | 0.984585 | 0.982135 |
| **XUSDT** | 1.028566 | 1.030080 | 0.990627 | 1.016958 | 1.000000 | 1.001281 | 0.998790 |
| **USDC** | 1.027249 | 1.028762 | 0.989360 | 1.015656 | 0.998720 | 1.000000 | 0.997512 |
| **USDT** | 1.029811 | 1.031328 | 0.991827 | 1.018190 | 1.001211 | 1.002494 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.15 | -3.69 | -1.13 | -2.78 | -2.65 | -2.89 |
| **XUSDC** | -0.15 | +0.00 | -3.83 | -1.27 | -2.92 | -2.80 | -3.04 |
| **XPYUSD** | +3.83 | +3.98 | +0.00 | +2.66 | +0.95 | +1.08 | +0.82 |
| **XPAX** | +1.14 | +1.29 | -2.59 | +0.00 | -1.67 | -1.54 | -1.79 |
| **XUSDT** | +2.86 | +3.01 | -0.94 | +1.70 | +0.00 | +0.13 | -0.12 |
| **USDC** | +2.72 | +2.88 | -1.06 | +1.57 | -0.13 | +0.00 | -0.25 |
| **USDT** | +2.98 | +3.13 | -0.82 | +1.82 | +0.12 | +0.25 | +0.00 |

## Standout legs (this snapshot)

- Sell **XPYUSD** → buy **XUSDC**: **1.039826** (+3.98% vs parity) via EASY
- Sell **XPYUSD** → buy **XMD**: **1.038297** (+3.83% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.031328** (+3.13% vs parity) via EASY
- Sell **XUSDT** → buy **XUSDC**: **1.030080** (+3.01% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.029811** (+2.98% vs parity) via EASY
- Sell **XUSDC** → buy **XPYUSD**: **0.961699** (-3.83% vs parity) via EASY
- Sell **XMD** → buy **XPYUSD**: **0.963115** (-3.69% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.969624** (-3.04% vs parity) via EASY
- Sell **XUSDC** → buy **XUSDT**: **0.970798** (-2.92% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.971052** (-2.89% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 62.2919 | $453 | $200 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.2003 | $11,252 | $2,420 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 64.6775 | $10,223 | $546 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.0029 | $10,904 | $58 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.0713 | $10,476 | $768 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 63.9893 | $115 | $163 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 64.1489 | $40 | $9 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9403 |
| XUSDC | $1.0000 |
| XPYUSD | $0.9999 |
| XPAX | $0.9964 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

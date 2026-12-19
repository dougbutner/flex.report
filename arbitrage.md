# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-19 17:24 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.006914 | 0.978848 | 0.985345 | 0.979559 | 0.971695 | 0.969129 |
| **XUSDC** | 0.993134 | 1.000000 | 0.972127 | 0.978579 | 0.972833 | 0.965023 | 0.962475 |
| **XPYUSD** | 1.021609 | 1.028672 | 1.000000 | 1.006637 | 1.000726 | 0.992692 | 0.990071 |
| **XPAX** | 1.014873 | 1.021890 | 0.993407 | 1.000000 | 0.994128 | 0.986147 | 0.983543 |
| **XUSDT** | 1.020868 | 1.027926 | 0.999274 | 1.005907 | 1.000000 | 0.991972 | 0.989353 |
| **USDC** | 1.029129 | 1.036244 | 1.007361 | 1.014047 | 1.008093 | 1.000000 | 0.997359 |
| **USDT** | 1.031854 | 1.038988 | 1.010029 | 1.016732 | 1.010762 | 1.002648 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.69 | -2.12 | -1.47 | -2.04 | -2.83 | -3.09 |
| **XUSDC** | -0.69 | +0.00 | -2.79 | -2.14 | -2.72 | -3.50 | -3.75 |
| **XPYUSD** | +2.16 | +2.87 | +0.00 | +0.66 | +0.07 | -0.73 | -0.99 |
| **XPAX** | +1.49 | +2.19 | -0.66 | +0.00 | -0.59 | -1.39 | -1.65 |
| **XUSDT** | +2.09 | +2.79 | -0.07 | +0.59 | +0.00 | -0.80 | -1.06 |
| **USDC** | +2.91 | +3.62 | +0.74 | +1.40 | +0.81 | +0.00 | -0.26 |
| **USDT** | +3.19 | +3.90 | +1.00 | +1.67 | +1.08 | +0.26 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDT** → buy **XUSDC**: **1.038988** (+3.90% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.036244** (+3.62% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.031854** (+3.19% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.029129** (+2.91% vs parity) via EASY
- Sell **XPYUSD** → buy **XUSDC**: **1.028672** (+2.87% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.962475** (-3.75% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.965023** (-3.50% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.969129** (-3.09% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.971695** (-2.83% vs parity) via EASY
- Sell **XUSDC** → buy **XPYUSD**: **0.972127** (-2.79% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [8936](https://alcor.exchange/v/xpr/analytics/pools/8936) | 62.0577 | $902 | $579 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 61.6316 | $11,498 | $6,879 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.3987 | $10,748 | $34 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 62.9807 | $10,912 | $7 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 63.3527 | $10,773 | $1,902 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 63.8654 | $135 | $158 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 64.0345 | $45 | $1,428 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9625 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9964 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

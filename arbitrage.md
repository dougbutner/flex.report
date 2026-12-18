# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-18 17:57 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.999934 | 0.980787 | 0.985996 | 0.984635 | 0.971424 | 0.993269 |
| **XUSDC** | 1.000066 | 1.000000 | 0.980851 | 0.986061 | 0.984700 | 0.971488 | 0.993335 |
| **XPYUSD** | 1.019590 | 1.019523 | 1.000000 | 1.005311 | 1.003923 | 0.990454 | 1.012727 |
| **XPAX** | 1.014203 | 1.014136 | 0.994717 | 1.000000 | 0.998619 | 0.985221 | 1.007377 |
| **XUSDT** | 1.015605 | 1.015538 | 0.996092 | 1.001383 | 1.000000 | 0.986583 | 1.008770 |
| **USDC** | 1.029417 | 1.029349 | 1.009638 | 1.015001 | 1.013600 | 1.000000 | 1.022488 |
| **USDT** | 1.006776 | 1.006710 | 0.987433 | 0.992677 | 0.991307 | 0.978006 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.01 | -1.92 | -1.40 | -1.54 | -2.86 | -0.67 |
| **XUSDC** | +0.01 | +0.00 | -1.91 | -1.39 | -1.53 | -2.85 | -0.67 |
| **XPYUSD** | +1.96 | +1.95 | +0.00 | +0.53 | +0.39 | -0.95 | +1.27 |
| **XPAX** | +1.42 | +1.41 | -0.53 | +0.00 | -0.14 | -1.48 | +0.74 |
| **XUSDT** | +1.56 | +1.55 | -0.39 | +0.14 | +0.00 | -1.34 | +0.88 |
| **USDC** | +2.94 | +2.93 | +0.96 | +1.50 | +1.36 | +0.00 | +2.25 |
| **USDT** | +0.68 | +0.67 | -1.26 | -0.73 | -0.87 | -2.20 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XMD**: **1.029417** (+2.94% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.029349** (+2.93% vs parity) via EASY
- Sell **USDC** → buy **USDT**: **1.022488** (+2.25% vs parity) via EASY
- Sell **XPYUSD** → buy **XMD**: **1.019590** (+1.96% vs parity) via EASY
- Sell **XPYUSD** → buy **XUSDC**: **1.019523** (+1.95% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.971424** (-2.86% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.971488** (-2.85% vs parity) via EASY
- Sell **USDT** → buy **USDC**: **0.978006** (-2.20% vs parity) via EASY
- Sell **XMD** → buy **XPYUSD**: **0.980787** (-1.92% vs parity) via EASY
- Sell **XUSDC** → buy **XPYUSD**: **0.980851** (-1.91% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 62.1138 | $469 | $226 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.1179 | $11,288 | $3,197 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.3306 | $10,776 | $111 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 62.9960 | $10,903 | $5 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 63.0831 | $10,886 | $853 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 63.9410 | $125 | $347 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 62.5347 | $395 | $1,205 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9721 |
| XUSDC | $1.0000 |
| XPYUSD | $0.9999 |
| XPAX | $0.9961 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

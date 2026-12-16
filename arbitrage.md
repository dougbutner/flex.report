# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-16 06:14 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.999715 | 0.979239 | 1.000646 | 0.973521 | 0.977725 | 0.989268 |
| **XUSDC** | 1.000285 | 1.000000 | 0.979519 | 1.000931 | 0.973799 | 0.978004 | 0.989550 |
| **XPYUSD** | 1.021201 | 1.020910 | 1.000000 | 1.021860 | 0.994161 | 0.998453 | 1.010241 |
| **XPAX** | 0.999355 | 0.999070 | 0.978607 | 1.000000 | 0.972893 | 0.977094 | 0.988630 |
| **XUSDT** | 1.027199 | 1.026906 | 1.005874 | 1.027862 | 1.000000 | 1.004318 | 1.016175 |
| **USDC** | 1.022783 | 1.022491 | 1.001549 | 1.023443 | 0.995701 | 1.000000 | 1.011806 |
| **USDT** | 1.010849 | 1.010560 | 0.989863 | 1.011501 | 0.984082 | 0.988331 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.03 | -2.08 | +0.06 | -2.65 | -2.23 | -1.07 |
| **XUSDC** | +0.03 | +0.00 | -2.05 | +0.09 | -2.62 | -2.20 | -1.04 |
| **XPYUSD** | +2.12 | +2.09 | +0.00 | +2.19 | -0.58 | -0.15 | +1.02 |
| **XPAX** | -0.06 | -0.09 | -2.14 | +0.00 | -2.71 | -2.29 | -1.14 |
| **XUSDT** | +2.72 | +2.69 | +0.59 | +2.79 | +0.00 | +0.43 | +1.62 |
| **USDC** | +2.28 | +2.25 | +0.15 | +2.34 | -0.43 | +0.00 | +1.18 |
| **USDT** | +1.08 | +1.06 | -1.01 | +1.15 | -1.59 | -1.17 | +0.00 |

## Standout legs (this snapshot)

- Sell **XUSDT** → buy **XPAX**: **1.027862** (+2.79% vs parity) via EASY
- Sell **XUSDT** → buy **XMD**: **1.027199** (+2.72% vs parity) via EASY
- Sell **XUSDT** → buy **XUSDC**: **1.026906** (+2.69% vs parity) via EASY
- Sell **USDC** → buy **XPAX**: **1.023443** (+2.34% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.022783** (+2.28% vs parity) via EASY
- Sell **XPAX** → buy **XUSDT**: **0.972893** (-2.71% vs parity) via EASY
- Sell **XMD** → buy **XUSDT**: **0.973521** (-2.65% vs parity) via EASY
- Sell **XUSDC** → buy **XUSDT**: **0.973799** (-2.62% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.977094** (-2.29% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.977725** (-2.23% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 63.0868 | $472 | $215 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 63.1048 | $10,869 | $5,974 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 64.4243 | $10,326 | $57 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.0461 | $10,881 | $336 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.8027 | $10,179 | $2,163 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 64.5241 | $69 | $193 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 63.7712 | $98 | $2,341 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9854 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9960 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

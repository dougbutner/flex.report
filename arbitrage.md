# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-11 06:18 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.999005 | 0.997358 | 1.020745 | 0.981761 | 0.983812 | 0.982978 |
| **XUSDC** | 1.000996 | 1.000000 | 0.998351 | 1.021761 | 0.982738 | 0.984791 | 0.983956 |
| **XPYUSD** | 1.002649 | 1.001651 | 1.000000 | 1.023448 | 0.984361 | 0.986418 | 0.985581 |
| **XPAX** | 0.979677 | 0.978702 | 0.977089 | 1.000000 | 0.961809 | 0.963818 | 0.963001 |
| **XUSDT** | 1.018578 | 1.017565 | 1.015887 | 1.039708 | 1.000000 | 1.002089 | 1.001239 |
| **USDC** | 1.016455 | 1.015444 | 1.013770 | 1.037541 | 0.997916 | 1.000000 | 0.999152 |
| **USDT** | 1.017317 | 1.016305 | 1.014630 | 1.038421 | 0.998762 | 1.000848 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.10 | -0.26 | +2.07 | -1.82 | -1.62 | -1.70 |
| **XUSDC** | +0.10 | +0.00 | -0.16 | +2.18 | -1.73 | -1.52 | -1.60 |
| **XPYUSD** | +0.26 | +0.17 | +0.00 | +2.34 | -1.56 | -1.36 | -1.44 |
| **XPAX** | -2.03 | -2.13 | -2.29 | +0.00 | -3.82 | -3.62 | -3.70 |
| **XUSDT** | +1.86 | +1.76 | +1.59 | +3.97 | +0.00 | +0.21 | +0.12 |
| **USDC** | +1.65 | +1.54 | +1.38 | +3.75 | -0.21 | +0.00 | -0.08 |
| **USDT** | +1.73 | +1.63 | +1.46 | +3.84 | -0.12 | +0.08 | +0.00 |

## Standout legs (this snapshot)

- Sell **XUSDT** → buy **XPAX**: **1.039708** (+3.97% vs parity) via EASY
- Sell **USDT** → buy **XPAX**: **1.038421** (+3.84% vs parity) via EASY
- Sell **USDC** → buy **XPAX**: **1.037541** (+3.75% vs parity) via EASY
- Sell **XPYUSD** → buy **XPAX**: **1.023448** (+2.34% vs parity) via EASY
- Sell **XUSDC** → buy **XPAX**: **1.021761** (+2.18% vs parity) via EASY
- Sell **XPAX** → buy **XUSDT**: **0.961809** (-3.82% vs parity) via EASY
- Sell **XPAX** → buy **USDT**: **0.963001** (-3.70% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.963818** (-3.62% vs parity) via EASY
- Sell **XPAX** → buy **XPYUSD**: **0.977089** (-2.29% vs parity) via EASY
- Sell **XPAX** → buy **XUSDC**: **0.978702** (-2.13% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 62.9727 | $462 | $344 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 63.0354 | $10,898 | $4,665 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.1395 | $10,856 | $874 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 61.6929 | $11,459 | $29 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.1426 | $10,447 | $1,701 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 64.0089 | $112 | $230 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 64.0632 | $40 | $143 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9642 |
| XUSDC | $1.0000 |
| XPYUSD | $0.9999 |
| XPAX | $0.9962 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-16 21:28 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.001083 | 0.970682 | 0.996318 | 0.986676 | 0.983309 | 0.997891 |
| **XUSDC** | 0.998918 | 1.000000 | 0.969633 | 0.995241 | 0.985609 | 0.982245 | 0.996812 |
| **XPYUSD** | 1.030203 | 1.031319 | 1.000000 | 1.026410 | 1.016477 | 1.013008 | 1.028030 |
| **XPAX** | 1.003695 | 1.004782 | 0.974269 | 1.000000 | 0.990322 | 0.986942 | 1.001578 |
| **XUSDT** | 1.013504 | 1.014601 | 0.983790 | 1.009773 | 1.000000 | 0.996587 | 1.011366 |
| **USDC** | 1.016975 | 1.018076 | 0.987159 | 1.013230 | 1.003425 | 1.000000 | 1.014830 |
| **USDT** | 1.002114 | 1.003199 | 0.972734 | 0.998424 | 0.988761 | 0.985387 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.11 | -2.93 | -0.37 | -1.33 | -1.67 | -0.21 |
| **XUSDC** | -0.11 | +0.00 | -3.04 | -0.48 | -1.44 | -1.78 | -0.32 |
| **XPYUSD** | +3.02 | +3.13 | +0.00 | +2.64 | +1.65 | +1.30 | +2.80 |
| **XPAX** | +0.37 | +0.48 | -2.57 | +0.00 | -0.97 | -1.31 | +0.16 |
| **XUSDT** | +1.35 | +1.46 | -1.62 | +0.98 | +0.00 | -0.34 | +1.14 |
| **USDC** | +1.70 | +1.81 | -1.28 | +1.32 | +0.34 | +0.00 | +1.48 |
| **USDT** | +0.21 | +0.32 | -2.73 | -0.16 | -1.12 | -1.46 | +0.00 |

## Standout legs (this snapshot)

- Sell **XPYUSD** → buy **XUSDC**: **1.031319** (+3.13% vs parity) via EASY
- Sell **XPYUSD** → buy **XMD**: **1.030203** (+3.02% vs parity) via EASY
- Sell **XPYUSD** → buy **USDT**: **1.028030** (+2.80% vs parity) via EASY
- Sell **XPYUSD** → buy **XPAX**: **1.026410** (+2.64% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.018076** (+1.81% vs parity) via EASY
- Sell **XUSDC** → buy **XPYUSD**: **0.969633** (-3.04% vs parity) via EASY
- Sell **XMD** → buy **XPYUSD**: **0.970682** (-2.93% vs parity) via EASY
- Sell **USDT** → buy **XPYUSD**: **0.972734** (-2.73% vs parity) via EASY
- Sell **XPAX** → buy **XPYUSD**: **0.974269** (-2.57% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.982245** (-1.78% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 62.7815 | $474 | $330 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.7136 | $11,034 | $8,279 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 64.6777 | $10,224 | $140 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.0135 | $10,896 | $1,186 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 63.6293 | $10,658 | $1,714 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 63.8472 | $138 | $516 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 62.9142 | $275 | $4,275 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9875 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9962 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

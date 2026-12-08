# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-08 23:51 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.001394 | 0.993058 | 1.001180 | 0.989600 | 0.954578 | 0.966014 |
| **XUSDC** | 0.998608 | 1.000000 | 0.991675 | 0.999786 | 0.988222 | 0.953249 | 0.964669 |
| **XPYUSD** | 1.006991 | 1.008395 | 1.000000 | 1.008179 | 0.996518 | 0.961251 | 0.972767 |
| **XPAX** | 0.998821 | 1.000214 | 0.991887 | 1.000000 | 0.988433 | 0.953452 | 0.964875 |
| **XUSDT** | 1.010510 | 1.011919 | 1.003495 | 1.011702 | 1.000000 | 0.964610 | 0.976167 |
| **USDC** | 1.047584 | 1.049044 | 1.040311 | 1.048820 | 1.036688 | 1.000000 | 1.011980 |
| **USDT** | 1.035182 | 1.036625 | 1.027995 | 1.036404 | 1.024415 | 0.988161 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.14 | -0.69 | +0.12 | -1.04 | -4.54 | -3.40 |
| **XUSDC** | -0.14 | +0.00 | -0.83 | -0.02 | -1.18 | -4.68 | -3.53 |
| **XPYUSD** | +0.70 | +0.84 | +0.00 | +0.82 | -0.35 | -3.87 | -2.72 |
| **XPAX** | -0.12 | +0.02 | -0.81 | +0.00 | -1.16 | -4.65 | -3.51 |
| **XUSDT** | +1.05 | +1.19 | +0.35 | +1.17 | +0.00 | -3.54 | -2.38 |
| **USDC** | +4.76 | +4.90 | +4.03 | +4.88 | +3.67 | +0.00 | +1.20 |
| **USDT** | +3.52 | +3.66 | +2.80 | +3.64 | +2.44 | -1.18 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XUSDC**: **1.049044** (+4.90% vs parity) via EASY
- Sell **USDC** → buy **XPAX**: **1.048820** (+4.88% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.047584** (+4.76% vs parity) via EASY
- Sell **USDC** → buy **XPYUSD**: **1.040311** (+4.03% vs parity) via EASY
- Sell **USDC** → buy **XUSDT**: **1.036688** (+3.67% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.953249** (-4.68% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.953452** (-4.65% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.954578** (-4.54% vs parity) via EASY
- Sell **XPYUSD** → buy **USDC**: **0.961251** (-3.87% vs parity) via EASY
- Sell **XUSDT** → buy **USDC**: **0.964610** (-3.54% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 61.4098 | $466 | $75 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 61.3243 | $11,638 | $2,806 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 61.8391 | $11,398 | $546 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 61.3374 | $11,614 | $221 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 62.0552 | $11,323 | $1,244 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 64.3319 | $86 | $258 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 63.5703 | $42 | $42 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9603 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9963 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

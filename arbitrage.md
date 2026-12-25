# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-25 19:08 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.007017 | 0.989669 | 0.985246 | 0.970128 | 0.963857 | 0.961964 |
| **XUSDC** | 0.993032 | 1.000000 | 0.982773 | 0.978381 | 0.963368 | 0.957141 | 0.955261 |
| **XPYUSD** | 1.010439 | 1.017529 | 1.000000 | 0.995530 | 0.980255 | 0.973918 | 0.972005 |
| **XPAX** | 1.014975 | 1.022097 | 1.004490 | 1.000000 | 0.984656 | 0.978291 | 0.976370 |
| **XUSDT** | 1.030792 | 1.038025 | 1.020143 | 1.015583 | 1.000000 | 0.993536 | 0.991585 |
| **USDC** | 1.037499 | 1.044778 | 1.026780 | 1.022191 | 1.006506 | 1.000000 | 0.998036 |
| **USDT** | 1.039540 | 1.046834 | 1.028801 | 1.024202 | 1.008487 | 1.001968 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.70 | -1.03 | -1.48 | -2.99 | -3.61 | -3.80 |
| **XUSDC** | -0.70 | +0.00 | -1.72 | -2.16 | -3.66 | -4.29 | -4.47 |
| **XPYUSD** | +1.04 | +1.75 | +0.00 | -0.45 | -1.97 | -2.61 | -2.80 |
| **XPAX** | +1.50 | +2.21 | +0.45 | +0.00 | -1.53 | -2.17 | -2.36 |
| **XUSDT** | +3.08 | +3.80 | +2.01 | +1.56 | +0.00 | -0.65 | -0.84 |
| **USDC** | +3.75 | +4.48 | +2.68 | +2.22 | +0.65 | +0.00 | -0.20 |
| **USDT** | +3.95 | +4.68 | +2.88 | +2.42 | +0.85 | +0.20 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDT** → buy **XUSDC**: **1.046834** (+4.68% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.044778** (+4.48% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.039540** (+3.95% vs parity) via EASY
- Sell **XUSDT** → buy **XUSDC**: **1.038025** (+3.80% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.037499** (+3.75% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.955261** (-4.47% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.957141** (-4.29% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.961964** (-3.80% vs parity) via EASY
- Sell **XUSDC** → buy **XUSDT**: **0.963368** (-3.66% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.963857** (-3.61% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [8936](https://alcor.exchange/v/xpr/analytics/pools/8936) | 62.4024 | $476 | $96 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 61.9676 | $11,372 | $2,893 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.0538 | $10,892 | $9 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.3369 | $10,753 | $2 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.3239 | $10,373 | $463 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 64.7424 | $1,061 | $323 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 64.8698 | $204 | $1,368 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9556 |
| XUSDC | $1.0000 |
| XPYUSD | $0.9999 |
| XPAX | $0.9954 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

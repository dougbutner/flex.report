# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-29 20:33 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.003061 | 0.946203 | 0.964224 | 0.975376 | 0.916316 | 0.919269 |
| **XUSDC** | 0.996949 | 1.000000 | 0.943316 | 0.961282 | 0.972399 | 0.913520 | 0.916464 |
| **XPYUSD** | 1.056855 | 1.060090 | 1.000000 | 1.019045 | 1.030831 | 0.968414 | 0.971534 |
| **XPAX** | 1.037104 | 1.040278 | 0.981311 | 1.000000 | 1.011565 | 0.950315 | 0.953377 |
| **XUSDT** | 1.025246 | 1.028384 | 0.970091 | 0.988567 | 1.000000 | 0.939450 | 0.942477 |
| **USDC** | 1.091326 | 1.094666 | 1.032617 | 1.052283 | 1.064453 | 1.000000 | 1.003223 |
| **USDT** | 1.087821 | 1.091150 | 1.029300 | 1.048903 | 1.061034 | 0.996788 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.31 | -5.38 | -3.58 | -2.46 | -8.37 | -8.07 |
| **XUSDC** | -0.31 | +0.00 | -5.67 | -3.87 | -2.76 | -8.65 | -8.35 |
| **XPYUSD** | +5.69 | +6.01 | +0.00 | +1.90 | +3.08 | -3.16 | -2.85 |
| **XPAX** | +3.71 | +4.03 | -1.87 | +0.00 | +1.16 | -4.97 | -4.66 |
| **XUSDT** | +2.52 | +2.84 | -2.99 | -1.14 | +0.00 | -6.06 | -5.75 |
| **USDC** | +9.13 | +9.47 | +3.26 | +5.23 | +6.45 | +0.00 | +0.32 |
| **USDT** | +8.78 | +9.12 | +2.93 | +4.89 | +6.10 | -0.32 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XUSDC**: **1.094666** (+9.47% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.091326** (+9.13% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.091150** (+9.12% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.087821** (+8.78% vs parity) via EASY
- Sell **USDC** → buy **XUSDT**: **1.064453** (+6.45% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.913520** (-8.65% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.916316** (-8.37% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.916464** (-8.35% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.919269** (-8.07% vs parity) via EASY
- Sell **XUSDT** → buy **USDC**: **0.939450** (-6.06% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [8936](https://alcor.exchange/v/xpr/analytics/pools/8936) | 61.8431 | $1,118 | $399 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 61.6544 | $11,488 | $3,312 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 65.3592 | $9,951 | $26 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 64.1377 | $10,459 | $67 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 63.4044 | $10,752 | $1,443 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 67.4910 | $868 | $807 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 67.2742 | $233 | $148 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9235 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9988 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

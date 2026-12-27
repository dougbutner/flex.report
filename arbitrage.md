# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-27 18:18 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.009655 | 0.982939 | 0.978095 | 0.965340 | 0.918930 | 0.917811 |
| **XUSDC** | 0.990437 | 1.000000 | 0.973539 | 0.968742 | 0.956109 | 0.910142 | 0.909034 |
| **XPYUSD** | 1.017357 | 1.027180 | 1.000000 | 0.995072 | 0.982096 | 0.934880 | 0.933742 |
| **XPAX** | 1.022395 | 1.032266 | 1.004952 | 1.000000 | 0.986959 | 0.939510 | 0.938365 |
| **XUSDT** | 1.035905 | 1.045906 | 1.018231 | 1.013213 | 1.000000 | 0.951924 | 0.950764 |
| **USDC** | 1.088222 | 1.098729 | 1.069656 | 1.064385 | 1.050504 | 1.000000 | 0.998782 |
| **USDT** | 1.089549 | 1.100069 | 1.070960 | 1.065683 | 1.051785 | 1.001219 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.97 | -1.71 | -2.19 | -3.47 | -8.11 | -8.22 |
| **XUSDC** | -0.96 | +0.00 | -2.65 | -3.13 | -4.39 | -8.99 | -9.10 |
| **XPYUSD** | +1.74 | +2.72 | +0.00 | -0.49 | -1.79 | -6.51 | -6.63 |
| **XPAX** | +2.24 | +3.23 | +0.50 | +0.00 | -1.30 | -6.05 | -6.16 |
| **XUSDT** | +3.59 | +4.59 | +1.82 | +1.32 | +0.00 | -4.81 | -4.92 |
| **USDC** | +8.82 | +9.87 | +6.97 | +6.44 | +5.05 | +0.00 | -0.12 |
| **USDT** | +8.95 | +10.01 | +7.10 | +6.57 | +5.18 | +0.12 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDT** → buy **XUSDC**: **1.100069** (+10.01% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.098729** (+9.87% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.089549** (+8.95% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.088222** (+8.82% vs parity) via EASY
- Sell **USDT** → buy **XPYUSD**: **1.070960** (+7.10% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.909034** (-9.10% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.910142** (-8.99% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.917811** (-8.22% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.918930** (-8.11% vs parity) via EASY
- Sell **XPYUSD** → buy **USDT**: **0.933742** (-6.63% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [8936](https://alcor.exchange/v/xpr/analytics/pools/8936) | 61.9502 | $1,013 | $597 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 61.3578 | $11,617 | $4,769 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.0255 | $10,903 | $250 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.3376 | $10,803 | $12 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.1745 | $10,434 | $1,276 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 67.4156 | $624 | $544 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 67.4978 | $91 | $123 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9408 |
| XUSDC | $1.0000 |
| XPYUSD | $0.9999 |
| XPAX | $1.0000 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

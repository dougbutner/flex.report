# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-21 21:23 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.009520 | 0.981165 | 0.988854 | 0.970168 | 0.951307 | 0.949849 |
| **XUSDC** | 0.990570 | 1.000000 | 0.971912 | 0.979530 | 0.961020 | 0.942337 | 0.940892 |
| **XPYUSD** | 1.019197 | 1.028899 | 1.000000 | 1.007837 | 0.988792 | 0.969569 | 0.968083 |
| **XPAX** | 1.011271 | 1.020898 | 0.992224 | 1.000000 | 0.981103 | 0.962030 | 0.960555 |
| **XUSDT** | 1.030749 | 1.040561 | 1.011335 | 1.019261 | 1.000000 | 0.980559 | 0.979056 |
| **USDC** | 1.051185 | 1.061192 | 1.031386 | 1.039469 | 1.019827 | 1.000000 | 0.998468 |
| **USDT** | 1.052799 | 1.062821 | 1.032969 | 1.041064 | 1.021392 | 1.001535 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.95 | -1.88 | -1.11 | -2.98 | -4.87 | -5.02 |
| **XUSDC** | -0.94 | +0.00 | -2.81 | -2.05 | -3.90 | -5.77 | -5.91 |
| **XPYUSD** | +1.92 | +2.89 | +0.00 | +0.78 | -1.12 | -3.04 | -3.19 |
| **XPAX** | +1.13 | +2.09 | -0.78 | +0.00 | -1.89 | -3.80 | -3.94 |
| **XUSDT** | +3.07 | +4.06 | +1.13 | +1.93 | +0.00 | -1.94 | -2.09 |
| **USDC** | +5.12 | +6.12 | +3.14 | +3.95 | +1.98 | +0.00 | -0.15 |
| **USDT** | +5.28 | +6.28 | +3.30 | +4.11 | +2.14 | +0.15 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDT** → buy **XUSDC**: **1.062821** (+6.28% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.061192** (+6.12% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.052799** (+5.28% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.051185** (+5.12% vs parity) via EASY
- Sell **USDT** → buy **XPAX**: **1.041064** (+4.11% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.940892** (-5.91% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.942337** (-5.77% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.949849** (-5.02% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.951307** (-4.87% vs parity) via EASY
- Sell **XPAX** → buy **USDT**: **0.960555** (-3.94% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [8936](https://alcor.exchange/v/xpr/analytics/pools/8936) | 62.2915 | $600 | $190 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 61.7041 | $11,467 | $4,433 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.4873 | $10,711 | $151 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 62.9936 | $10,906 | $4 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.2069 | $10,421 | $1,970 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 65.4799 | $2 | $172 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 65.5804 | $92 | $106 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9375 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9963 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-30 19:59 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.998392 | 0.948669 | 0.964355 | 0.955329 | 0.924820 | 0.924354 |
| **XUSDC** | 1.001610 | 1.000000 | 0.950197 | 0.965908 | 0.956867 | 0.926309 | 0.925842 |
| **XPYUSD** | 1.054108 | 1.052413 | 1.000000 | 1.016535 | 1.007020 | 0.974860 | 0.974369 |
| **XPAX** | 1.036962 | 1.035295 | 0.983734 | 1.000000 | 0.990640 | 0.959003 | 0.958520 |
| **XUSDT** | 1.046760 | 1.045077 | 0.993029 | 1.009448 | 1.000000 | 0.968064 | 0.967576 |
| **USDC** | 1.081292 | 1.079554 | 1.025789 | 1.042750 | 1.032990 | 1.000000 | 0.999496 |
| **USDT** | 1.081837 | 1.080098 | 1.026306 | 1.043275 | 1.033510 | 1.000504 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.16 | -5.13 | -3.56 | -4.47 | -7.52 | -7.56 |
| **XUSDC** | +0.16 | +0.00 | -4.98 | -3.41 | -4.31 | -7.37 | -7.42 |
| **XPYUSD** | +5.41 | +5.24 | +0.00 | +1.65 | +0.70 | -2.51 | -2.56 |
| **XPAX** | +3.70 | +3.53 | -1.63 | +0.00 | -0.94 | -4.10 | -4.15 |
| **XUSDT** | +4.68 | +4.51 | -0.70 | +0.94 | +0.00 | -3.19 | -3.24 |
| **USDC** | +8.13 | +7.96 | +2.58 | +4.27 | +3.30 | +0.00 | -0.05 |
| **USDT** | +8.18 | +8.01 | +2.63 | +4.33 | +3.35 | +0.05 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDT** → buy **XMD**: **1.081837** (+8.18% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.081292** (+8.13% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.080098** (+8.01% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.079554** (+7.96% vs parity) via EASY
- Sell **XPYUSD** → buy **XMD**: **1.054108** (+5.41% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.924354** (-7.56% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.924820** (-7.52% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.925842** (-7.42% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.926309** (-7.37% vs parity) via EASY
- Sell **XMD** → buy **XPYUSD**: **0.948669** (-5.13% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [8936](https://alcor.exchange/v/xpr/analytics/pools/8936) | 61.8523 | $1,114 | $11 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 61.9519 | $11,359 | $4,327 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 65.1990 | $10,015 | $204 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 64.1385 | $10,465 | $1 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.7445 | $10,202 | $3,061 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 66.8804 | $1,200 | $825 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 66.9141 | $303 | $192 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9291 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9993 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

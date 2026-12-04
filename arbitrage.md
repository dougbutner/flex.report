# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-04 16:38 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.000461 | 0.995352 | 0.984971 | 0.981259 | 0.991697 | 0.987466 |
| **XUSDC** | 0.999539 | 1.000000 | 0.994893 | 0.984517 | 0.980806 | 0.991240 | 0.987010 |
| **XPYUSD** | 1.004670 | 1.005134 | 1.000000 | 0.989571 | 0.985841 | 0.996329 | 0.992077 |
| **XPAX** | 1.015258 | 1.015726 | 1.010539 | 1.000000 | 0.996231 | 1.006829 | 1.002533 |
| **XUSDT** | 1.019099 | 1.019570 | 1.014362 | 1.003784 | 1.000000 | 1.010638 | 1.006326 |
| **USDC** | 1.008372 | 1.008838 | 1.003685 | 0.993218 | 0.989474 | 1.000000 | 0.995733 |
| **USDT** | 1.012693 | 1.013161 | 1.007986 | 0.997474 | 0.993714 | 1.004285 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.05 | -0.46 | -1.50 | -1.87 | -0.83 | -1.25 |
| **XUSDC** | -0.05 | +0.00 | -0.51 | -1.55 | -1.92 | -0.88 | -1.30 |
| **XPYUSD** | +0.47 | +0.51 | +0.00 | -1.04 | -1.42 | -0.37 | -0.79 |
| **XPAX** | +1.53 | +1.57 | +1.05 | +0.00 | -0.38 | +0.68 | +0.25 |
| **XUSDT** | +1.91 | +1.96 | +1.44 | +0.38 | +0.00 | +1.06 | +0.63 |
| **USDC** | +0.84 | +0.88 | +0.37 | -0.68 | -1.05 | +0.00 | -0.43 |
| **USDT** | +1.27 | +1.32 | +0.80 | -0.25 | -0.63 | +0.43 | +0.00 |

## Standout legs (this snapshot)

- Sell **XUSDT** → buy **XUSDC**: **1.019570** (+1.96% vs parity) via EASY
- Sell **XUSDT** → buy **XMD**: **1.019099** (+1.91% vs parity) via EASY
- Sell **XPAX** → buy **XUSDC**: **1.015726** (+1.57% vs parity) via EASY
- Sell **XPAX** → buy **XMD**: **1.015258** (+1.53% vs parity) via EASY
- Sell **XUSDT** → buy **XPYUSD**: **1.014362** (+1.44% vs parity) via EASY
- Sell **XUSDC** → buy **XUSDT**: **0.980806** (-1.92% vs parity) via EASY
- Sell **XMD** → buy **XUSDT**: **0.981259** (-1.87% vs parity) via EASY
- Sell **XUSDC** → buy **XPAX**: **0.984517** (-1.55% vs parity) via EASY
- Sell **XMD** → buy **XPAX**: **0.984971** (-1.50% vs parity) via EASY
- Sell **XPYUSD** → buy **XUSDT**: **0.985841** (-1.42% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 58.9914 | $481 | $365 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 58.9642 | $12,695 | $15,399 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 59.2669 | $12,557 | $881 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 59.8915 | $12,266 | $96 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 60.1181 | $12,170 | $4,876 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 59.4853 | $1,254 | $2,334 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 59.7402 | $91 | $338 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9722 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9971 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

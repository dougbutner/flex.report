# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-17 18:09 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.998948 | 0.987769 | 0.993562 | 0.986338 | 0.994457 | 0.989133 |
| **XUSDC** | 1.001053 | 1.000000 | 0.988809 | 0.994608 | 0.987377 | 0.995504 | 0.990174 |
| **XPYUSD** | 1.012383 | 1.011318 | 1.000000 | 1.005865 | 0.998552 | 1.006771 | 1.001381 |
| **XPAX** | 1.006480 | 1.005421 | 0.994169 | 1.000000 | 0.992729 | 1.000901 | 0.995542 |
| **XUSDT** | 1.013851 | 1.012785 | 1.001450 | 1.007324 | 1.000000 | 1.008231 | 1.002833 |
| **USDC** | 1.005574 | 1.004516 | 0.993274 | 0.999100 | 0.991836 | 1.000000 | 0.994646 |
| **USDT** | 1.010987 | 1.009923 | 0.998621 | 1.004478 | 0.997175 | 1.005383 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.11 | -1.22 | -0.64 | -1.37 | -0.55 | -1.09 |
| **XUSDC** | +0.11 | +0.00 | -1.12 | -0.54 | -1.26 | -0.45 | -0.98 |
| **XPYUSD** | +1.24 | +1.13 | +0.00 | +0.59 | -0.14 | +0.68 | +0.14 |
| **XPAX** | +0.65 | +0.54 | -0.58 | +0.00 | -0.73 | +0.09 | -0.45 |
| **XUSDT** | +1.39 | +1.28 | +0.15 | +0.73 | +0.00 | +0.82 | +0.28 |
| **USDC** | +0.56 | +0.45 | -0.67 | -0.09 | -0.82 | +0.00 | -0.54 |
| **USDT** | +1.10 | +0.99 | -0.14 | +0.45 | -0.28 | +0.54 | +0.00 |

## Standout legs (this snapshot)

- Sell **XUSDT** → buy **XMD**: **1.013851** (+1.39% vs parity) via EASY
- Sell **XUSDT** → buy **XUSDC**: **1.012785** (+1.28% vs parity) via EASY
- Sell **XPYUSD** → buy **XMD**: **1.012383** (+1.24% vs parity) via EASY
- Sell **XPYUSD** → buy **XUSDC**: **1.011318** (+1.13% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.010987** (+1.10% vs parity) via EASY
- Sell **XMD** → buy **XUSDT**: **0.986338** (-1.37% vs parity) via EASY
- Sell **XUSDC** → buy **XUSDT**: **0.987377** (-1.26% vs parity) via EASY
- Sell **XMD** → buy **XPYUSD**: **0.987769** (-1.22% vs parity) via EASY
- Sell **XUSDC** → buy **XPYUSD**: **0.988809** (-1.12% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.989133** (-1.09% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 62.5949 | $479 | $462 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.6608 | $11,062 | $9,533 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.3700 | $10,760 | $845 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.0005 | $10,901 | $691 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 63.4619 | $10,726 | $1,586 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 62.9438 | $253 | $658 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 63.2826 | $198 | $3,514 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9953 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9961 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

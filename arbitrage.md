# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-28 23:07 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.993874 | 0.942184 | 0.963478 | 0.953822 | 0.902062 | 0.902620 |
| **XUSDC** | 1.006163 | 1.000000 | 0.947991 | 0.969417 | 0.959700 | 0.907621 | 0.908183 |
| **XPYUSD** | 1.061363 | 1.054862 | 1.000000 | 1.022601 | 1.012352 | 0.957415 | 0.958008 |
| **XPAX** | 1.037906 | 1.031548 | 0.977899 | 1.000000 | 0.989977 | 0.936255 | 0.936835 |
| **XUSDT** | 1.048414 | 1.041992 | 0.987799 | 1.010124 | 1.000000 | 0.945734 | 0.946320 |
| **USDC** | 1.108572 | 1.101781 | 1.044479 | 1.068085 | 1.057380 | 1.000000 | 1.000619 |
| **USDT** | 1.107886 | 1.101099 | 1.043832 | 1.067424 | 1.056725 | 0.999381 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.61 | -5.78 | -3.65 | -4.62 | -9.79 | -9.74 |
| **XUSDC** | +0.62 | +0.00 | -5.20 | -3.06 | -4.03 | -9.24 | -9.18 |
| **XPYUSD** | +6.14 | +5.49 | +0.00 | +2.26 | +1.24 | -4.26 | -4.20 |
| **XPAX** | +3.79 | +3.15 | -2.21 | +0.00 | -1.00 | -6.37 | -6.32 |
| **XUSDT** | +4.84 | +4.20 | -1.22 | +1.01 | +0.00 | -5.43 | -5.37 |
| **USDC** | +10.86 | +10.18 | +4.45 | +6.81 | +5.74 | +0.00 | +0.06 |
| **USDT** | +10.79 | +10.11 | +4.38 | +6.74 | +5.67 | -0.06 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XMD**: **1.108572** (+10.86% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.107886** (+10.79% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.101781** (+10.18% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.101099** (+10.11% vs parity) via EASY
- Sell **USDC** → buy **XPAX**: **1.068085** (+6.81% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.902062** (-9.79% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.902620** (-9.74% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.907621** (-9.24% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.908183** (-9.18% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.936255** (-6.37% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [8936](https://alcor.exchange/v/xpr/analytics/pools/8936) | 61.6394 | $1,417 | $1,491 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.0193 | $11,331 | $6,757 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 65.4218 | $9,926 | $1,939 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.9759 | $10,531 | $280 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.6236 | $10,251 | $1,372 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 68.3317 | $566 | $552 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 68.2894 | $90 | $7 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9611 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9993 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

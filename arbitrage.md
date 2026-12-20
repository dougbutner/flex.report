# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-20 17:34 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.000334 | 0.982291 | 0.989016 | 0.981627 | 0.958894 | 0.972103 |
| **XUSDC** | 0.999666 | 1.000000 | 0.981963 | 0.988686 | 0.981299 | 0.958574 | 0.971778 |
| **XPYUSD** | 1.018029 | 1.018369 | 1.000000 | 1.006847 | 0.999324 | 0.976182 | 0.989628 |
| **XPAX** | 1.011106 | 1.011444 | 0.993200 | 1.000000 | 0.992528 | 0.969543 | 0.982899 |
| **XUSDT** | 1.018717 | 1.019058 | 1.000676 | 1.007528 | 1.000000 | 0.976842 | 0.990298 |
| **USDC** | 1.042868 | 1.043216 | 1.024399 | 1.031413 | 1.023707 | 1.000000 | 1.013775 |
| **USDT** | 1.028698 | 1.029042 | 1.010480 | 1.017399 | 1.009797 | 0.986412 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.03 | -1.77 | -1.10 | -1.84 | -4.11 | -2.79 |
| **XUSDC** | -0.03 | +0.00 | -1.80 | -1.13 | -1.87 | -4.14 | -2.82 |
| **XPYUSD** | +1.80 | +1.84 | +0.00 | +0.68 | -0.07 | -2.38 | -1.04 |
| **XPAX** | +1.11 | +1.14 | -0.68 | +0.00 | -0.75 | -3.05 | -1.71 |
| **XUSDT** | +1.87 | +1.91 | +0.07 | +0.75 | +0.00 | -2.32 | -0.97 |
| **USDC** | +4.29 | +4.32 | +2.44 | +3.14 | +2.37 | +0.00 | +1.38 |
| **USDT** | +2.87 | +2.90 | +1.05 | +1.74 | +0.98 | -1.36 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XUSDC**: **1.043216** (+4.32% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.042868** (+4.29% vs parity) via EASY
- Sell **USDC** → buy **XPAX**: **1.031413** (+3.14% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.029042** (+2.90% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.028698** (+2.87% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.958574** (-4.14% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.958894** (-4.11% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.969543** (-3.05% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.971778** (-2.82% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.972103** (-2.79% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 62.3004 | $472 | $201 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.2796 | $11,220 | $8,563 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.4236 | $10,738 | $834 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 62.9923 | $10,909 | $36 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 63.4665 | $10,726 | $3,131 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 64.9711 | $33 | $179 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 64.0883 | $41 | $220 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9639 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9965 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

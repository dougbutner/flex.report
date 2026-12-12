# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-12 06:16 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.000681 | 0.991958 | 1.003084 | 0.982812 | 0.969346 | 0.969193 |
| **XUSDC** | 0.999319 | 1.000000 | 0.991282 | 1.002402 | 0.982143 | 0.968686 | 0.968533 |
| **XPYUSD** | 1.008108 | 1.008794 | 1.000000 | 1.011217 | 0.990780 | 0.977205 | 0.977051 |
| **XPAX** | 0.996925 | 0.997604 | 0.988907 | 1.000000 | 0.979790 | 0.966365 | 0.966213 |
| **XUSDT** | 1.017489 | 1.018182 | 1.009306 | 1.020627 | 1.000000 | 0.986298 | 0.986143 |
| **USDC** | 1.031624 | 1.032326 | 1.023327 | 1.034806 | 1.013892 | 1.000000 | 0.999842 |
| **USDT** | 1.031786 | 1.032489 | 1.023488 | 1.034969 | 1.014052 | 1.000158 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.07 | -0.80 | +0.31 | -1.72 | -3.07 | -3.08 |
| **XUSDC** | -0.07 | +0.00 | -0.87 | +0.24 | -1.79 | -3.13 | -3.15 |
| **XPYUSD** | +0.81 | +0.88 | +0.00 | +1.12 | -0.92 | -2.28 | -2.29 |
| **XPAX** | -0.31 | -0.24 | -1.11 | +0.00 | -2.02 | -3.36 | -3.38 |
| **XUSDT** | +1.75 | +1.82 | +0.93 | +2.06 | +0.00 | -1.37 | -1.39 |
| **USDC** | +3.16 | +3.23 | +2.33 | +3.48 | +1.39 | +0.00 | -0.02 |
| **USDT** | +3.18 | +3.25 | +2.35 | +3.50 | +1.41 | +0.02 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDT** → buy **XPAX**: **1.034969** (+3.50% vs parity) via EASY
- Sell **USDC** → buy **XPAX**: **1.034806** (+3.48% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.032489** (+3.25% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.032326** (+3.23% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.031786** (+3.18% vs parity) via EASY
- Sell **XPAX** → buy **USDT**: **0.966213** (-3.38% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.966365** (-3.36% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.968533** (-3.15% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.968686** (-3.13% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.969193** (-3.08% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 62.7317 | $459 | $199 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.6890 | $11,044 | $3,898 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.2403 | $10,814 | $476 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 62.5388 | $11,099 | $368 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 63.8288 | $10,576 | $2,053 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 64.7155 | $54 | $273 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 64.7257 | $40 | $22 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9558 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9964 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-31 20:20 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.999286 | 0.968280 | 0.968938 | 0.975878 | 0.958483 | 0.957948 |
| **XUSDC** | 1.000714 | 1.000000 | 0.968972 | 0.969630 | 0.976575 | 0.959167 | 0.958632 |
| **XPYUSD** | 1.032759 | 1.032022 | 1.000000 | 1.000680 | 1.007847 | 0.989881 | 0.989329 |
| **XPAX** | 1.032057 | 1.031321 | 0.999321 | 1.000000 | 1.007162 | 0.989209 | 0.988657 |
| **XUSDT** | 1.024718 | 1.023987 | 0.992214 | 0.992889 | 1.000000 | 0.982175 | 0.981627 |
| **USDC** | 1.043316 | 1.042571 | 1.010222 | 1.010909 | 1.018149 | 1.000000 | 0.999442 |
| **USDT** | 1.043898 | 1.043153 | 1.010786 | 1.011473 | 1.018717 | 1.000558 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.07 | -3.17 | -3.11 | -2.41 | -4.15 | -4.21 |
| **XUSDC** | +0.07 | +0.00 | -3.10 | -3.04 | -2.34 | -4.08 | -4.14 |
| **XPYUSD** | +3.28 | +3.20 | +0.00 | +0.07 | +0.78 | -1.01 | -1.07 |
| **XPAX** | +3.21 | +3.13 | -0.07 | +0.00 | +0.72 | -1.08 | -1.13 |
| **XUSDT** | +2.47 | +2.40 | -0.78 | -0.71 | +0.00 | -1.78 | -1.84 |
| **USDC** | +4.33 | +4.26 | +1.02 | +1.09 | +1.81 | +0.00 | -0.06 |
| **USDT** | +4.39 | +4.32 | +1.08 | +1.15 | +1.87 | +0.06 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDT** → buy **XMD**: **1.043898** (+4.39% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.043316** (+4.33% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.043153** (+4.32% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.042571** (+4.26% vs parity) via EASY
- Sell **XPYUSD** → buy **XMD**: **1.032759** (+3.28% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.957948** (-4.21% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.958483** (-4.15% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.958632** (-4.14% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.959167** (-4.08% vs parity) via EASY
- Sell **XMD** → buy **XPYUSD**: **0.968280** (-3.17% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 62.8685 | $476 | $109 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.9134 | $10,950 | $7,119 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 64.9280 | $10,123 | $1,224 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 64.8839 | $10,169 | $221 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.4225 | $10,333 | $2,549 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 65.5917 | $1,820 | $1,583 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 65.6283 | $558 | $270 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9822 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $1.0000 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

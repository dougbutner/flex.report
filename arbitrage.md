# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-24 19:20 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.000155 | 1.000999 | 0.996263 | 0.981765 | 0.978071 | 0.999438 |
| **XUSDC** | 0.999845 | 1.000000 | 1.000844 | 0.996108 | 0.981613 | 0.977919 | 0.999283 |
| **XPYUSD** | 0.999002 | 0.999157 | 1.000000 | 0.995268 | 0.980785 | 0.977094 | 0.998440 |
| **XPAX** | 1.003751 | 1.003907 | 1.004754 | 1.000000 | 0.985448 | 0.981740 | 1.003187 |
| **XUSDT** | 1.018573 | 1.018731 | 1.019591 | 1.014767 | 1.000000 | 0.996237 | 1.018001 |
| **USDC** | 1.022421 | 1.022580 | 1.023443 | 1.018600 | 1.003778 | 1.000000 | 1.021846 |
| **USDT** | 1.000563 | 1.000718 | 1.001563 | 0.996823 | 0.982318 | 0.978621 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.02 | +0.10 | -0.37 | -1.82 | -2.19 | -0.06 |
| **XUSDC** | -0.02 | +0.00 | +0.08 | -0.39 | -1.84 | -2.21 | -0.07 |
| **XPYUSD** | -0.10 | -0.08 | +0.00 | -0.47 | -1.92 | -2.29 | -0.16 |
| **XPAX** | +0.38 | +0.39 | +0.48 | +0.00 | -1.46 | -1.83 | +0.32 |
| **XUSDT** | +1.86 | +1.87 | +1.96 | +1.48 | +0.00 | -0.38 | +1.80 |
| **USDC** | +2.24 | +2.26 | +2.34 | +1.86 | +0.38 | +0.00 | +2.18 |
| **USDT** | +0.06 | +0.07 | +0.16 | -0.32 | -1.77 | -2.14 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XPYUSD**: **1.023443** (+2.34% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.022580** (+2.26% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.022421** (+2.24% vs parity) via EASY
- Sell **USDC** → buy **USDT**: **1.021846** (+2.18% vs parity) via EASY
- Sell **XUSDT** → buy **XPYUSD**: **1.019591** (+1.96% vs parity) via EASY
- Sell **XPYUSD** → buy **USDC**: **0.977094** (-2.29% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.977919** (-2.21% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.978071** (-2.19% vs parity) via EASY
- Sell **USDT** → buy **USDC**: **0.978621** (-2.14% vs parity) via EASY
- Sell **XPYUSD** → buy **XUSDT**: **0.980785** (-1.92% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 63.1016 | $470 | $132 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 63.0918 | $10,875 | $5,359 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.0386 | $10,888 | $389 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.3383 | $10,740 | $28 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.2736 | $10,391 | $2,366 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 64.5164 | $1,102 | $1,482 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 63.1371 | $616 | $1,044 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9655 |
| XUSDC | $1.0000 |
| XPYUSD | $0.9997 |
| XPAX | $0.9942 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

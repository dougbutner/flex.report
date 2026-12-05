# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-05 21:03 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.000065 | 0.997833 | 1.000431 | 0.963643 | 0.956852 | 0.967948 |
| **XUSDC** | 0.999935 | 1.000000 | 0.997769 | 1.000366 | 0.963580 | 0.956789 | 0.967885 |
| **XPYUSD** | 1.002171 | 1.002236 | 1.000000 | 1.002603 | 0.965735 | 0.958929 | 0.970050 |
| **XPAX** | 0.999569 | 0.999634 | 0.997404 | 1.000000 | 0.963228 | 0.956439 | 0.967531 |
| **XUSDT** | 1.037729 | 1.037796 | 1.035481 | 1.038176 | 1.000000 | 0.992952 | 1.004468 |
| **USDC** | 1.045094 | 1.045162 | 1.042830 | 1.045544 | 1.007098 | 1.000000 | 1.011597 |
| **USDT** | 1.033113 | 1.033180 | 1.030875 | 1.033558 | 0.995552 | 0.988536 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.01 | -0.22 | +0.04 | -3.64 | -4.31 | -3.21 |
| **XUSDC** | -0.01 | +0.00 | -0.22 | +0.04 | -3.64 | -4.32 | -3.21 |
| **XPYUSD** | +0.22 | +0.22 | +0.00 | +0.26 | -3.43 | -4.11 | -3.00 |
| **XPAX** | -0.04 | -0.04 | -0.26 | +0.00 | -3.68 | -4.36 | -3.25 |
| **XUSDT** | +3.77 | +3.78 | +3.55 | +3.82 | +0.00 | -0.70 | +0.45 |
| **USDC** | +4.51 | +4.52 | +4.28 | +4.55 | +0.71 | +0.00 | +1.16 |
| **USDT** | +3.31 | +3.32 | +3.09 | +3.36 | -0.44 | -1.15 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XPAX**: **1.045544** (+4.55% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.045162** (+4.52% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.045094** (+4.51% vs parity) via EASY
- Sell **USDC** → buy **XPYUSD**: **1.042830** (+4.28% vs parity) via EASY
- Sell **XUSDT** → buy **XPAX**: **1.038176** (+3.82% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.956439** (-4.36% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.956789** (-4.32% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.956852** (-4.31% vs parity) via EASY
- Sell **XPYUSD** → buy **USDC**: **0.958929** (-4.11% vs parity) via EASY
- Sell **XPAX** → buy **XUSDT**: **0.963228** (-3.68% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 61.5312 | $469 | $774 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 61.5272 | $11,543 | $13,679 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 61.6648 | $11,485 | $2,388 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 61.5047 | $11,554 | $1,636 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 63.8527 | $10,565 | $8,551 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 64.3059 | $88 | $1,903 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 63.5687 | $40 | $76 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9689 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9974 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

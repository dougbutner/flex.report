# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-06 21:01 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.999864 | 0.990333 | 0.997414 | 0.990755 | 0.933958 | 0.951397 |
| **XUSDC** | 1.000136 | 1.000000 | 0.990467 | 0.997550 | 0.990889 | 0.934085 | 0.951526 |
| **XPYUSD** | 1.009761 | 1.009624 | 1.000000 | 1.007150 | 1.000426 | 0.943075 | 0.960683 |
| **XPAX** | 1.002592 | 1.002456 | 0.992900 | 1.000000 | 0.993323 | 0.936379 | 0.953863 |
| **XUSDT** | 1.009331 | 1.009194 | 0.999574 | 1.006722 | 1.000000 | 0.942673 | 0.960274 |
| **USDC** | 1.070712 | 1.070567 | 1.060361 | 1.067944 | 1.060813 | 1.000000 | 1.018672 |
| **USDT** | 1.051086 | 1.050944 | 1.040926 | 1.048369 | 1.041369 | 0.981671 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.01 | -0.97 | -0.26 | -0.92 | -6.60 | -4.86 |
| **XUSDC** | +0.01 | +0.00 | -0.95 | -0.25 | -0.91 | -6.59 | -4.85 |
| **XPYUSD** | +0.98 | +0.96 | +0.00 | +0.72 | +0.04 | -5.69 | -3.93 |
| **XPAX** | +0.26 | +0.25 | -0.71 | +0.00 | -0.67 | -6.36 | -4.61 |
| **XUSDT** | +0.93 | +0.92 | -0.04 | +0.67 | +0.00 | -5.73 | -3.97 |
| **USDC** | +7.07 | +7.06 | +6.04 | +6.79 | +6.08 | +0.00 | +1.87 |
| **USDT** | +5.11 | +5.09 | +4.09 | +4.84 | +4.14 | -1.83 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XMD**: **1.070712** (+7.07% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.070567** (+7.06% vs parity) via EASY
- Sell **USDC** → buy **XPAX**: **1.067944** (+6.79% vs parity) via EASY
- Sell **USDC** → buy **XUSDT**: **1.060813** (+6.08% vs parity) via EASY
- Sell **USDC** → buy **XPYUSD**: **1.060361** (+6.04% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.933958** (-6.60% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.934085** (-6.59% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.936379** (-6.36% vs parity) via EASY
- Sell **XUSDT** → buy **USDC**: **0.942673** (-5.73% vs parity) via EASY
- Sell **XPYUSD** → buy **USDC**: **0.943075** (-5.69% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 61.1806 | $463 | $230 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 61.1889 | $11,691 | $5,581 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 61.7778 | $11,435 | $343 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 61.3392 | $11,572 | $691 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 61.7515 | $11,453 | $2,018 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 65.5068 | $3 | $1,016 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 64.3061 | $40 | $2 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9531 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9928 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

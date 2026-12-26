# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-26 17:53 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.989524 | 0.986969 | 0.978742 | 0.967817 | 0.943919 | 0.949713 |
| **XUSDC** | 1.010586 | 1.000000 | 0.997417 | 0.989103 | 0.978063 | 0.953912 | 0.959767 |
| **XPYUSD** | 1.013203 | 1.002589 | 1.000000 | 0.991664 | 0.980595 | 0.956382 | 0.962252 |
| **XPAX** | 1.021720 | 1.011017 | 1.008406 | 1.000000 | 0.988838 | 0.964421 | 0.970340 |
| **XUSDT** | 1.033253 | 1.022429 | 1.019789 | 1.011288 | 1.000000 | 0.975307 | 0.981294 |
| **USDC** | 1.059413 | 1.048315 | 1.045608 | 1.036892 | 1.025318 | 1.000000 | 1.006138 |
| **USDT** | 1.052950 | 1.041920 | 1.039229 | 1.030566 | 1.019063 | 0.993900 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -1.05 | -1.30 | -2.13 | -3.22 | -5.61 | -5.03 |
| **XUSDC** | +1.06 | +0.00 | -0.26 | -1.09 | -2.19 | -4.61 | -4.02 |
| **XPYUSD** | +1.32 | +0.26 | +0.00 | -0.83 | -1.94 | -4.36 | -3.77 |
| **XPAX** | +2.17 | +1.10 | +0.84 | +0.00 | -1.12 | -3.56 | -2.97 |
| **XUSDT** | +3.33 | +2.24 | +1.98 | +1.13 | +0.00 | -2.47 | -1.87 |
| **USDC** | +5.94 | +4.83 | +4.56 | +3.69 | +2.53 | +0.00 | +0.61 |
| **USDT** | +5.30 | +4.19 | +3.92 | +3.06 | +1.91 | -0.61 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XMD**: **1.059413** (+5.94% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.052950** (+5.30% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.048315** (+4.83% vs parity) via EASY
- Sell **USDC** → buy **XPYUSD**: **1.045608** (+4.56% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.041920** (+4.19% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.943919** (-5.61% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.949713** (-5.03% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.953912** (-4.61% vs parity) via EASY
- Sell **XPYUSD** → buy **USDC**: **0.956382** (-4.36% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.959767** (-4.02% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [8936](https://alcor.exchange/v/xpr/analytics/pools/8936) | 61.9848 | $967 | $534 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.6410 | $11,084 | $5,067 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 62.8032 | $10,996 | $143 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.3311 | $10,769 | $6 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.0460 | $10,487 | $1,358 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 65.6675 | $743 | $488 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 65.2669 | $113 | $160 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9401 |
| XUSDC | $1.0000 |
| XPYUSD | $0.9998 |
| XPAX | $0.9967 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

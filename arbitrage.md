# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-15 10:26 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.001036 | 0.982187 | 1.002935 | 0.981865 | 0.970665 | 1.002614 |
| **XUSDC** | 0.998965 | 1.000000 | 0.981171 | 1.001898 | 0.980850 | 0.969661 | 1.001577 |
| **XPYUSD** | 1.018136 | 1.019190 | 1.000000 | 1.021124 | 0.999672 | 0.988269 | 1.020797 |
| **XPAX** | 0.997073 | 0.998106 | 0.979313 | 1.000000 | 0.978992 | 0.967824 | 0.999680 |
| **XUSDT** | 1.018470 | 1.019524 | 1.000328 | 1.021459 | 1.000000 | 0.988593 | 1.021132 |
| **USDC** | 1.030221 | 1.031288 | 1.011870 | 1.033246 | 1.011539 | 1.000000 | 1.032915 |
| **USDT** | 0.997393 | 0.998426 | 0.979626 | 1.000321 | 0.979305 | 0.968134 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.10 | -1.78 | +0.29 | -1.81 | -2.93 | +0.26 |
| **XUSDC** | -0.10 | +0.00 | -1.88 | +0.19 | -1.92 | -3.03 | +0.16 |
| **XPYUSD** | +1.81 | +1.92 | +0.00 | +2.11 | -0.03 | -1.17 | +2.08 |
| **XPAX** | -0.29 | -0.19 | -2.07 | +0.00 | -2.10 | -3.22 | -0.03 |
| **XUSDT** | +1.85 | +1.95 | +0.03 | +2.15 | +0.00 | -1.14 | +2.11 |
| **USDC** | +3.02 | +3.13 | +1.19 | +3.32 | +1.15 | +0.00 | +3.29 |
| **USDT** | -0.26 | -0.16 | -2.04 | +0.03 | -2.07 | -3.19 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XPAX**: **1.033246** (+3.32% vs parity) via EASY
- Sell **USDC** → buy **USDT**: **1.032915** (+3.29% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.031288** (+3.13% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.030221** (+3.02% vs parity) via EASY
- Sell **XUSDT** → buy **XPAX**: **1.021459** (+2.15% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.967824** (-3.22% vs parity) via EASY
- Sell **USDT** → buy **USDC**: **0.968134** (-3.19% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.969661** (-3.03% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.970665** (-2.93% vs parity) via EASY
- Sell **XPAX** → buy **XUSDT**: **0.978992** (-2.10% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 63.2069 | $454 | $380 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 63.1415 | $10,855 | $5,429 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 64.3532 | $10,355 | $136 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.0219 | $10,894 | $48 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.3743 | $10,353 | $1,746 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 65.1171 | $21 | $376 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 63.0421 | $251 | $943 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9491 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9963 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

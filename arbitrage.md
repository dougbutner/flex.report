# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-10 03:50 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.999595 | 0.988197 | 0.988797 | 0.976515 | 0.972809 | 0.984332 |
| **XUSDC** | 1.000405 | 1.000000 | 0.988598 | 0.989198 | 0.976911 | 0.973203 | 0.984731 |
| **XPYUSD** | 1.011943 | 1.011534 | 1.000000 | 1.000607 | 0.988178 | 0.984427 | 0.996088 |
| **XPAX** | 1.011330 | 1.010920 | 0.999394 | 1.000000 | 0.987579 | 0.983831 | 0.995484 |
| **XUSDT** | 1.024049 | 1.023635 | 1.011963 | 1.012577 | 1.000000 | 0.996204 | 1.008004 |
| **USDC** | 1.027951 | 1.027535 | 1.015819 | 1.016435 | 1.003810 | 1.000000 | 1.011845 |
| **USDT** | 1.015918 | 1.015506 | 1.003927 | 1.004536 | 0.992059 | 0.988293 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.04 | -1.18 | -1.12 | -2.35 | -2.72 | -1.57 |
| **XUSDC** | +0.04 | +0.00 | -1.14 | -1.08 | -2.31 | -2.68 | -1.53 |
| **XPYUSD** | +1.19 | +1.15 | +0.00 | +0.06 | -1.18 | -1.56 | -0.39 |
| **XPAX** | +1.13 | +1.09 | -0.06 | +0.00 | -1.24 | -1.62 | -0.45 |
| **XUSDT** | +2.40 | +2.36 | +1.20 | +1.26 | +0.00 | -0.38 | +0.80 |
| **USDC** | +2.80 | +2.75 | +1.58 | +1.64 | +0.38 | +0.00 | +1.18 |
| **USDT** | +1.59 | +1.55 | +0.39 | +0.45 | -0.79 | -1.17 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XMD**: **1.027951** (+2.80% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.027535** (+2.75% vs parity) via EASY
- Sell **XUSDT** → buy **XMD**: **1.024049** (+2.40% vs parity) via EASY
- Sell **XUSDT** → buy **XUSDC**: **1.023635** (+2.36% vs parity) via EASY
- Sell **USDC** → buy **XPAX**: **1.016435** (+1.64% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.972809** (-2.72% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.973203** (-2.68% vs parity) via EASY
- Sell **XMD** → buy **XUSDT**: **0.976515** (-2.35% vs parity) via EASY
- Sell **XUSDC** → buy **XUSDT**: **0.976911** (-2.31% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.983831** (-1.62% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 60.9454 | $465 | $211 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 60.9701 | $11,787 | $5,572 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 61.6733 | $11,481 | $55 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 61.6359 | $11,488 | $31 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 62.4111 | $11,170 | $2,122 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 62.6489 | $228 | $743 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 61.9155 | $228 | $515 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9560 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9967 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

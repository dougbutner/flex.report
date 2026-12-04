# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-04 21:17 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.001266 | 0.996455 | 0.997767 | 0.985796 | 0.993292 | 0.999014 |
| **XUSDC** | 0.998736 | 1.000000 | 0.995195 | 0.996506 | 0.984549 | 0.992036 | 0.997751 |
| **XPYUSD** | 1.003557 | 1.004828 | 1.000000 | 1.001317 | 0.989303 | 0.996825 | 1.002568 |
| **XPAX** | 1.002238 | 1.003507 | 0.998685 | 1.000000 | 0.988002 | 0.995514 | 1.001250 |
| **XUSDT** | 1.014409 | 1.015693 | 1.010813 | 1.012144 | 1.000000 | 1.007604 | 1.013409 |
| **USDC** | 1.006754 | 1.008028 | 1.003185 | 1.004506 | 0.992454 | 1.000000 | 1.005761 |
| **USDT** | 1.000987 | 1.002254 | 0.997438 | 0.998752 | 0.986769 | 0.994272 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.13 | -0.35 | -0.22 | -1.42 | -0.67 | -0.10 |
| **XUSDC** | -0.13 | +0.00 | -0.48 | -0.35 | -1.55 | -0.80 | -0.22 |
| **XPYUSD** | +0.36 | +0.48 | +0.00 | +0.13 | -1.07 | -0.32 | +0.26 |
| **XPAX** | +0.22 | +0.35 | -0.13 | +0.00 | -1.20 | -0.45 | +0.12 |
| **XUSDT** | +1.44 | +1.57 | +1.08 | +1.21 | +0.00 | +0.76 | +1.34 |
| **USDC** | +0.68 | +0.80 | +0.32 | +0.45 | -0.75 | +0.00 | +0.58 |
| **USDT** | +0.10 | +0.23 | -0.26 | -0.12 | -1.32 | -0.57 | +0.00 |

## Standout legs (this snapshot)

- Sell **XUSDT** → buy **XUSDC**: **1.015693** (+1.57% vs parity) via EASY
- Sell **XUSDT** → buy **XMD**: **1.014409** (+1.44% vs parity) via EASY
- Sell **XUSDT** → buy **USDT**: **1.013409** (+1.34% vs parity) via EASY
- Sell **XUSDT** → buy **XPAX**: **1.012144** (+1.21% vs parity) via EASY
- Sell **XUSDT** → buy **XPYUSD**: **1.010813** (+1.08% vs parity) via EASY
- Sell **XUSDC** → buy **XUSDT**: **0.984549** (-1.55% vs parity) via EASY
- Sell **XMD** → buy **XUSDT**: **0.985796** (-1.42% vs parity) via EASY
- Sell **USDT** → buy **XUSDT**: **0.986769** (-1.32% vs parity) via EASY
- Sell **XPAX** → buy **XUSDT**: **0.988002** (-1.20% vs parity) via EASY
- Sell **XPYUSD** → buy **XUSDT**: **0.989303** (-1.07% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 59.7900 | $478 | $384 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 59.7144 | $12,351 | $17,424 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 60.0027 | $12,221 | $1,577 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 59.9238 | $12,241 | $130 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 60.6515 | $11,931 | $5,622 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 60.1938 | $914 | $1,934 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 59.8490 | $83 | $285 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9732 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9963 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

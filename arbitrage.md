# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-22 19:45 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.999914 | 0.988243 | 0.994753 | 0.968686 | 0.983370 | 0.965904 |
| **XUSDC** | 1.000086 | 1.000000 | 0.988328 | 0.994839 | 0.968770 | 0.983454 | 0.965988 |
| **XPYUSD** | 1.011897 | 1.011810 | 1.000000 | 1.006588 | 0.980211 | 0.995069 | 0.977396 |
| **XPAX** | 1.005274 | 1.005188 | 0.993455 | 1.000000 | 0.973795 | 0.988556 | 0.970999 |
| **XUSDT** | 1.032326 | 1.032237 | 1.020189 | 1.026910 | 1.000000 | 1.015158 | 0.997128 |
| **USDC** | 1.016912 | 1.016824 | 1.004955 | 1.011576 | 0.985068 | 1.000000 | 0.982239 |
| **USDT** | 1.035299 | 1.035210 | 1.023127 | 1.029867 | 1.002880 | 1.018082 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.01 | -1.18 | -0.52 | -3.13 | -1.66 | -3.41 |
| **XUSDC** | +0.01 | +0.00 | -1.17 | -0.52 | -3.12 | -1.65 | -3.40 |
| **XPYUSD** | +1.19 | +1.18 | +0.00 | +0.66 | -1.98 | -0.49 | -2.26 |
| **XPAX** | +0.53 | +0.52 | -0.65 | +0.00 | -2.62 | -1.14 | -2.90 |
| **XUSDT** | +3.23 | +3.22 | +2.02 | +2.69 | +0.00 | +1.52 | -0.29 |
| **USDC** | +1.69 | +1.68 | +0.50 | +1.16 | -1.49 | +0.00 | -1.78 |
| **USDT** | +3.53 | +3.52 | +2.31 | +2.99 | +0.29 | +1.81 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDT** → buy **XMD**: **1.035299** (+3.53% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.035210** (+3.52% vs parity) via EASY
- Sell **XUSDT** → buy **XMD**: **1.032326** (+3.23% vs parity) via EASY
- Sell **XUSDT** → buy **XUSDC**: **1.032237** (+3.22% vs parity) via EASY
- Sell **USDT** → buy **XPAX**: **1.029867** (+2.99% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.965904** (-3.41% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.965988** (-3.40% vs parity) via EASY
- Sell **XMD** → buy **XUSDT**: **0.968686** (-3.13% vs parity) via EASY
- Sell **XUSDC** → buy **XUSDT**: **0.968770** (-3.12% vs parity) via EASY
- Sell **XPAX** → buy **USDT**: **0.970999** (-2.90% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 62.6615 | $466 | $168 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 62.6669 | $11,054 | $3,562 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.4070 | $10,744 | $853 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 62.9920 | $10,907 | $4 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.6871 | $10,226 | $891 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 63.7212 | $224 | $350 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 64.8734 | $94 | $2 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9542 |
| XUSDC | $1.0000 |
| XPYUSD | $0.9999 |
| XPAX | $0.9963 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

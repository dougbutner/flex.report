# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2027-01-01 20:37 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 0.999953 | 0.987221 | 0.986269 | 0.983302 | 0.975687 | 0.977698 |
| **XUSDC** | 1.000047 | 1.000000 | 0.987267 | 0.986315 | 0.983348 | 0.975732 | 0.977744 |
| **XPYUSD** | 1.012944 | 1.012897 | 1.000000 | 0.999036 | 0.996031 | 0.988316 | 0.990354 |
| **XPAX** | 1.013922 | 1.013875 | 1.000965 | 1.000000 | 0.996992 | 0.989270 | 0.991309 |
| **XUSDT** | 1.016981 | 1.016934 | 1.003985 | 1.003017 | 1.000000 | 0.992255 | 0.994300 |
| **USDC** | 1.024919 | 1.024871 | 1.011822 | 1.010846 | 1.007805 | 1.000000 | 1.002061 |
| **USDT** | 1.022811 | 1.022763 | 1.009740 | 1.008767 | 1.005732 | 0.997943 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | -0.00 | -1.28 | -1.37 | -1.67 | -2.43 | -2.23 |
| **XUSDC** | +0.00 | +0.00 | -1.27 | -1.37 | -1.67 | -2.43 | -2.23 |
| **XPYUSD** | +1.29 | +1.29 | +0.00 | -0.10 | -0.40 | -1.17 | -0.96 |
| **XPAX** | +1.39 | +1.39 | +0.10 | +0.00 | -0.30 | -1.07 | -0.87 |
| **XUSDT** | +1.70 | +1.69 | +0.40 | +0.30 | +0.00 | -0.77 | -0.57 |
| **USDC** | +2.49 | +2.49 | +1.18 | +1.08 | +0.78 | +0.00 | +0.21 |
| **USDT** | +2.28 | +2.28 | +0.97 | +0.88 | +0.57 | -0.21 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XMD**: **1.024919** (+2.49% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.024871** (+2.49% vs parity) via EASY
- Sell **USDT** → buy **XMD**: **1.022811** (+2.28% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.022763** (+2.28% vs parity) via EASY
- Sell **XUSDT** → buy **XMD**: **1.016981** (+1.70% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.975687** (-2.43% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.975732** (-2.43% vs parity) via EASY
- Sell **XMD** → buy **USDT**: **0.977698** (-2.23% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.977744** (-2.23% vs parity) via EASY
- Sell **XMD** → buy **XUSDT**: **0.983302** (-1.67% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 64.0351 | $468 | $96 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 64.0381 | $10,477 | $3,519 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 64.8640 | $10,149 | $160 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 64.9266 | $10,006 | $19 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 65.1225 | $10,046 | $1,311 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 65.6308 | $1,802 | $178 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 65.4958 | $585 | $155 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9737 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9856 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

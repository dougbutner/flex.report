# Stablecoin Arbitrage (XPR)

Dated cross-rates for selling each of **XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT** into the others on Alcor (XPR Network).

*Snapshot: **2026-12-13 04:58 UTC** · Primary path: deepest **EASY**↔stable pools*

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
| **XMD** | 1.000000 | 1.000078 | 0.995028 | 1.000775 | 0.977800 | 0.968405 | 0.970215 |
| **XUSDC** | 0.999922 | 1.000000 | 0.994951 | 1.000697 | 0.977724 | 0.968330 | 0.970139 |
| **XPYUSD** | 1.004997 | 1.005075 | 1.000000 | 1.005775 | 0.982686 | 0.973244 | 0.975062 |
| **XPAX** | 0.999226 | 0.999304 | 0.994258 | 1.000000 | 0.977043 | 0.967655 | 0.969464 |
| **XUSDT** | 1.022704 | 1.022783 | 1.017619 | 1.023496 | 1.000000 | 0.990391 | 0.992242 |
| **USDC** | 1.032626 | 1.032706 | 1.027492 | 1.033426 | 1.009702 | 1.000000 | 1.001869 |
| **USDT** | 1.030700 | 1.030780 | 1.025575 | 1.031498 | 1.007818 | 0.998135 | 1.000000 |

### Same matrix as +/- percent vs 1.000

| Sell ↓ \ Buy → | XMD | XUSDC | XPYUSD | XPAX | XUSDT | USDC | USDT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **XMD** | +0.00 | +0.01 | -0.50 | +0.08 | -2.22 | -3.16 | -2.98 |
| **XUSDC** | -0.01 | +0.00 | -0.50 | +0.07 | -2.23 | -3.17 | -2.99 |
| **XPYUSD** | +0.50 | +0.51 | +0.00 | +0.58 | -1.73 | -2.68 | -2.49 |
| **XPAX** | -0.08 | -0.07 | -0.57 | +0.00 | -2.30 | -3.23 | -3.05 |
| **XUSDT** | +2.27 | +2.28 | +1.76 | +2.35 | +0.00 | -0.96 | -0.78 |
| **USDC** | +3.26 | +3.27 | +2.75 | +3.34 | +0.97 | +0.00 | +0.19 |
| **USDT** | +3.07 | +3.08 | +2.56 | +3.15 | +0.78 | -0.19 | +0.00 |

## Standout legs (this snapshot)

- Sell **USDC** → buy **XPAX**: **1.033426** (+3.34% vs parity) via EASY
- Sell **USDC** → buy **XUSDC**: **1.032706** (+3.27% vs parity) via EASY
- Sell **USDC** → buy **XMD**: **1.032626** (+3.26% vs parity) via EASY
- Sell **USDT** → buy **XPAX**: **1.031498** (+3.15% vs parity) via EASY
- Sell **USDT** → buy **XUSDC**: **1.030780** (+3.08% vs parity) via EASY
- Sell **XPAX** → buy **USDC**: **0.967655** (-3.23% vs parity) via EASY
- Sell **XUSDC** → buy **USDC**: **0.968330** (-3.17% vs parity) via EASY
- Sell **XMD** → buy **USDC**: **0.968405** (-3.16% vs parity) via EASY
- Sell **XPAX** → buy **USDT**: **0.969464** (-3.05% vs parity) via EASY
- Sell **XUSDC** → buy **USDT**: **0.970139** (-2.99% vs parity) via EASY

## EASY pool anchors

**Stable TVL** = USD value of the non-EASY side only (XMD / XUSDC / XPYUSD / XPAX / XUSDT / USDC / USDT depth in that pool).

| Stable | Pool | EASY per 1 stable | Stable TVL | 24h vol |
| --- | --- | ---: | ---: | ---: |
| XMD | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) | 63.1829 | $451 | $378 |
| XUSDC | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) | 63.1780 | $10,841 | $6,035 |
| XPYUSD | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) | 63.4986 | $10,707 | $133 |
| XPAX | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) | 63.1340 | $10,850 | $394 |
| XUSDT | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) | 64.6174 | $10,254 | $1,240 |
| USDC | [11807](https://alcor.exchange/v/xpr/analytics/pools/11807) | 65.2443 | $11 | $217 |
| USDT | [11808](https://alcor.exchange/v/xpr/analytics/pools/11808) | 65.1226 | $42 | $648 |

### Alcor mark prices

| Stable | usd_price |
| --- | ---: |
| XMD | $0.9419 |
| XUSDC | $1.0000 |
| XPYUSD | $1.0000 |
| XPAX | $0.9966 |
| XUSDT | $1.0000 |
| USDC | $1.0000 |
| USDT | $1.0000 |

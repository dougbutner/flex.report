# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-15 10:26 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$14,738** |
| **EASY price** | **$0.0155** (≈11.90 XPR) |
| **EASY price in XUSDC** | **0.015837 XUSDC** |
| **Total EASY pools TVL** | **$343,371** |
| **Total USD backing (stables)** | **$43,187** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,048.11 EASY** (≈$16.29) in the reflection pool |
| **7d volume** | **$81,735** |
| **30d volume** | **$445,627** |
| **Flexers (holders on contract)** | **6,112** |
| **Market cap (fully circulating)** | **$326,324** |
| **Share of Alcor Proton swap volume (24h)** | **≈6.63%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $14,738 | $207,649 | **6.6%** |
| 7d | $81,735 | $1,256,480 | **6.1%** |
| 30d | $445,627 | $3,758,876 | **10.6%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $5,429 | $62,723 | 3,337,883 EASY | 10,854.59 XUSDC | -1.6% |
| EASY/XUSDT | $1,746 | $62,732 | 3,370,780 EASY | 10,352.70 XUSDT | -0.3% |
| EASY/SPUS | $1,725 | $820.80 | 26,899 EASY | 507,203.08 SPUS | -52.4% |
| EASY/XPR | $1,303 | $6,875 | 134,342 EASY | 3,665,374.71 XPR | +0.2% |
| EASY/USDT | $943.41 | $3,289 | 195,559 EASY | 250.60 USDT | +1.6% |
| EASY/METAL | $876.04 | $2,905 | 12,832 EASY | 38,406.35 METAL | +9.4% |
| EASY/XXRP | $567.03 | $5,800 | 20,958 EASY | 7,360.29 XXRP | +4.5% |
| EASY/XMD | $379.64 | $34,014 | 2,159,689 EASY | 478.39 XMD | -1.8% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $454.06 XMD | 2,159,689 EASY | $34,014 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $10,855 XUSDC | 3,337,883 EASY | $62,723 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,355 XPYUSD | 3,369,833 EASY | $62,720 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,894 XPAX | 3,336,618 EASY | $62,743 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,353 XUSDT | 3,370,780 EASY | $62,732 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $21.02 USDC | 464,597 EASY | $7,241 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $250.60 USDT | 195,559 EASY | $3,289 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $930,827 | (snapshot) | (snapshot) |
| **Swap TVL** | $930,827 | - | - |
| **Swap volume** | $222,387 | $1,338,216 | $4,204,503 |
| **Spot volume** | $1,745 | $16,321 | $73,009 |
| **Swap fees** | $1,081 | $6,248 | $20,497 |
| **DAU (avg)** | ≈465 | ≈521 | ≈428 |
| **Liquidity pools** | 12,400 | - | - |
| **Spot pairs** | 1,652 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,048.11 EASY** |
| Approx. USD | **≈$16.29** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

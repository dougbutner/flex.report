# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-16 21:28 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$26,291** |
| **EASY price** | **$0.0157** (≈12.06 XPR) |
| **EASY price in XUSDC** | **0.015946 XUSDC** |
| **Total EASY pools TVL** | **$345,173** |
| **Total USD backing (stables)** | **$43,714** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,837.72 EASY** (≈$28.88) in the reflection pool |
| **7d volume** | **$100,802** |
| **30d volume** | **$472,676** |
| **Flexers (holders on contract)** | **6,112** |
| **Market cap (fully circulating)** | **$330,037** |
| **Share of Alcor Proton swap volume (24h)** | **≈9.94%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $26,291 | $238,161 | **9.9%** |
| 7d | $100,802 | $1,375,391 | **6.8%** |
| 30d | $472,676 | $4,059,993 | **10.4%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $8,279 | $63,313 | 3,326,503 EASY | 11,034.04 XUSDC | +1.1% |
| EASY/XPR | $5,244 | $5,733 | 115,136 EASY | 3,011,761.82 XPR | -0.4% |
| EASY/USDT | $4,275 | $3,321 | 193,844 EASY | 274.57 USDT | +1.2% |
| EASY/SPUS | $2,832 | $1,869 | 59,609 EASY | 226,831.07 SPUS | -73.3% |
| EASY/XUSDT | $1,714 | $63,326 | 3,351,189 EASY | 10,658.22 XUSDT | +2.0% |
| EASY/XPAX | $1,186 | $63,331 | 3,336,395 EASY | 10,938.30 XPAX | +0.5% |
| EASY/USDC | $515.87 | $7,320 | 456,974 EASY | 137.94 USDC | +0.3% |
| EASY/NYX | $410.36 | $2,237 | 71,472 EASY | 173,326,691.17 NYX | -34.2% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $474.10 XMD | 2,159,594 EASY | $34,414 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,034 XUSDC | 3,326,503 EASY | $63,313 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,224 XPYUSD | 3,378,335 EASY | $63,318 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,896 XPAX | 3,336,395 EASY | $63,331 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,658 XUSDT | 3,351,189 EASY | $63,326 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $137.94 USDC | 456,974 EASY | $7,320 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $274.57 USDT | 193,844 EASY | $3,321 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,005,864 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,005,864 | - | - |
| **Swap volume** | $264,452 | $1,476,193 | $4,532,668 |
| **Spot volume** | $4,324 | $16,143 | $77,577 |
| **Swap fees** | $1,109 | $6,585 | $21,854 |
| **DAU (avg)** | ≈576 | ≈529 | ≈434 |
| **Liquidity pools** | 12,439 | - | - |
| **Spot pairs** | 1,652 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,837.72 EASY** |
| Approx. USD | **≈$28.88** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

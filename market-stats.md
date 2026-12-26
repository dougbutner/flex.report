# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-26 17:53 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$11,719** |
| **EASY price** | **$0.0157** (≈12.09 XPR) |
| **EASY price in XUSDC** | **0.015964 XUSDC** |
| **Total EASY pools TVL** | **$354,666** |
| **Total USD backing (stables)** | **$45,622** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **4,664.59 EASY** (≈$73.41) in the reflection pool |
| **7d volume** | **$100,271** |
| **30d volume** | **$504,866** |
| **Flexers (holders on contract)** | **6,149** |
| **Market cap (fully circulating)** | **$330,480** |
| **Share of Alcor Proton swap volume (24h)** | **≈10.1%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $11,719 | $104,347 | **10.1%** |
| 7d | $100,271 | $941,580 | **9.6%** |
| 30d | $504,866 | $4,837,898 | **9.4%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $5,067 | $63,454 | 3,327,759 EASY | 11,084.32 XUSDC | -1.3% |
| EASY/XPR | $1,766 | $7,053 | 115,702 EASY | 4,019,801.40 XPR | -0.5% |
| EASY/XUSDT | $1,358 | $63,397 | 3,362,157 EASY | 10,486.72 XUSDT | +0.3% |
| EASY/METAL | $641.39 | $5,667 | 112,986 EASY | 56,041.21 METAL | -0.8% |
| EASY/XMD | $533.84 | $7,231 | 398,026 EASY | 1,029.07 XMD | +0.7% |
| EASY/NYX | $502.19 | $2,554 | 82,868 EASY | 151,914,861.06 NYX | +12.8% |
| EASY/USDC | $488.46 | $7,074 | 402,295 EASY | 742.81 USDC | -1.4% |
| EASY/SPUS | $272.93 | $1,338 | 43,433 EASY | 323,920.93 SPUS | -3.3% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $459.80 XMD | 2,160,068 EASY | $34,453 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,084 XUSDC | 3,327,759 EASY | $63,454 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,996 XPYUSD | 3,328,998 EASY | $63,384 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,769 XPAX | 3,344,797 EASY | $63,407 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,487 XUSDT | 3,362,157 EASY | $63,397 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $742.81 USDC | 402,295 EASY | $7,074 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $112.68 USDT | 208,018 EASY | $3,386 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,071,127 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,071,127 | - | - |
| **Swap volume** | $116,066 | $1,041,851 | $5,342,764 |
| **Spot volume** | $2,675 | $25,078 | $100,638 |
| **Swap fees** | $486.26 | $4,752 | $25,199 |
| **DAU (avg)** | ≈290 | ≈309 | ≈437 |
| **Liquidity pools** | 12,632 | - | - |
| **Spot pairs** | 1,653 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **4,664.59 EASY** |
| Approx. USD | **≈$73.41** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

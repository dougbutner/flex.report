# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-04 21:17 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$46,359** |
| **EASY price** | **$0.0167** (≈9.74 XPR) |
| **EASY price in XUSDC** | **0.016746 XUSDC** |
| **Total EASY pools TVL** | **$364,571** |
| **Total USD backing (stables)** | **$50,230** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,086.27 EASY** (≈$18.10) in the reflection pool |
| **7d volume** | **$142,971** |
| **30d volume** | **$417,110** |
| **Flexers (holders on contract)** | **6,086** |
| **Market cap (fully circulating)** | **$349,984** |
| **Share of Alcor Proton swap volume (24h)** | **≈12.7%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $46,359 | $318,754 | **12.7%** |
| 7d | $142,971 | $1,188,282 | **10.7%** |
| 30d | $417,110 | $2,389,980 | **14.9%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $17,424 | $66,449 | 3,245,864 EASY | 12,351.17 XUSDC | -3.7% |
| EASY/METAL | $9,463 | $3,589 | 204,374 EASY | 1,864.65 METAL | +2.5% |
| EASY/XUSDT | $5,622 | $66,455 | 3,271,495 EASY | 11,931.45 XUSDT | -0.8% |
| EASY/XPR | $3,960 | $8,633 | 250,359 EASY | 2,605,635.85 XPR | -1.9% |
| EASY/USDC | $1,934 | $8,903 | 479,191 EASY | 913.59 USDC | -2.3% |
| EASY/XXLM | $1,590 | $713.26 | 9,528 EASY | 4,992.15 XXLM | +3.3% |
| EASY/XPYUSD | $1,577 | $66,450 | 3,253,864 EASY | 12,220.89 XPYUSD | -1.8% |
| EASY/XMD | $1,065 | $7,601 | 455,702 EASY | 5.83 XMD | -3.6% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $477.86 XMD | 2,158,813 EASY | $36,456 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $12,351 XUSDC | 3,245,864 EASY | $66,449 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $12,221 XPYUSD | 3,253,864 EASY | $66,450 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $12,241 XPAX | 3,253,533 EASY | $66,464 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $11,931 XUSDT | 3,271,495 EASY | $66,455 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $913.59 USDC | 479,191 EASY | $8,903 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $83.32 USDT | 202,311 EASY | $3,455 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $978,294 | (snapshot) | (snapshot) |
| **Swap TVL** | $978,294 | - | - |
| **Swap volume** | $365,113 | $1,331,253 | $2,807,090 |
| **Spot volume** | $3,922 | $15,595 | $74,782 |
| **Swap fees** | $1,947 | $6,766 | $14,268 |
| **DAU (avg)** | ≈485 | ≈429 | ≈353 |
| **Liquidity pools** | 12,099 | - | - |
| **Spot pairs** | 1,650 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,086.27 EASY** |
| Approx. USD | **≈$18.10** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

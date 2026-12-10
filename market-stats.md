# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-10 03:50 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$14,101** |
| **EASY price** | **$0.0162** (≈10.77 XPR) |
| **EASY price in XUSDC** | **0.016401 XUSDC** |
| **Total EASY pools TVL** | **$355,771** |
| **Total USD backing (stables)** | **$46,867** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **984.10 EASY** (≈$15.91) in the reflection pool |
| **7d volume** | **$162,497** |
| **30d volume** | **$453,571** |
| **Flexers (holders on contract)** | **6,100** |
| **Market cap (fully circulating)** | **$339,570** |
| **Share of Alcor Proton swap volume (24h)** | **≈7.15%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $14,101 | $183,093 | **7.2%** |
| 7d | $162,497 | $1,169,605 | **12.2%** |
| 30d | $453,571 | $2,929,433 | **13.4%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $5,572 | $64,823 | 3,279,908 EASY | 11,787.15 XUSDC | +1.2% |
| EASY/XUSDT | $2,122 | $64,837 | 3,318,938 EASY | 11,169.89 XUSDT | +0.0% |
| EASY/METAL | $2,038 | $1,033 | 37,646 EASY | 4,813.90 METAL | -0.8% |
| EASY/XPR | $1,374 | $11,566 | 146,872 EASY | 6,119,090.32 XPR | +0.3% |
| EASY/USDC | $743.16 | $7,538 | 452,064 EASY | 227.76 USDC | +1.4% |
| EASY/USDT | $515.05 | $3,404 | 196,415 EASY | 227.85 USDT | +2.7% |
| EASY/XMD | $388.78 | $7,441 | 459,164 EASY | 17.55 XMD | +1.2% |
| EASY/XXRP | $368.47 | $7,084 | 36,334 EASY | 8,018.26 XXRP | -1.5% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $465.30 XMD | 2,159,121 EASY | $35,378 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,787 XUSDC | 3,279,908 EASY | $64,823 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $11,481 XPYUSD | 3,298,895 EASY | $64,824 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $11,488 XPAX | 3,299,708 EASY | $64,845 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $11,170 XUSDT | 3,318,938 EASY | $64,837 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $227.76 USDC | 452,064 EASY | $7,538 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $227.85 USDT | 196,415 EASY | $3,404 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $985,183 | (snapshot) | (snapshot) |
| **Swap TVL** | $985,183 | - | - |
| **Swap volume** | $197,195 | $1,332,102 | $3,383,004 |
| **Spot volume** | $3,876 | $32,979 | $73,225 |
| **Swap fees** | $1,072 | $6,924 | $17,074 |
| **DAU (avg)** | ≈475 | ≈455 | ≈387 |
| **Liquidity pools** | 12,190 | - | - |
| **Spot pairs** | 1,651 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **984.10 EASY** |
| Approx. USD | **≈$15.91** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

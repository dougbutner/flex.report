# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-19 17:24 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$19,550** |
| **EASY price** | **$0.0158** (≈11.88 XPR) |
| **EASY price in XUSDC** | **0.016225 XUSDC** |
| **Total EASY pools TVL** | **$348,294** |
| **Total USD backing (stables)** | **$45,489** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **978.70 EASY** (≈$15.45) in the reflection pool |
| **7d volume** | **$116,702** |
| **30d volume** | **$492,359** |
| **Flexers (holders on contract)** | **6,118** |
| **Market cap (fully circulating)** | **$331,478** |
| **Share of Alcor Proton swap volume (24h)** | **≈12.05%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $19,550 | $142,659 | **12.1%** |
| 7d | $116,702 | $1,224,766 | **8.7%** |
| 30d | $492,359 | $4,464,180 | **9.9%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $6,879 | $63,550 | 3,297,681 EASY | 11,497.66 XUSDC | +0.6% |
| EASY/METAL | $2,098 | $3,783 | 6,869 EASY | 53,060.67 METAL | +2.6% |
| EASY/XUSDT | $1,902 | $63,555 | 3,343,902 EASY | 10,773.12 XUSDT | -0.5% |
| EASY/NYX | $1,643 | $3,245 | 103,364 EASY | 119,779,262.07 NYX | -53.7% |
| EASY/XPR | $1,599 | $4,088 | 18,187 EASY | 2,860,823.10 XPR | -3.3% |
| EASY/USDT | $1,428 | $3,357 | 209,815 EASY | 45.07 USDT | -0.7% |
| EASY/XXRP | $1,219 | $7,754 | 56,271 EASY | 8,640.22 XXRP | -2.6% |
| EASY/SPUS | $1,026 | $1,451 | 46,153 EASY | 291,624.78 SPUS | -21.1% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $472.83 XMD | 2,159,735 EASY | $34,563 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,498 XUSDC | 3,297,681 EASY | $63,550 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,748 XPYUSD | 3,344,750 EASY | $63,544 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,912 XPAX | 3,335,527 EASY | $63,563 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,773 XUSDT | 3,343,902 EASY | $63,555 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $135.09 USDC | 457,141 EASY | $7,351 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $45.07 USDT | 209,815 EASY | $3,357 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,026,657 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,026,657 | - | - |
| **Swap volume** | $162,209 | $1,341,469 | $4,956,540 |
| **Spot volume** | $4,303 | $23,821 | $91,448 |
| **Swap fees** | $678.56 | $5,787 | $23,561 |
| **DAU (avg)** | ≈304 | ≈477 | ≈452 |
| **Liquidity pools** | 12,531 | - | - |
| **Spot pairs** | 1,653 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **978.70 EASY** |
| Approx. USD | **≈$15.45** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

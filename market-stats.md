# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2027-01-01 20:37 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$9,048** |
| **EASY price** | **$0.0153** (≈11.86 XPR) |
| **EASY price in XUSDC** | **0.015616 XUSDC** |
| **Total EASY pools TVL** | **$347,519** |
| **Total USD backing (stables)** | **$43,540** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **996.69 EASY** (≈$15.28) in the reflection pool |
| **7d volume** | **$92,381** |
| **30d volume** | **$496,182** |
| **Flexers (holders on contract)** | **6,155** |
| **Market cap (fully circulating)** | **$321,986** |
| **Share of Alcor Proton swap volume (24h)** | **≈9.88%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $9,048 | $82,505 | **9.9%** |
| 7d | $92,381 | $693,776 | **11.8%** |
| 30d | $496,182 | $4,511,912 | **9.9%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $3,519 | $62,024 | 3,361,879 EASY | 10,477.41 XUSDC | -1.7% |
| EASY/XUSDT | $1,311 | $62,033 | 3,390,595 EASY | 10,046.39 XUSDT | -1.1% |
| EASY/XXRP | $1,262 | $8,331 | 41,827 EASY | 10,278.60 XXRP | -2.5% |
| EASY/XPR | $864.90 | $6,566 | 35,282 EASY | 4,659,260.67 XPR | -2.5% |
| EASY/XMD | $311.34 | $7,088 | 462,121 EASY | 2.48 XMD | -2.1% |
| EASY/METAL | $276.13 | $8,555 | 325,784 EASY | 47,243.93 METAL | -0.8% |
| EASY/SPUS | $190.15 | $1,027 | 33,471 EASY | 420,845.86 SPUS | +13.7% |
| EASY/USDC | $178.20 | $7,434 | 367,292 EASY | 1,802.46 USDC | -0.1% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $467.69 XMD | 2,160,228 EASY | $33,590 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $10,477 XUSDC | 3,361,879 EASY | $62,024 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,149 XPYUSD | 3,383,206 EASY | $62,023 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,006 XPAX | 3,386,686 EASY | $61,933 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,046 XUSDT | 3,390,595 EASY | $62,033 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $1,802 USDC | 367,292 EASY | $7,434 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $585.26 USDT | 176,531 EASY | $3,292 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,015,052 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,015,052 | - | - |
| **Swap volume** | $91,553 | $786,158 | $5,008,093 |
| **Spot volume** | $1,813 | $19,821 | $106,434 |
| **Swap fees** | $393.44 | $3,456 | $23,327 |
| **DAU (avg)** | ≈269 | ≈291 | ≈408 |
| **Liquidity pools** | 12,703 | - | - |
| **Spot pairs** | 1,656 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **996.69 EASY** |
| Approx. USD | **≈$15.28** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

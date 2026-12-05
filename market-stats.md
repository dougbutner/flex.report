# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-05 21:02 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$40,328** |
| **EASY price** | **$0.0162** (≈10.76 XPR) |
| **EASY price in XUSDC** | **0.016253 XUSDC** |
| **Total EASY pools TVL** | **$352,260** |
| **Total USD backing (stables)** | **$45,749** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,087.56 EASY** (≈$17.64) in the reflection pool |
| **7d volume** | **$174,376** |
| **30d volume** | **$447,608** |
| **Flexers (holders on contract)** | **6,089** |
| **Market cap (fully circulating)** | **$340,539** |
| **Share of Alcor Proton swap volume (24h)** | **≈15.7%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $40,328 | $216,606 | **15.7%** |
| 7d | $174,376 | $1,300,675 | **11.8%** |
| 30d | $447,608 | $2,581,902 | **14.8%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $13,679 | $64,973 | 3,294,862 EASY | 11,542.91 XUSDC | -2.9% |
| EASY/XUSDT | $8,551 | $65,004 | 3,357,032 EASY | 10,565.40 XUSDT | -5.0% |
| EASY/XPR | $4,551 | $7,658 | 69,539 EASY | 4,331,845.99 XPR | -9.2% |
| EASY/METAL | $4,414 | $3,351 | 136,763 EASY | 12,975.21 METAL | +6.0% |
| EASY/XPYUSD | $2,388 | $64,976 | 3,298,648 EASY | 11,484.66 XPYUSD | -2.7% |
| EASY/USDC | $1,903 | $8,682 | 530,006 EASY | 87.62 USDC | -6.4% |
| EASY/XPAX | $1,636 | $65,005 | 3,296,190 EASY | 11,583.99 XPAX | -2.6% |
| EASY/XXLM | $898.21 | $700.33 | 21,666 EASY | 3,174.14 XXLM | -2.8% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $469.15 XMD | 2,159,249 EASY | $35,484 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,543 XUSDC | 3,294,862 EASY | $64,973 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $11,485 XPYUSD | 3,298,648 EASY | $64,976 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $11,554 XPAX | 3,296,190 EASY | $65,005 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,565 XUSDT | 3,357,032 EASY | $65,004 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $87.62 USDC | 530,006 EASY | $8,682 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $40.07 USDT | 204,918 EASY | $3,363 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $916,665 | (snapshot) | (snapshot) |
| **Swap TVL** | $916,665 | - | - |
| **Swap volume** | $256,934 | $1,475,052 | $3,029,510 |
| **Spot volume** | $12,954 | $26,963 | $87,195 |
| **Swap fees** | $1,420 | $7,721 | $15,470 |
| **DAU (avg)** | ≈511 | ≈431 | ≈360 |
| **Liquidity pools** | 12,111 | - | - |
| **Spot pairs** | 1,650 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,087.56 EASY** |
| Approx. USD | **≈$17.64** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

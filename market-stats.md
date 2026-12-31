# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-31 20:20 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$18,790** |
| **EASY price** | **$0.0154** (≈11.75 XPR) |
| **EASY price in XUSDC** | **0.015895 XUSDC** |
| **Total EASY pools TVL** | **$345,608** |
| **Total USD backing (stables)** | **$44,729** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **929.65 EASY** (≈$14.33) in the reflection pool |
| **7d volume** | **$92,927** |
| **30d volume** | **$507,450** |
| **Flexers (holders on contract)** | **6,153** |
| **Market cap (fully circulating)** | **$323,655** |
| **Share of Alcor Proton swap volume (24h)** | **≈17.43%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $18,790 | $89,011 | **17.4%** |
| 7d | $92,927 | $712,435 | **11.5%** |
| 30d | $507,450 | $4,571,878 | **10.0%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $7,119 | $62,300 | 3,331,821 EASY | 10,950.00 XUSDC | -1.5% |
| EASY/XUSDT | $2,549 | $62,303 | 3,372,018 EASY | 10,332.82 XUSDT | +0.5% |
| EASY/USDC | $1,583 | $7,462 | 366,114 EASY | 1,819.74 USDC | +2.0% |
| EASY/XXRP | $1,510 | $8,249 | 18,878 EASY | 10,751.34 XXRP | +3.1% |
| EASY/METAL | $1,335 | $4,366 | 50,891 EASY | 48,020.47 METAL | -1.2% |
| EASY/XPYUSD | $1,224 | $62,291 | 3,384,874 EASY | 10,123.13 XPYUSD | +0.4% |
| EASY/XPR | $1,004 | $6,933 | 101,156 EASY | 4,096,599.17 XPR | -1.3% |
| EASY/XMD | $863.90 | $7,129 | 443,346 EASY | 301.15 XMD | -1.1% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $476.16 XMD | 2,159,943 EASY | $33,765 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $10,950 XUSDC | 3,331,821 EASY | $62,300 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,123 XPYUSD | 3,384,874 EASY | $62,291 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,169 XPAX | 3,385,572 EASY | $62,348 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,333 XUSDT | 3,372,018 EASY | $62,303 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $1,820 USDC | 366,114 EASY | $7,462 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $558.47 USDT | 178,239 EASY | $3,306 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,029,161 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,029,161 | - | - |
| **Swap volume** | $107,802 | $805,361 | $5,079,328 |
| **Spot volume** | $2,996 | $21,705 | $107,636 |
| **Swap fees** | $463.29 | $3,584 | $23,824 |
| **DAU (avg)** | ≈294 | ≈299 | ≈414 |
| **Liquidity pools** | 12,690 | - | - |
| **Spot pairs** | 1,656 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **929.65 EASY** |
| Approx. USD | **≈$14.33** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-16 06:13 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$17,694** |
| **EASY price** | **$0.0156** (≈11.92 XPR) |
| **EASY price in XUSDC** | **0.015847 XUSDC** |
| **Total EASY pools TVL** | **$344,754** |
| **Total USD backing (stables)** | **$42,924** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,137.43 EASY** (≈$17.72) in the reflection pool |
| **7d volume** | **$88,152** |
| **30d volume** | **$450,510** |
| **Flexers (holders on contract)** | **6,112** |
| **Market cap (fully circulating)** | **$327,081** |
| **Share of Alcor Proton swap volume (24h)** | **≈9.15%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $17,694 | $175,596 | **9.2%** |
| 7d | $88,152 | $1,310,661 | **6.3%** |
| 30d | $450,510 | $3,874,756 | **10.4%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $5,974 | $62,842 | 3,336,867 EASY | 10,869.22 XUSDC | -0.3% |
| EASY/USDT | $2,341 | $3,288 | 204,814 EASY | 97.85 USDT | +1.1% |
| EASY/XUSDT | $2,163 | $62,854 | 3,381,957 EASY | 10,178.99 XUSDT | -1.2% |
| EASY/XPR | $2,108 | $6,905 | 116,469 EASY | 3,896,052.01 XPR | -3.6% |
| EASY/SPUS | $1,836 | $1,203 | 38,735 EASY | 349,537.94 SPUS | -57.6% |
| EASY/METAL | $825.31 | $2,991 | 7,199 EASY | 40,749.69 METAL | +3.3% |
| EASY/XXRP | $750.58 | $5,770 | 8,396 EASY | 7,611.49 XXRP | +3.6% |
| EASY/XPAX | $336.22 | $62,860 | 3,337,258 EASY | 10,924.62 XPAX | -0.0% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $471.87 XMD | 2,159,662 EASY | $34,109 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $10,869 XUSDC | 3,336,867 EASY | $62,842 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,326 XPYUSD | 3,371,694 EASY | $62,841 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,881 XPAX | 3,337,258 EASY | $62,860 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,179 XUSDT | 3,381,957 EASY | $62,854 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $69.46 USDC | 461,359 EASY | $7,255 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $97.85 USDT | 204,814 EASY | $3,288 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $950,789 | (snapshot) | (snapshot) |
| **Swap TVL** | $950,789 | - | - |
| **Swap volume** | $193,290 | $1,398,813 | $4,325,266 |
| **Spot volume** | $2,540 | $15,005 | $74,241 |
| **Swap fees** | $872.53 | $6,518 | $20,996 |
| **DAU (avg)** | ≈494 | ≈529 | ≈434 |
| **Liquidity pools** | 12,424 | - | - |
| **Spot pairs** | 1,652 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,137.43 EASY** |
| Approx. USD | **≈$17.72** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-27 18:18 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$12,252** |
| **EASY price** | **$0.0158** (≈11.82 XPR) |
| **EASY price in XUSDC** | **0.016298 XUSDC** |
| **Total EASY pools TVL** | **$355,855** |
| **Total USD backing (stables)** | **$45,953** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,511.71 EASY** (≈$23.87) in the reflection pool |
| **7d volume** | **$88,623** |
| **30d volume** | **$501,885** |
| **Flexers (holders on contract)** | **6,149** |
| **Market cap (fully circulating)** | **$331,557** |
| **Share of Alcor Proton swap volume (24h)** | **≈6.93%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $12,252 | $164,522 | **6.9%** |
| 7d | $88,623 | $964,193 | **8.4%** |
| 30d | $501,885 | $4,840,870 | **9.4%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $4,769 | $63,567 | 3,290,354 EASY | 11,617.43 XUSDC | +2.1% |
| EASY/METAL | $1,423 | $5,891 | 135,048 EASY | 51,428.91 METAL | -3.4% |
| EASY/XUSDT | $1,276 | $63,570 | 3,365,526 EASY | 10,433.90 XUSDT | -0.2% |
| EASY/XPR | $1,187 | $7,340 | 145,883 EASY | 3,772,197.80 XPR | +1.0% |
| EASY/XMD | $596.70 | $7,254 | 395,300 EASY | 1,076.72 XMD | +0.1% |
| EASY/USDC | $543.74 | $7,101 | 410,218 EASY | 624.40 USDC | -2.6% |
| EASY/XXRP | $481.27 | $8,956 | 105,500 EASY | 9,021.85 XXRP | +0.9% |
| EASY/NYX | $473.80 | $2,295 | 73,939 EASY | 170,069,657.79 NYX | +25.5% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $464.59 XMD | 2,159,781 EASY | $34,564 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,617 XUSDC | 3,290,354 EASY | $63,567 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,903 XPYUSD | 3,334,896 EASY | $63,556 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,803 XPAX | 3,344,969 EASY | $63,614 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,434 XUSDT | 3,365,526 EASY | $63,570 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $624.40 USDC | 410,218 EASY | $7,101 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $90.76 USDT | 209,442 EASY | $3,398 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,066,727 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,066,727 | - | - |
| **Swap volume** | $176,774 | $1,052,817 | $5,342,755 |
| **Spot volume** | $5,280 | $27,166 | $104,593 |
| **Swap fees** | $865.35 | $4,940 | $25,289 |
| **DAU (avg)** | ≈307 | ≈310 | ≈431 |
| **Liquidity pools** | 12,637 | - | - |
| **Spot pairs** | 1,655 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,511.71 EASY** |
| Approx. USD | **≈$23.87** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-12 06:16 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$9,533** |
| **EASY price** | **$0.0158** (≈11.71 XPR) |
| **EASY price in XUSDC** | **0.015952 XUSDC** |
| **Total EASY pools TVL** | **$346,297** |
| **Total USD backing (stables)** | **$44,094** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **983.68 EASY** (≈$15.55) in the reflection pool |
| **7d volume** | **$99,291** |
| **30d volume** | **$455,596** |
| **Flexers (holders on contract)** | **6,103** |
| **Market cap (fully circulating)** | **$332,055** |
| **Share of Alcor Proton swap volume (24h)** | **≈5.44%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $9,533 | $165,584 | **5.4%** |
| 7d | $99,291 | $1,020,022 | **8.9%** |
| 30d | $455,596 | $3,245,656 | **12.3%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $3,898 | $63,633 | 3,325,851 EASY | 11,044.45 XUSDC | +0.6% |
| EASY/XUSDT | $2,053 | $63,648 | 3,356,439 EASY | 10,575.82 XUSDT | +0.6% |
| EASY/XPR | $1,201 | $7,981 | 30,728 EASY | 5,552,397.86 XPR | -2.6% |
| EASY/XPYUSD | $475.92 | $63,635 | 3,340,558 EASY | 10,814.16 XPYUSD | -0.3% |
| EASY/XPAX | $368.33 | $63,655 | 3,323,810 EASY | 11,138.94 XPAX | -1.4% |
| EASY/NYX | $311.05 | $1,428 | 46,079 EASY | 268,992,135.47 NYX | -18.4% |
| EASY/USDC | $272.97 | $7,376 | 463,093 EASY | 53.76 USDC | -1.1% |
| EASY/CEE | $207.30 | $708.24 | 22,828 EASY | 2,805,555.70 CEE | -0.0% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $458.70 XMD | 2,159,560 EASY | $34,606 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,044 XUSDC | 3,325,851 EASY | $63,633 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,814 XPYUSD | 3,340,558 EASY | $63,635 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $11,099 XPAX | 3,323,810 EASY | $63,655 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,576 XUSDT | 3,356,439 EASY | $63,648 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $53.76 USDC | 463,093 EASY | $7,376 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $39.72 USDT | 208,128 EASY | $3,331 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $950,634 | (snapshot) | (snapshot) |
| **Swap TVL** | $950,634 | - | - |
| **Swap volume** | $175,117 | $1,119,312 | $3,701,253 |
| **Spot volume** | $1,693 | $23,347 | $72,739 |
| **Swap fees** | $785.56 | $5,444 | $18,424 |
| **DAU (avg)** | ≈429 | ≈518 | ≈413 |
| **Liquidity pools** | 12,277 | - | - |
| **Spot pairs** | 1,652 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **983.68 EASY** |
| Approx. USD | **≈$15.55** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

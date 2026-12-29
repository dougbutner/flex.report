# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-29 20:33 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$8,936** |
| **EASY price** | **$0.0156** (≈11.91 XPR) |
| **EASY price in XUSDC** | **0.016220 XUSDC** |
| **Total EASY pools TVL** | **$351,169** |
| **Total USD backing (stables)** | **$45,326** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **975.41 EASY** (≈$15.19) in the reflection pool |
| **7d volume** | **$95,279** |
| **30d volume** | **$510,453** |
| **Flexers (holders on contract)** | **6,153** |
| **Market cap (fully circulating)** | **$327,019** |
| **Share of Alcor Proton swap volume (24h)** | **≈10.65%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $8,936 | $74,979 | **10.7%** |
| 7d | $95,279 | $895,270 | **9.6%** |
| 30d | $510,453 | $4,795,874 | **9.6%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $3,312 | $62,851 | 3,298,308 EASY | 11,488.29 XUSDC | -0.6% |
| EASY/XUSDT | $1,443 | $62,845 | 3,345,263 EASY | 10,751.85 XUSDT | +2.9% |
| EASY/XPR | $835.02 | $6,575 | 125,373 EASY | 3,536,754.65 XPR | +2.6% |
| EASY/USDC | $807.31 | $7,557 | 429,534 EASY | 867.84 USDC | +1.1% |
| EASY/METAL | $569.64 | $8,430 | 312,717 EASY | 49,707.80 METAL | -1.7% |
| EASY/XXRP | $424.06 | $8,352 | 55,873 EASY | 9,996.26 XXRP | +1.2% |
| EASY/XMD | $399.46 | $7,141 | 386,780 EASY | 1,210.95 XMD | -0.3% |
| EASY/SPUS | $313.04 | $1,265 | 41,555 EASY | 338,072.56 SPUS | -15.1% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $452.15 XMD | 2,159,634 EASY | $34,083 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,488 XUSDC | 3,298,308 EASY | $62,851 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $9,951 XPYUSD | 3,396,100 EASY | $62,836 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,459 XPAX | 3,366,038 EASY | $62,876 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,752 XUSDT | 3,345,263 EASY | $62,845 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $867.84 USDC | 429,534 EASY | $7,557 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $233.41 USDT | 199,842 EASY | $3,345 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,051,765 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,051,765 | - | - |
| **Swap volume** | $83,915 | $990,549 | $5,306,327 |
| **Spot volume** | $2,591 | $23,473 | $105,544 |
| **Swap fees** | $377.23 | $4,760 | $25,145 |
| **DAU (avg)** | ≈270 | ≈308 | ≈420 |
| **Liquidity pools** | 12,677 | - | - |
| **Spot pairs** | 1,656 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **975.41 EASY** |
| Approx. USD | **≈$15.19** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

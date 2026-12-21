# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-21 21:23 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$11,394** |
| **EASY price** | **$0.0158** (≈11.80 XPR) |
| **EASY price in XUSDC** | **0.016206 XUSDC** |
| **Total EASY pools TVL** | **$346,357** |
| **Total USD backing (stables)** | **$44,662** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **928.56 EASY** (≈$14.63) in the reflection pool |
| **7d volume** | **$135,433** |
| **30d volume** | **$496,873** |
| **Flexers (holders on contract)** | **6,124** |
| **Market cap (fully circulating)** | **$330,764** |
| **Share of Alcor Proton swap volume (24h)** | **≈8.56%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $11,394 | $121,693 | **8.6%** |
| 7d | $135,433 | $1,183,976 | **10.3%** |
| 30d | $496,873 | $4,657,632 | **9.6%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $4,433 | $63,439 | 3,299,656 EASY | 11,467.11 XUSDC | +1.2% |
| EASY/XUSDT | $1,970 | $63,444 | 3,366,397 EASY | 10,420.88 XUSDT | -2.1% |
| EASY/XXRP | $1,336 | $7,352 | 38,677 EASY | 9,000.01 XXRP | +2.4% |
| EASY/XPR | $1,162 | $5,819 | 174,960 EASY | 2,294,408.25 XPR | +3.4% |
| EASY/SPUS | $494.55 | $1,601 | 52,104 EASY | 269,656.72 SPUS | -5.7% |
| EASY/METAL | $491.47 | $2,967 | 14,051 EASY | 54,931.04 METAL | +0.0% |
| EASY/NYX | $354.48 | $2,558 | 83,374 EASY | 150,820,531.07 NYX | -6.1% |
| EASY/XMD | $189.62 | $7,199 | 418,996 EASY | 639.56 XMD | +0.2% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $461.67 XMD | 2,159,836 EASY | $34,480 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,467 XUSDC | 3,299,656 EASY | $63,439 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,711 XPYUSD | 3,347,086 EASY | $63,430 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,906 XPAX | 3,335,870 EASY | $63,448 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,421 XUSDT | 3,366,397 EASY | $63,444 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $1.64 USDC | 465,810 EASY | $7,338 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $91.93 USDT | 213,586 EASY | $3,456 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,005,483 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,005,483 | - | - |
| **Swap volume** | $133,087 | $1,319,409 | $5,154,505 |
| **Spot volume** | $3,884 | $32,915 | $97,840 |
| **Swap fees** | $522.93 | $5,554 | $24,289 |
| **DAU (avg)** | ≈314 | ≈431 | ≈450 |
| **Liquidity pools** | 12,553 | - | - |
| **Spot pairs** | 1,653 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **928.56 EASY** |
| Approx. USD | **≈$14.63** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-13 04:58 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$13,562** |
| **EASY price** | **$0.0157** (≈12.00 XPR) |
| **EASY price in XUSDC** | **0.015828 XUSDC** |
| **Total EASY pools TVL** | **$346,455** |
| **Total USD backing (stables)** | **$43,160** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,335.62 EASY** (≈$21.03) in the reflection pool |
| **7d volume** | **$90,715** |
| **30d volume** | **$454,852** |
| **Flexers (holders on contract)** | **6,109** |
| **Market cap (fully circulating)** | **$330,716** |
| **Share of Alcor Proton swap volume (24h)** | **≈4.3%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $13,562 | $302,183 | **4.3%** |
| 7d | $90,715 | $1,186,426 | **7.1%** |
| 30d | $454,852 | $3,490,515 | **11.5%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $6,035 | $63,421 | 3,338,794 EASY | 10,840.53 XUSDC | -0.8% |
| EASY/XPR | $1,419 | $9,366 | 134,734 EASY | 5,518,084.53 XPR | -0.6% |
| EASY/XUSDT | $1,240 | $63,438 | 3,377,122 EASY | 10,253.85 XUSDT | -1.2% |
| EASY/SPUS | $766.49 | $436.80 | 14,242 EASY | 900,391.52 SPUS | +0.0% |
| EASY/USDT | $647.68 | $3,323 | 208,305 EASY | 42.28 USDT | -0.6% |
| EASY/CEE | $495.55 | $442.89 | 14,452 EASY | 4,445,248.46 CEE | +153.6% |
| EASY/NYX | $415.62 | $1,504 | 48,929 EASY | 253,293,598.80 NYX | -13.0% |
| EASY/XPAX | $394.20 | $63,444 | 3,339,594 EASY | 10,887.76 XPAX | -0.9% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $450.54 XMD | 2,159,673 EASY | $34,462 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $10,841 XUSDC | 3,338,794 EASY | $63,421 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,707 XPYUSD | 3,347,375 EASY | $63,422 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,850 XPAX | 3,339,594 EASY | $63,444 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,254 XUSDT | 3,377,122 EASY | $63,438 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $11.15 USDC | 465,230 EASY | $7,338 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $42.28 USDT | 208,305 EASY | $3,323 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $908,130 | (snapshot) | (snapshot) |
| **Swap TVL** | $908,130 | - | - |
| **Swap volume** | $315,746 | $1,277,142 | $3,945,367 |
| **Spot volume** | $1,516 | $19,645 | $72,614 |
| **Swap fees** | $1,374 | $6,026 | $19,383 |
| **DAU (avg)** | ≈473 | ≈517 | ≈418 |
| **Liquidity pools** | 12,301 | - | - |
| **Spot pairs** | 1,652 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,335.62 EASY** |
| Approx. USD | **≈$21.03** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

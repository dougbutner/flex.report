# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-22 19:45 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$10,877** |
| **EASY price** | **$0.0158** (≈11.88 XPR) |
| **EASY price in XUSDC** | **0.015957 XUSDC** |
| **Total EASY pools TVL** | **$350,362** |
| **Total USD backing (stables)** | **$44,089** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,087.93 EASY** (≈$17.16) in the reflection pool |
| **7d volume** | **$127,392** |
| **30d volume** | **$501,282** |
| **Flexers (holders on contract)** | **6,125** |
| **Market cap (fully circulating)** | **$331,160** |
| **Share of Alcor Proton swap volume (24h)** | **≈7.75%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $10,877 | $129,429 | **7.8%** |
| 7d | $127,392 | $1,125,286 | **10.2%** |
| 30d | $501,282 | $4,758,192 | **9.5%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $3,562 | $63,492 | 3,325,280 EASY | 11,054.07 XUSDC | -0.7% |
| EASY/METAL | $1,907 | $4,936 | 114,252 EASY | 55,526.44 METAL | +0.1% |
| EASY/XPR | $1,058 | $5,351 | 90,218 EASY | 2,960,850.22 XPR | -1.3% |
| EASY/XUSDT | $891.41 | $63,510 | 3,378,940 EASY | 10,225.59 XUSDT | -0.6% |
| EASY/XPYUSD | $852.79 | $63,492 | 3,344,975 EASY | 10,744.77 XPYUSD | +0.6% |
| EASY/XXRP | $484.49 | $8,277 | 41,391 EASY | 10,288.35 XXRP | +0.5% |
| EASY/NYX | $390.10 | $2,791 | 89,631 EASY | 140,351,931.57 NYX | -12.6% |
| EASY/SPUS | $374.04 | $1,520 | 48,931 EASY | 287,555.17 SPUS | +15.1% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $466.32 XMD | 2,160,075 EASY | $34,530 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,054 XUSDC | 3,325,280 EASY | $63,492 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,744 XPYUSD | 3,344,975 EASY | $63,492 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,907 XPAX | 3,335,828 EASY | $63,511 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,226 XUSDT | 3,378,940 EASY | $63,510 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $224.33 USDC | 439,146 EASY | $7,149 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $93.72 USDT | 212,386 EASY | $3,443 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,017,795 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,017,795 | - | - |
| **Swap volume** | $140,306 | $1,252,678 | $5,259,474 |
| **Spot volume** | $1,921 | $32,117 | $99,328 |
| **Swap fees** | $615.44 | $5,263 | $24,721 |
| **DAU (avg)** | ≈307 | ≈413 | ≈449 |
| **Liquidity pools** | 12,574 | - | - |
| **Spot pairs** | 1,653 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,087.93 EASY** |
| Approx. USD | **≈$17.16** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-14 04:03 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$6,256** |
| **EASY price** | **$0.0156** (≈11.84 XPR) |
| **EASY price in XUSDC** | **0.016077 XUSDC** |
| **Total EASY pools TVL** | **$342,891** |
| **Total USD backing (stables)** | **$43,468** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **993.07 EASY** (≈$15.50) in the reflection pool |
| **7d volume** | **$75,451** |
| **30d volume** | **$445,716** |
| **Flexers (holders on contract)** | **6,109** |
| **Market cap (fully circulating)** | **$327,760** |
| **Share of Alcor Proton swap volume (24h)** | **≈6.04%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $6,256 | $97,269 | **6.0%** |
| 7d | $75,451 | $1,137,477 | **6.2%** |
| 30d | $445,716 | $3,554,199 | **11.1%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $2,420 | $62,958 | 3,312,853 EASY | 11,252.34 XUSDC | +1.4% |
| EASY/XUSDT | $767.82 | $62,962 | 3,362,811 EASY | 10,476.20 XUSDT | +0.8% |
| EASY/SPUS | $579.52 | $596.17 | 19,438 EASY | 676,677.22 SPUS | -40.9% |
| EASY/XPYUSD | $545.63 | $62,950 | 3,378,318 EASY | 10,223.71 XPYUSD | -1.8% |
| EASY/XPR | $391.60 | $7,650 | 132,261 EASY | 4,237,379.50 XPR | -1.3% |
| EASY/XXRP | $240.22 | $6,099 | 48,173 EASY | 6,817.91 XXRP | -0.6% |
| EASY/XMD | $200.38 | $34,157 | 2,159,463 EASY | 481.76 XMD | +1.3% |
| EASY/NYX | $184.13 | $1,649 | 53,881 EASY | 229,869,145.19 NYX | -20.9% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $453.00 XMD | 2,159,463 EASY | $34,157 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,252 XUSDC | 3,312,853 EASY | $62,958 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,223 XPYUSD | 3,378,318 EASY | $62,950 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,904 XPAX | 3,336,114 EASY | $62,973 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,476 XUSDT | 3,362,811 EASY | $62,962 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $114.57 USDC | 458,506 EASY | $7,271 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $40.07 USDT | 208,520 EASY | $3,295 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $938,864 | (snapshot) | (snapshot) |
| **Swap TVL** | $938,864 | - | - |
| **Swap volume** | $103,525 | $1,212,928 | $3,999,914 |
| **Spot volume** | $438.34 | $17,825 | $71,793 |
| **Swap fees** | $405.96 | $5,631 | $19,557 |
| **DAU (avg)** | ≈445 | ≈519 | ≈423 |
| **Liquidity pools** | 12,362 | - | - |
| **Spot pairs** | 1,652 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **993.07 EASY** |
| Approx. USD | **≈$15.50** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

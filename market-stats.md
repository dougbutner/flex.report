# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-11 06:17 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$12,325** |
| **EASY price** | **$0.0158** (≈11.32 XPR) |
| **EASY price in XUSDC** | **0.015864 XUSDC** |
| **Total EASY pools TVL** | **$345,787** |
| **Total USD backing (stables)** | **$44,281** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **995.23 EASY** (≈$15.76) in the reflection pool |
| **7d volume** | **$145,032** |
| **30d volume** | **$462,870** |
| **Flexers (holders on contract)** | **6,102** |
| **Market cap (fully circulating)** | **$332,580** |
| **Share of Alcor Proton swap volume (24h)** | **≈6.07%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $12,325 | $190,570 | **6.1%** |
| 7d | $145,032 | $1,197,439 | **10.8%** |
| 30d | $462,870 | $3,121,549 | **12.9%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $4,665 | $63,716 | 3,335,028 EASY | 10,898.28 XUSDC | -3.7% |
| EASY/XPR | $2,438 | $9,067 | 40,778 EASY | 6,018,238.23 XPR | -5.2% |
| EASY/XUSDT | $1,701 | $63,734 | 3,364,684 EASY | 10,447.06 XUSDT | -2.5% |
| EASY/XPYUSD | $873.52 | $63,718 | 3,337,894 EASY | 10,856.32 XPYUSD | -2.5% |
| EASY/METAL | $558.74 | $82.07 | 894 EASY | 868.65 METAL | +10.6% |
| EASY/XMD | $343.73 | $34,664 | 2,159,614 EASY | 478.97 XMD | -3.5% |
| EASY/XXRP | $282.90 | $6,067 | 29,693 EASY | 7,179.31 XXRP | +0.8% |
| EASY/CEE | $239.58 | $713.29 | 22,827 EASY | 2,806,181.43 CEE | +0.0% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $461.83 XMD | 2,159,614 EASY | $34,664 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $10,898 XUSDC | 3,335,028 EASY | $63,716 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,856 XPYUSD | 3,337,894 EASY | $63,718 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $11,459 XPAX | 3,301,234 EASY | $63,741 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,447 XUSDT | 3,364,684 EASY | $63,734 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $112.42 USDC | 459,326 EASY | $7,387 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $40.12 USDT | 208,127 EASY | $3,336 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $961,723 | (snapshot) | (snapshot) |
| **Swap TVL** | $961,723 | - | - |
| **Swap volume** | $202,895 | $1,342,471 | $3,584,419 |
| **Spot volume** | $3,592 | $33,921 | $72,463 |
| **Swap fees** | $992.53 | $6,774 | $18,017 |
| **DAU (avg)** | ≈916 | ≈528 | ≈408 |
| **Liquidity pools** | 12,259 | - | - |
| **Spot pairs** | 1,652 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **995.23 EASY** |
| Approx. USD | **≈$15.76** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

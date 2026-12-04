# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-04 16:38 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$39,810** |
| **EASY price** | **$0.0168** (≈9.32 XPR) |
| **EASY price in XUSDC** | **0.016959 XUSDC** |
| **Total EASY pools TVL** | **$368,396** |
| **Total USD backing (stables)** | **$51,586** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,686.93 EASY** (≈$28.36) in the reflection pool |
| **7d volume** | **$133,778** |
| **30d volume** | **$403,321** |
| **Flexers (holders on contract)** | **6,085** |
| **Market cap (fully circulating)** | **$352,990** |
| **Share of Alcor Proton swap volume (24h)** | **≈12.55%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $39,810 | $277,431 | **12.6%** |
| 7d | $133,778 | $1,125,921 | **10.6%** |
| 30d | $403,321 | $2,295,828 | **14.9%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $15,421 | $66,914 | 3,225,535 EASY | 12,695.47 XUSDC | -3.8% |
| EASY/METAL | $6,939 | $3,582 | 202,989 EASY | 1,719.80 METAL | +0.3% |
| EASY/XUSDT | $4,876 | $66,919 | 3,257,094 EASY | 12,170.27 XUSDT | +0.1% |
| EASY/XPR | $2,736 | $8,840 | 313,313 EASY | 1,980,823.36 XPR | +3.3% |
| EASY/USDC | $2,334 | $8,971 | 459,095 EASY | 1,253.69 USDC | +0.6% |
| EASY/XXLM | $1,447 | $716.82 | 14,190 EASY | 4,298.97 XXLM | +1.2% |
| EASY/XMD | $1,214 | $7,665 | 454,393 EASY | 27.99 XMD | -2.7% |
| EASY/XXRP | $1,202 | $9,041 | 341 EASY | 11,219.26 XXRP | +5.9% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $480.52 XMD | 2,158,617 EASY | $36,765 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $12,695 XUSDC | 3,225,535 EASY | $66,914 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $12,557 XPYUSD | 3,233,852 EASY | $66,914 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $12,266 XPAX | 3,252,627 EASY | $66,939 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $12,170 XUSDT | 3,257,094 EASY | $66,919 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $1,254 USDC | 459,095 EASY | $8,971 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $91.48 USDT | 201,825 EASY | $3,484 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,014,888 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,014,888 | - | - |
| **Swap volume** | $317,241 | $1,259,699 | $2,699,150 |
| **Spot volume** | $3,780 | $14,379 | $73,155 |
| **Swap fees** | $1,644 | $6,253 | $13,609 |
| **DAU (avg)** | ≈465 | ≈429 | ≈353 |
| **Liquidity pools** | 12,089 | - | - |
| **Spot pairs** | 1,650 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,686.93 EASY** |
| Approx. USD | **≈$28.36** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-18 17:57 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$10,747** |
| **EASY price** | **$0.0158** (≈11.66 XPR) |
| **EASY price in XUSDC** | **0.016101 XUSDC** |
| **Total EASY pools TVL** | **$346,603** |
| **Total USD backing (stables)** | **$45,185** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,029.77 EASY** (≈$16.28) in the reflection pool |
| **7d volume** | **$110,494** |
| **30d volume** | **$485,510** |
| **Flexers (holders on contract)** | **6,117** |
| **Market cap (fully circulating)** | **$332,047** |
| **Share of Alcor Proton swap volume (24h)** | **≈9.32%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $10,747 | $104,529 | **9.3%** |
| 7d | $110,494 | $1,350,859 | **7.6%** |
| 30d | $485,510 | $4,352,933 | **10.0%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $3,197 | $63,636 | 3,310,683 EASY | 11,288.23 XUSDC | +0.7% |
| EASY/XPR | $1,604 | $4,240 | 56,439 EASY | 2,467,360.86 XPR | +2.7% |
| EASY/USDT | $1,205 | $3,426 | 191,749 EASY | 394.62 USDT | +1.2% |
| EASY/XUSDT | $852.52 | $63,646 | 3,336,774 EASY | 10,885.96 XUSDT | +0.6% |
| EASY/SPUS | $695.03 | $1,324 | 42,262 EASY | 318,431.07 SPUS | -12.6% |
| EASY/METAL | $653.12 | $3,691 | 25,621 EASY | 49,544.51 METAL | -0.6% |
| EASY/BEE | $379.36 | $315.34 | 6,346 EASY | 137,507,854,848.36 BEE | +15.5% |
| EASY/XMD | $363.59 | $7,253 | 437,199 EASY | 350.38 XMD | +0.5% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $469.32 XMD | 2,159,444 EASY | $34,614 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,288 XUSDC | 3,310,683 EASY | $63,636 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,776 XPYUSD | 3,342,953 EASY | $63,634 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,903 XPAX | 3,335,930 EASY | $63,650 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,886 XUSDT | 3,336,774 EASY | $63,646 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $125.22 USDC | 457,839 EASY | $7,364 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $394.62 USDT | 191,749 EASY | $3,426 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,002,710 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,002,710 | - | - |
| **Swap volume** | $115,275 | $1,461,353 | $4,838,443 |
| **Spot volume** | $2,819 | $21,005 | $87,166 |
| **Swap fees** | $540.22 | $6,389 | $23,082 |
| **DAU (avg)** | ≈315 | ≈494 | ≈452 |
| **Liquidity pools** | 12,525 | - | - |
| **Spot pairs** | 1,653 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,029.77 EASY** |
| Approx. USD | **≈$16.28** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-23 19:24 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$16,578** |
| **EASY price** | **$0.0157** (≈11.88 XPR) |
| **EASY price in XUSDC** | **0.015988 XUSDC** |
| **Total EASY pools TVL** | **$351,222** |
| **Total USD backing (stables)** | **$44,722** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **1,163.69 EASY** (≈$18.32) in the reflection pool |
| **7d volume** | **$116,508** |
| **30d volume** | **$504,152** |
| **Flexers (holders on contract)** | **6,146** |
| **Market cap (fully circulating)** | **$330,575** |
| **Share of Alcor Proton swap volume (24h)** | **≈11.0%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $16,578 | $134,163 | **11.0%** |
| 7d | $116,508 | $1,017,514 | **10.3%** |
| 30d | $504,152 | $4,817,503 | **9.5%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $5,446 | $63,400 | 3,322,099 EASY | 11,104.66 XUSDC | +0.2% |
| EASY/XPR | $2,109 | $5,159 | 94,815 EASY | 2,767,038.47 XPR | +0.2% |
| EASY/METAL | $1,798 | $5,726 | 113,950 EASY | 55,491.41 METAL | -1.9% |
| EASY/USDT | $1,753 | $3,587 | 201,737 EASY | 411.28 USDT | +2.8% |
| EASY/XMD | $917.52 | $7,202 | 418,071 EASY | 653.27 XMD | +0.3% |
| EASY/XUSDT | $896.22 | $63,416 | 3,381,186 EASY | 10,190.98 XUSDT | -0.1% |
| EASY/XXRP | $658.25 | $8,580 | 51,665 EASY | 10,081.13 XXRP | -1.1% |
| EASY/USDC | $605.63 | $7,142 | 450,818 EASY | 45.19 USDC | +0.9% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $464.80 XMD | 2,160,061 EASY | $34,468 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,105 XUSDC | 3,322,099 EASY | $63,400 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $11,079 XPYUSD | 3,323,878 EASY | $63,402 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,783 XPAX | 3,343,604 EASY | $63,417 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,191 XUSDT | 3,381,186 EASY | $63,416 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $45.19 USDC | 450,818 EASY | $7,142 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $411.28 USDT | 201,737 EASY | $3,587 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,050,732 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,050,732 | - | - |
| **Swap volume** | $150,741 | $1,134,023 | $5,321,655 |
| **Spot volume** | $3,795 | $31,714 | $93,377 |
| **Swap fees** | $632.65 | $4,754 | $24,893 |
| **DAU (avg)** | ≈306 | ≈387 | ≈449 |
| **Liquidity pools** | 12,591 | - | - |
| **Spot pairs** | 1,653 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **1,163.69 EASY** |
| Approx. USD | **≈$18.32** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

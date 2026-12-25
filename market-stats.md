# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-25 19:08 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$9,830** |
| **EASY price** | **$0.0157** (≈11.88 XPR) |
| **EASY price in XUSDC** | **0.016137 XUSDC** |
| **Total EASY pools TVL** | **$351,128** |
| **Total USD backing (stables)** | **$45,604** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **2,531.51 EASY** (≈$39.79) in the reflection pool |
| **7d volume** | **$103,439** |
| **30d volume** | **$509,808** |
| **Flexers (holders on contract)** | **6,148** |
| **Market cap (fully circulating)** | **$330,038** |
| **Share of Alcor Proton swap volume (24h)** | **≈5.57%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $9,830 | $166,738 | **5.6%** |
| 7d | $103,439 | $966,251 | **9.7%** |
| 30d | $509,808 | $4,921,395 | **9.4%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $2,893 | $63,389 | 3,309,796 EASY | 11,372.39 XUSDC | +1.8% |
| EASY/XPR | $2,094 | $5,265 | 80,291 EASY | 3,026,248.63 XPR | -0.7% |
| EASY/USDT | $1,368 | $3,382 | 202,230 EASY | 203.64 USDT | -2.6% |
| EASY/XXRP | $595.31 | $9,011 | 120,574 EASY | 8,738.13 XXRP | -2.0% |
| EASY/XUSDT | $462.89 | $63,327 | 3,369,438 EASY | 10,372.96 XUSDT | -0.1% |
| EASY/SPUS | $370.96 | $1,305 | 41,938 EASY | 335,064.34 SPUS | +25.7% |
| EASY/METAL | $344.32 | $5,691 | 104,801 EASY | 57,797.42 METAL | +2.2% |
| EASY/USDC | $322.56 | $7,058 | 381,613 EASY | 1,060.55 USDC | -0.3% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $469.57 XMD | 2,159,921 EASY | $34,415 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,372 XUSDC | 3,309,796 EASY | $63,389 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,892 XPYUSD | 3,335,635 EASY | $63,315 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,753 XPAX | 3,344,951 EASY | $63,323 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,373 XUSDT | 3,369,438 EASY | $63,327 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $1,061 USDC | 381,613 EASY | $7,058 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $203.64 USDT | 202,230 EASY | $3,382 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,071,185 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,071,185 | - | - |
| **Swap volume** | $176,569 | $1,069,690 | $5,431,203 |
| **Spot volume** | $3,727 | $26,778 | $98,967 |
| **Swap fees** | $1,164 | $4,849 | $25,616 |
| **DAU (avg)** | ≈316 | ≈312 | ≈442 |
| **Liquidity pools** | 12,628 | - | - |
| **Spot pairs** | 1,653 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **2,531.51 EASY** |
| Approx. USD | **≈$39.79** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

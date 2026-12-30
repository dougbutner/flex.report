# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-30 19:59 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$11,041** |
| **EASY price** | **$0.0154** (≈11.87 XPR) |
| **EASY price in XUSDC** | **0.016142 XUSDC** |
| **Total EASY pools TVL** | **$348,730** |
| **Total USD backing (stables)** | **$45,116** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **996.73 EASY** (≈$15.39) in the reflection pool |
| **7d volume** | **$90,833** |
| **30d volume** | **$507,781** |
| **Flexers (holders on contract)** | **6,153** |
| **Market cap (fully circulating)** | **$324,352** |
| **Share of Alcor Proton swap volume (24h)** | **≈15.36%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $11,041 | $60,816 | **15.4%** |
| 7d | $90,833 | $842,170 | **9.7%** |
| 30d | $507,781 | $4,767,770 | **9.6%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $4,327 | $62,425 | 3,306,240 EASY | 11,359.32 XUSDC | -0.8% |
| EASY/XUSDT | $3,061 | $62,414 | 3,380,440 EASY | 10,202.44 XUSDT | -2.1% |
| EASY/METAL | $876.38 | $8,420 | 314,211 EASY | 49,492.63 METAL | -0.2% |
| EASY/USDC | $825.16 | $7,489 | 407,147 EASY | 1,200.36 USDC | +0.9% |
| EASY/XPR | $559.20 | $6,560 | 116,402 EASY | 3,659,499.35 XPR | -0.9% |
| EASY/XXRP | $412.12 | $8,275 | 45,991 EASY | 10,194.05 XXRP | +1.6% |
| EASY/XPYUSD | $203.76 | $62,404 | 3,391,935 EASY | 10,014.59 XPYUSD | +0.3% |
| EASY/USDT | $191.59 | $3,317 | 195,140 EASY | 303.50 USDT | +0.5% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $453.47 XMD | 2,159,731 EASY | $33,811 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,359 XUSDC | 3,306,240 EASY | $62,425 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,015 XPYUSD | 3,391,935 EASY | $62,404 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,465 XPAX | 3,366,059 EASY | $62,455 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,202 XUSDT | 3,380,440 EASY | $62,414 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $1,200 USDC | 407,147 EASY | $7,489 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $303.50 USDT | 195,140 EASY | $3,318 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,049,614 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,049,614 | - | - |
| **Swap volume** | $71,856 | $933,002 | $5,275,551 |
| **Spot volume** | $1,793 | $21,900 | $106,345 |
| **Swap fees** | $274.33 | $4,484 | $24,985 |
| **DAU (avg)** | ≈265 | ≈302 | ≈418 |
| **Liquidity pools** | 12,686 | - | - |
| **Spot pairs** | 1,656 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **996.73 EASY** |
| Approx. USD | **≈$15.39** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

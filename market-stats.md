# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-17 18:09 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$28,009** |
| **EASY price** | **$0.0158** (≈11.94 XPR) |
| **EASY price in XUSDC** | **0.015959 XUSDC** |
| **Total EASY pools TVL** | **$347,191** |
| **Total USD backing (stables)** | **$44,390** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **973.01 EASY** (≈$15.38) in the reflection pool |
| **7d volume** | **$114,836** |
| **30d volume** | **$488,487** |
| **Flexers (holders on contract)** | **6,117** |
| **Market cap (fully circulating)** | **$332,034** |
| **Share of Alcor Proton swap volume (24h)** | **≈9.41%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $28,009 | $269,639 | **9.4%** |
| 7d | $114,836 | $1,436,914 | **7.4%** |
| 30d | $488,487 | $4,268,535 | **10.3%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $9,533 | $63,630 | 3,324,743 EASY | 11,061.82 XUSDC | +0.4% |
| EASY/XPR | $3,772 | $4,145 | 21,743 EASY | 2,870,002.93 XPR | +1.2% |
| EASY/USDT | $3,514 | $3,416 | 203,558 EASY | 197.54 USDT | -0.3% |
| EASY/SPUS | $3,008 | $1,258 | 39,561 EASY | 340,921.53 SPUS | +107.5% |
| EASY/XUSDT | $1,586 | $63,644 | 3,346,899 EASY | 10,725.63 XUSDT | +0.5% |
| EASY/METAL | $1,075 | $3,993 | 23,638 EASY | 49,921.58 METAL | -2.9% |
| EASY/NYX | $964.83 | $2,250 | 71,684 EASY | 172,754,485.13 NYX | -13.1% |
| EASY/XPYUSD | $845.16 | $63,632 | 3,343,992 EASY | 10,760.17 XPYUSD | +1.6% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $478.74 XMD | 2,159,551 EASY | $34,624 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,062 XUSDC | 3,324,743 EASY | $63,630 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,760 XPYUSD | 3,343,992 EASY | $63,632 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,901 XPAX | 3,336,051 EASY | $63,648 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,726 XUSDT | 3,346,899 EASY | $63,644 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $253.23 USDC | 449,744 EASY | $7,364 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $197.54 USDT | 203,558 EASY | $3,416 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $994,625 | (snapshot) | (snapshot) |
| **Swap TVL** | $994,625 | - | - |
| **Swap volume** | $297,648 | $1,551,750 | $4,757,021 |
| **Spot volume** | $9,066 | $22,579 | $85,234 |
| **Swap fees** | $1,231 | $6,781 | $22,725 |
| **DAU (avg)** | ≈622 | ≈547 | ≈443 |
| **Liquidity pools** | 12,503 | - | - |
| **Spot pairs** | 1,652 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **973.01 EASY** |
| Approx. USD | **≈$15.38** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

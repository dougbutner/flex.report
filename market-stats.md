# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-08 23:51 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$7,639** |
| **EASY price** | **$0.0162** (≈10.83 XPR) |
| **EASY price in XUSDC** | **0.016307 XUSDC** |
| **Total EASY pools TVL** | **$359,056** |
| **Total USD backing (stables)** | **$46,582** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **973.74 EASY** (≈$15.75) in the reflection pool |
| **7d volume** | **$169,741** |
| **30d volume** | **$464,637** |
| **Flexers (holders on contract)** | **6,099** |
| **Market cap (fully circulating)** | **$339,591** |
| **Share of Alcor Proton swap volume (24h)** | **≈7.71%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $7,639 | $91,377 | **7.7%** |
| 7d | $169,741 | $1,124,799 | **13.1%** |
| 30d | $464,637 | $2,803,084 | **14.2%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $2,796 | $64,826 | 3,289,080 EASY | 11,638.46 XUSDC | -2.3% |
| EASY/XUSDT | $1,245 | $64,840 | 3,309,472 EASY | 11,322.61 XUSDT | +1.0% |
| EASY/XPR | $1,097 | $12,017 | 157,722 EASY | 6,339,839.30 XPR | -3.0% |
| EASY/XXRP | $584.43 | $8,055 | 26,999 EASY | 9,615.42 XXRP | -3.0% |
| EASY/XPYUSD | $522.53 | $64,828 | 3,304,075 EASY | 11,397.65 XPYUSD | -1.1% |
| EASY/METAL | $487.67 | $3,113 | 144,407 EASY | 8,777.12 METAL | -1.1% |
| EASY/USDC | $260.32 | $7,533 | 460,492 EASY | 86.20 USDC | -0.1% |
| EASY/XPAX | $220.62 | $64,844 | 3,291,710 EASY | 11,657.16 XPAX | -0.1% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $465.81 XMD | 2,159,217 EASY | $35,382 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,638 XUSDC | 3,289,080 EASY | $64,826 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $11,398 XPYUSD | 3,304,075 EASY | $64,828 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $11,614 XPAX | 3,291,710 EASY | $64,844 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $11,323 XUSDT | 3,309,472 EASY | $64,840 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $86.20 USDC | 460,492 EASY | $7,533 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $41.63 USDT | 208,028 EASY | $3,406 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $967,431 | (snapshot) | (snapshot) |
| **Swap TVL** | $967,431 | - | - |
| **Swap volume** | $99,016 | $1,294,540 | $3,267,721 |
| **Spot volume** | $3,992 | $31,335 | $84,061 |
| **Swap fees** | $458.60 | $6,717 | $16,472 |
| **DAU (avg)** | ≈431 | ≈452 | ≈377 |
| **Liquidity pools** | 12,167 | - | - |
| **Spot pairs** | 1,650 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **973.74 EASY** |
| Approx. USD | **≈$15.75** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

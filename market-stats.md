# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-06 21:01 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$13,727** |
| **EASY price** | **$0.0162** (≈10.76 XPR) |
| **EASY price in XUSDC** | **0.016343 XUSDC** |
| **Total EASY pools TVL** | **$356,474** |
| **Total USD backing (stables)** | **$46,664** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **996.75 EASY** (≈$16.13) in the reflection pool |
| **7d volume** | **$177,775** |
| **30d volume** | **$454,033** |
| **Flexers (holders on contract)** | **6,094** |
| **Market cap (fully circulating)** | **$339,916** |
| **Share of Alcor Proton swap volume (24h)** | **≈10.49%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $13,727 | $117,120 | **10.5%** |
| 7d | $177,775 | $1,285,193 | **12.2%** |
| 30d | $454,033 | $2,678,151 | **14.5%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $5,581 | $64,876 | 3,285,799 EASY | 11,690.97 XUSDC | +0.7% |
| EASY/XPR | $2,229 | $12,038 | 193,460 EASY | 5,923,467.07 XPR | +0.8% |
| EASY/XUSDT | $2,018 | $64,890 | 3,301,321 EASY | 11,452.82 XUSDT | +3.4% |
| EASY/USDC | $1,016 | $7,545 | 465,945 EASY | 2.74 USDC | -4.2% |
| EASY/XPAX | $690.73 | $64,854 | 3,291,749 EASY | 11,656.28 XPAX | +0.5% |
| EASY/METAL | $428.22 | $2,378 | 140,404 EASY | 1,219.68 METAL | +0.1% |
| EASY/XXLM | $361.94 | $17.35 | 378 EASY | 92.99 XXLM | -10.9% |
| EASY/XPYUSD | $342.91 | $64,878 | 3,301,669 EASY | 11,435.71 XPYUSD | -0.2% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $462.84 XMD | 2,159,168 EASY | $35,412 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,691 XUSDC | 3,285,799 EASY | $64,876 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $11,435 XPYUSD | 3,301,669 EASY | $64,878 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $11,572 XPAX | 3,291,749 EASY | $64,854 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $11,453 XUSDT | 3,301,321 EASY | $64,890 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $2.74 USDC | 465,945 EASY | $7,545 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $39.83 USDT | 204,935 EASY | $3,357 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $932,041 | (snapshot) | (snapshot) |
| **Swap TVL** | $932,041 | - | - |
| **Swap volume** | $130,847 | $1,462,968 | $3,132,183 |
| **Spot volume** | $3,377 | $28,466 | $90,274 |
| **Swap fees** | $635.08 | $7,710 | $15,928 |
| **DAU (avg)** | ≈430 | ≈435 | ≈367 |
| **Liquidity pools** | 12,125 | - | - |
| **Spot pairs** | 1,650 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **996.75 EASY** |
| Approx. USD | **≈$16.13** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

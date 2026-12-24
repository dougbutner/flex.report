# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-24 19:19 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$16,955** |
| **EASY price** | **$0.0157** (≈12.01 XPR) |
| **EASY price in XUSDC** | **0.015850 XUSDC** |
| **Total EASY pools TVL** | **$350,655** |
| **Total USD backing (stables)** | **$45,508** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **2,352.53 EASY** (≈$36.93) in the reflection pool |
| **7d volume** | **$106,205** |
| **30d volume** | **$511,734** |
| **Flexers (holders on contract)** | **6,147** |
| **Market cap (fully circulating)** | **$329,642** |
| **Share of Alcor Proton swap volume (24h)** | **≈10.07%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $16,955 | $151,457 | **10.1%** |
| 7d | $106,205 | $910,648 | **10.4%** |
| 30d | $511,734 | $4,862,826 | **9.5%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $5,359 | $63,249 | 3,336,529 EASY | 10,874.83 XUSDC | -0.7% |
| EASY/XUSDT | $2,366 | $63,264 | 3,368,289 EASY | 10,390.74 XUSDT | +0.6% |
| EASY/XPR | $1,920 | $5,117 | 89,337 EASY | 2,841,424.45 XPR | -0.6% |
| EASY/USDC | $1,482 | $7,101 | 382,214 EASY | 1,101.78 USDC | +1.3% |
| EASY/METAL | $1,187 | $5,698 | 118,354 EASY | 54,589.99 METAL | -1.1% |
| EASY/XXRP | $1,114 | $8,874 | 93,491 EASY | 9,256.10 XXRP | -3.4% |
| EASY/USDT | $1,044 | $3,547 | 186,700 EASY | 616.32 USDT | +1.3% |
| EASY/SPUS | $629.63 | $1,422 | 46,129 EASY | 304,755.31 SPUS | +2.7% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $470.28 XMD | 2,160,186 EASY | $34,379 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $10,875 XUSDC | 3,336,529 EASY | $63,249 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,888 XPYUSD | 3,335,692 EASY | $63,249 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,740 XPAX | 3,344,987 EASY | $63,247 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,391 XUSDT | 3,368,289 EASY | $63,264 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $1,102 USDC | 382,214 EASY | $7,101 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $616.32 USDT | 186,700 EASY | $3,547 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,069,391 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,069,391 | - | - |
| **Swap volume** | $168,412 | $1,016,852 | $5,374,560 |
| **Spot volume** | $3,167 | $25,790 | $95,926 |
| **Swap fees** | $704.66 | $4,269 | $25,041 |
| **DAU (avg)** | ≈323 | ≈346 | ≈446 |
| **Liquidity pools** | 12,600 | - | - |
| **Spot pairs** | 1,653 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **2,352.53 EASY** |
| Approx. USD | **≈$36.93** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

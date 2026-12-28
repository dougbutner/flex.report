# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-28 23:07 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$17,051** |
| **EASY price** | **$0.0155** (≈11.85 XPR) |
| **EASY price in XUSDC** | **0.016124 XUSDC** |
| **Total EASY pools TVL** | **$346,068** |
| **Total USD backing (stables)** | **$44,589** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **943.54 EASY** (≈$14.60) in the reflection pool |
| **7d volume** | **$96,699** |
| **30d volume** | **$513,317** |
| **Flexers (holders on contract)** | **6,152** |
| **Market cap (fully circulating)** | **$324,959** |
| **Share of Alcor Proton swap volume (24h)** | **≈14.35%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $17,051 | $101,732 | **14.3%** |
| 7d | $96,699 | $950,981 | **9.2%** |
| 30d | $513,317 | $4,859,073 | **9.6%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $6,757 | $62,521 | 3,308,100 EASY | 11,331.06 XUSDC | -0.4% |
| EASY/XPYUSD | $1,939 | $62,503 | 3,397,736 EASY | 9,925.94 XPYUSD | -3.3% |
| EASY/XPR | $1,824 | $6,518 | 85,177 EASY | 3,980,725.35 XPR | -0.8% |
| EASY/XMD | $1,491 | $7,157 | 370,961 EASY | 1,474.18 XMD | +0.5% |
| EASY/XUSDT | $1,372 | $62,512 | 3,377,294 EASY | 10,251.46 XUSDT | -0.8% |
| EASY/XXRP | $775.10 | $8,547 | 62,670 EASY | 9,859.93 XXRP | +2.1% |
| EASY/METAL | $773.46 | $4,764 | 66,503 EASY | 51,325.42 METAL | +0.6% |
| EASY/USDC | $552.02 | $7,529 | 449,957 EASY | 566.50 USDC | -3.2% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $472.53 XMD | 2,159,917 EASY | $33,896 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,331 XUSDC | 3,308,100 EASY | $62,521 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $9,926 XPYUSD | 3,397,736 EASY | $62,503 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,531 XPAX | 3,361,798 EASY | $62,552 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,251 XUSDT | 3,377,294 EASY | $62,512 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $566.50 USDC | 449,957 EASY | $7,529 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $89.84 USDT | 209,497 EASY | $3,332 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,050,145 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,050,145 | - | - |
| **Swap volume** | $118,783 | $1,047,680 | $5,372,390 |
| **Spot volume** | $1,647 | $22,964 | $105,214 |
| **Swap fees** | $526.58 | $5,009 | $25,448 |
| **DAU (avg)** | ≈309 | ≈308 | ≈425 |
| **Liquidity pools** | 12,647 | - | - |
| **Spot pairs** | 1,656 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **943.54 EASY** |
| Approx. USD | **≈$14.60** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

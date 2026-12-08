# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-08 02:42 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$12,081** |
| **EASY price** | **$0.0163** (≈10.52 XPR) |
| **EASY price in XUSDC** | **0.016443 XUSDC** |
| **Total EASY pools TVL** | **$360,373** |
| **Total USD backing (stables)** | **$46,960** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **968.41 EASY** (≈$15.75) in the reflection pool |
| **7d volume** | **$181,644** |
| **30d volume** | **$457,729** |
| **Flexers (holders on contract)** | **6,095** |
| **Market cap (fully circulating)** | **$341,520** |
| **Share of Alcor Proton swap volume (24h)** | **≈9.64%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $12,081 | $113,232 | **9.6%** |
| 7d | $181,644 | $1,323,617 | **12.1%** |
| 30d | $457,729 | $2,723,179 | **14.4%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $4,523 | $65,129 | 3,275,755 EASY | 11,855.39 XUSDC | -0.2% |
| EASY/XPR | $2,155 | $12,304 | 196,728 EASY | 5,891,205.77 XPR | +1.6% |
| EASY/XUSDT | $1,448 | $65,148 | 3,327,231 EASY | 11,037.36 XUSDT | +0.7% |
| EASY/USDC | $965.47 | $7,569 | 453,420 EASY | 194.73 USDC | +3.2% |
| EASY/XMD | $716.77 | $7,481 | 458,871 EASY | 19.00 XMD | +0.9% |
| EASY/METAL | $552.33 | $3,129 | 143,215 EASY | 8,932.38 METAL | -0.7% |
| EASY/XXRP | $451.28 | $9,760 | 11,174 EASY | 12,100.85 XXRP | -0.2% |
| EASY/XPYUSD | $437.86 | $65,130 | 3,285,550 EASY | 11,698.51 XPYUSD | +1.0% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $474.71 XMD | 2,159,087 EASY | $35,588 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,855 XUSDC | 3,275,755 EASY | $65,129 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $11,698 XPYUSD | 3,285,550 EASY | $65,130 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $11,631 XPAX | 3,291,369 EASY | $65,158 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $11,037 XUSDT | 3,327,231 EASY | $65,148 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $194.73 USDC | 453,420 EASY | $7,569 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $44.02 USDT | 207,819 EASY | $3,424 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $972,732 | (snapshot) | (snapshot) |
| **Swap TVL** | $972,732 | - | - |
| **Swap volume** | $125,313 | $1,505,262 | $3,180,908 |
| **Spot volume** | $2,433 | $30,096 | $89,174 |
| **Swap fees** | $565.37 | $7,927 | $16,082 |
| **DAU (avg)** | ≈442 | ≈452 | ≈377 |
| **Liquidity pools** | 12,146 | - | - |
| **Spot pairs** | 1,650 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **968.41 EASY** |
| Approx. USD | **≈$15.75** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

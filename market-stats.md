# Market Stats

![Market Stats](assets/heroes/market-stats.png)

Live pulse of EASY on XPR Alcor: liquidity, volume, and pending holder rewards.

*Last updated: 2026-12-20 17:34 UTC · Sources: [Alcor API](https://api.alcor.exchange/) (`proton.alcor.exchange/api/v2`) + `mon3y` chain tables*

## At a glance

| | |
| --- | --- |
| **24h volume (all EASY pools)** | **$24,317** |
| **EASY price** | **$0.0158** (≈11.93 XPR) |
| **EASY price in XUSDC** | **0.016057 XUSDC** |
| **Total EASY pools TVL** | **$348,884** |
| **Total USD backing (stables)** | **$44,569** (XMD + XUSDC + XPYUSD + XPAX + XUSDT + USDC + USDT sides) |
| **Pending holder rewards** | **2,699.27 EASY** (≈$42.56) in the reflection pool |
| **7d volume** | **$131,498** |
| **30d volume** | **$496,900** |
| **Flexers (holders on contract)** | **6,119** |
| **Market cap (fully circulating)** | **$331,107** |
| **Share of Alcor Proton swap volume (24h)** | **≈14.5%** |

## Volume

EASY pool volume is the sum of `volumeUSD24` / `volumeUSDWeek` / `volumeUSDMonth` across every Alcor swap pool where one side is `EASY@mon3y`.

**Share** = EASY volume ÷ Alcor Proton **swap** volume for the **same window** (`analytics/global` resolutions `1D` / `1W` / `1M`). That answers: *how much of Alcor’s swap tape is EASY?*

| Window | EASY pools | Rest of Alcor swap | EASY share |
| --- | ---: | ---: | ---: |
| 24h | $24,317 | $143,392 | **14.5%** |
| 7d | $131,498 | $1,204,313 | **9.8%** |
| 30d | $496,900 | $4,547,752 | **9.8%** |

![EASY share of Alcor Proton swap volume](assets/market-easy-share.png)

![Top EASY pools by 24h volume](assets/market-easy-pools-24h.png)

### Top EASY pools (24h)

| Pool | 24h volume | TVL | EASY in pool | Other side | 24h Δ |
| --- | ---: | ---: | ---: | ---: | ---: |
| EASY/XUSDC | $8,563 | $63,489 | 3,315,075 EASY | 11,220.12 XUSDC | -1.3% |
| EASY/XPR | $3,454 | $5,710 | 138,415 EASY | 2,667,966.45 XPR | +1.8% |
| EASY/XUSDT | $3,131 | $63,497 | 3,346,938 EASY | 10,726.30 XUSDT | -0.2% |
| EASY/XXRP | $1,883 | $7,697 | 63,186 EASY | 8,528.29 XXRP | -0.5% |
| EASY/METAL | $1,659 | $4,211 | 20,524 EASY | 53,743.35 METAL | -1.8% |
| EASY/NYX | $1,517 | $2,410 | 77,035 EASY | 160,729,683.11 NYX | +80.3% |
| EASY/XPYUSD | $833.85 | $63,485 | 3,345,406 EASY | 10,738.08 XPYUSD | -0.0% |
| EASY/XMD | $828.90 | $7,232 | 431,610 EASY | 443.14 XMD | -0.6% |

### Stable backing (deepest pool each)

| Pool | Stable side | EASY in pool | Pool TVL |
| --- | ---: | ---: | ---: |
| [EASY/XMD](https://alcor.exchange/v/xpr/analytics/pools/4067) | $472.34 XMD | 2,159,982 EASY | $34,529 |
| [EASY/XUSDC](https://alcor.exchange/v/xpr/analytics/pools/4065) | $11,220 XUSDC | 3,315,075 EASY | $63,489 |
| [EASY/XPYUSD](https://alcor.exchange/v/xpr/analytics/pools/4068) | $10,738 XPYUSD | 3,345,406 EASY | $63,485 |
| [EASY/XPAX](https://alcor.exchange/v/xpr/analytics/pools/4070) | $10,909 XPAX | 3,335,834 EASY | $63,505 |
| [EASY/XUSDT](https://alcor.exchange/v/xpr/analytics/pools/4066) | $10,726 XUSDT | 3,346,938 EASY | $63,497 |
| [EASY/USDC](https://alcor.exchange/v/xpr/analytics/pools/11807) | $33.05 USDC | 463,824 EASY | $7,346 |
| [EASY/USDT](https://alcor.exchange/v/xpr/analytics/pools/11808) | $41.28 USDT | 210,189 EASY | $3,355 |

Trade: [alcor.exchange/v/xpr/swap](https://alcor.exchange/v/xpr/swap) · Analytics: [EASY token](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y)

## Alcor Proton (exchange-wide)

| | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| **TVL** | $1,017,257 | (snapshot) | (snapshot) |
| **Swap TVL** | $1,017,257 | - | - |
| **Swap volume** | $167,710 | $1,335,811 | $5,044,652 |
| **Spot volume** | $4,011 | $27,458 | $95,385 |
| **Swap fees** | $682.80 | $5,762 | $23,885 |
| **DAU (avg)** | ≈326 | ≈450 | ≈451 |
| **Liquidity pools** | 12,541 | - | - |
| **Spot pairs** | 1,653 | - | - |

## Holder rewards (on-chain)

| | |
| --- | --- |
| Reflection pool (`mon3y` / EASY `stat`) | **2,699.27 EASY** |
| Approx. USD | **≈$42.56** |
| How it fills | 2% transfer tax into the pool |
| How it pays | Anyone calls `distribute` → splash to flexers |

Track real bags over time on [Success Stories](our-story/success-stories.md).

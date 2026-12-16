# Tokenomics

![Tokenomics](assets/heroes/tokenomics.png)

[Get a Wallet](https://webauth.com) | [Buy EASY](https://alcor.exchange/v/xpr/swap?input=XUSDC-xtokens&output=EASY-mon3y) | [Analytics](https://alcor.exchange/v/xpr/analytics/tokens/EASY-mon3y) | [Farms](https://alcor.exchange/v/xpr/analytics?tab=farms) | [Telegram](https://t.me/flextokens)

## EASY

| | |
| --- | --- |
| **Max supply** | 21M EASY (100% minted day one into liquidity) |
| **Day-one placement** | 100% in stablecoin pools (no presale) |
| **Transfer tax** | 2% reflection (opt-out) |
| **Earn threshold** | Hold 100+ EASY. Pool needs 1,000 EASY to pay |
| **Payout smoothing** | Each `distribute` pays **61.8%** of each flexer’s share |
| **Protocol fee** | **0.3%** of the reflection pool per payout ([Legal](legal-and-terms.md)) |
| **Bridges** | Solana, Base, Optimism, BSC |

## Day-one liquidity

Fair launch: 100% of max supply into Alcor pools from $0.01-$100,000 USD(c). Every token was bought with at least $0.01 USD(c) and can be sold back into the same pools.

4,200,000 EASY into each stable pool on `hands.mon3y`:

![Day-one allocation](assets/diagrams/day-one-allocation.png)

| Pool | EASY day one | Alcor |
| --- | ---: | --- |
| EASY / XMD | 4,200,000 | [4067](https://alcor.exchange/v/xpr/analytics/pools/4067) |
| EASY / XUSDC | 4,200,000 | [4065](https://alcor.exchange/v/xpr/analytics/pools/4065) |
| EASY / XPYUSD | 4,200,000 | [4068](https://alcor.exchange/v/xpr/analytics/pools/4068) |
| EASY / XPAX | 4,200,000 | [4070](https://alcor.exchange/v/xpr/analytics/pools/4070) |
| EASY / XUSDT | 4,200,000 | [4066](https://alcor.exchange/v/xpr/analytics/pools/4066) |
| **Total** | **21,000,000** | |

Swap fees on those pools are typically 0.05%-1%.

**How those fees are used**

- **Stablecoin-side fees** → smart contract buys EASY → **98%** joins the reflection pool
- **EASY-side fees**
  - **10%** → [`invite.mon3y`](https://explorer.xprnetwork.org/account/invite.mon3y) (Welcome)
  - **25%** → Contributor Club (`reflections`)
  - **10%** → MEME buyback into locked [`glitch.mon3y`](https://explorer.xprnetwork.org/account/glitch.mon3y) through [EASY / MEME 6990](https://alcor.exchange/v/xpr/analytics/pools/6990)
  - **10%** → LOAN buyback into [`hands.mon3y`](https://explorer.xprnetwork.org/account/hands.mon3y) through [EASY / LOAN 7074](https://alcor.exchange/v/xpr/analytics/pools/7074)
  - **10%** → METAL buyback into [`hands.mon3y`](https://explorer.xprnetwork.org/account/hands.mon3y) through [EASY / METAL 5926](https://alcor.exchange/v/xpr/analytics/pools/5926)
  - **10%** → XPR buyback into [`hands.mon3y`](https://explorer.xprnetwork.org/account/hands.mon3y) through [EASY / XPR 4512](https://alcor.exchange/v/xpr/analytics/pools/4512)
  - **25%** → reflection pool on `mon3y`

![Pool fee flow](assets/diagrams/pool-fee-flow.png)

Live depth: [Market Stats](market-stats.md). Venus unlocks (one pool at a time): [Celestial Buybacks](celestial-buybacks.md).

## Flex family (all tokens)

<!-- LIVE:FLEX-TOKENOMICS -->
*Live snapshot: **2026-12-16 21:28 UTC** · Alcor + chain `stat` tables*

### Supply (all Flex tokens)

| Token | Circulating Supply | Max Supply | Price (USD) |
| --- | ---: | ---: | ---: |
| **EASY** | 21M | 21M | $0.015716 |
| **WON** | 1M | 1M | $1.563667 |
| **MEME** | 9.976T | 10T | $0.000000 |
| **GRAMS** | 1B | 1B | $117.124600 |

**MEME burned:** **0.24%** of max supply (23.879B of 10T burned; circulating 9.976T).

### Fee rates

| Token | Reflection | Burn | Team | Hold to earn | Pool to pay | Tagline |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| **EASY** | 2% | - | - | 100+ | 1,000 EASY | Take it EASY |
| **WON** | 2.2% | - | 0.8% | 1.0+ | 8 WON | We WON |
| **MEME** | 1% | 1% | - | 1M+ | 10M MEME | burns + farms |
| **GRAMS** | 1.1% | - | 0.11% | see contract | see contract | gold-backed |

### Major-token USD backing (live)

USD value of **major** counter-assets sitting in each token’s Alcor pools (not full Alcor `tvlUSD`).

| Token | Total major backing | Breakdown |
| --- | ---: | --- |
| **EASY** | **$43,714** | XMD $487.09, XUSDC $11,036, XPYUSD $10,224, XPAX $10,896, XUSDT $10,658, USDC $137.94, USDT $274.57 |
| **WON** | **$2,419** | EASY $2,346, XPR $72.73 |
| **MEME** | **$1,536** | XPR $865.61, XUSDC $205.32, EASY $464.59 |
| **GRAMS** | **$951.95** | XPAXG $951.95 |

- **EASY majors:** XMD · XUSDC · XPYUSD · XPAX · XUSDT · USDC · USDT  
- **WON majors:** EASY · XPR  
- **MEME majors:** XPR · XUSDC · EASY  
- **GRAMS majors:** XPAXG  

<!-- /LIVE:FLEX-TOKENOMICS -->

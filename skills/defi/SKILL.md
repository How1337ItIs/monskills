---
name: defi
description: DeFi protocols and composability patterns on Monad. Kuru (on-chain CLOB), Monorail (aggregator), Ambient Finance, Uniswap V3, liquid staking (aPriori, Kintsu, Fastlane), Curvance lending, and how to compose them. Use when building DeFi integrations on Monad, designing yield strategies, choosing which protocol to use, or combining protocols into something new.
---

# DeFi on Monad

## What You Probably Got Wrong

**Monad DeFi is NOT a copy-paste of Ethereum DeFi.** Yes, Uniswap V3 and Curve are deployed, but the dominant protocols are Monad-native. Kuru (on-chain CLOB), Monorail (aggregator), and three competing LST protocols create a DeFi stack unlike any other EVM chain.

**On-chain orderbooks are viable here.** On Ethereum mainnet, a CLOB is too expensive (each order costs gas). Monad's 0.4s blocks and 150M block gas limit make Kuru's central limit order book practical. This changes DeFi composition patterns — you can place limit orders, not just swap through AMMs.

**Three LSTs, not one.** aPriori (aprMON), Kintsu (sMON), Fastlane (shMON). Each feeds into DeFi differently. aprMON for yield maximizers, sMON for composable DeFi, shMON for builders needing gas abstraction and task scheduling.

**Gas cost changes the math.** A flash loan arbitrage costs < $0.001 on Monad. A leveraged yield loop costs nearly nothing per iteration. DeFi strategies that were uneconomical on Ethereum mainnet become trivially cheap here.

**Uniswap V3 addresses on Monad are NOT the same as other chains.** The factory, router, and position manager all have Monad-specific addresses. Do not use Ethereum mainnet addresses.

## The Monad DeFi Stack

```
                    +-----------------+
                    |   Curvance      |  <- Lending (97% LTV)
                    |  (multi-coll.)  |
                    +--------+--------+
                             |
                    +--------v--------+
                    | LSTs as collat. |
                    | aprMON/sMON/    |
                    | shMON           |
                    +--------+--------+
                             |
              +--------------+--------------+
              |              |              |
     +--------v---+  +------v------+  +----v-------+
     |  aPriori   |  |   Kintsu    |  |  Fastlane  |
     |  (aprMON)  |  |   (sMON)    |  |  (shMON)   |
     +--------+---+  +------+------+  +----+-------+
              |              |              |
              +--------------+--------------+
                             |
                    +--------v--------+
                    |    MON staking  |
                    +-----------------+
                             ^
                             |
              +--------------+--------------+
              |              |              |
     +--------+---+  +------+------+  +----+-------+
     |   Kuru     |  |  Monorail   |  |  Ambient   |
     |  (CLOB)    |  | (aggregator)|  |   (AMM)    |
     +--------+---+  +------+------+  +----+-------+
              |              |              |
              +--------------+--------------+
                             |
                    +--------v--------+
                    |  Uniswap V3     |
                    |  (concentrated) |
                    +-----------------+
```

## DEX Protocols

### Kuru: On-Chain Central Limit Order Book

**What it is:** The first performant CLOB on any EVM chain. Paradigm-backed ($11.6M Series A). Hybrid CLOB-AMM model that unifies all Monad liquidity.

**Two components:**

**1. Kuru CLOB** — fully on-chain orderbook
- Limit orders, market orders, stop-loss
- Maker/taker fee structure (makers often earn rebates)
- Deep liquidity for major pairs (MON/USDC, MON/WETH)
- Orders are on-chain — transparent, composable, no off-chain matching

**2. Kuru Flow** — smart aggregator
- Routes across ALL Monad liquidity: Kuru CLOB + AMMs (Ambient, Uniswap V3, etc.)
- Splits large orders across venues for best execution
- Monad-native 1inch equivalent, but CLOB-aware

**Why CLOBs matter for DeFi composability:**
- **Limit orders are a DeFi primitive on Monad.** On AMM-only chains, you need external protocols (Gelato, 1inch limit orders) for conditional execution. On Monad, the CLOB handles it natively.
- **Price discovery is more efficient.** Orderbooks provide tighter spreads than AMMs for high-volume pairs.
- **MEV dynamics change.** Orderbook matching is deterministic — reduces sandwich attack surface compared to AMM swaps.

**URL:** https://kuru.io | Docs: https://docs.kuru.io

### Monorail: DEX Aggregator

**What it is:** The best swap aggregator on Monad. Incubated by Delphi Labs.

Monorail connects to every exchange on Monad — Kuru (CLOB + AMM), Ambient Finance, Uniswap V3, and others. Routes are split and optimized for best execution.

**When to use Monorail vs Kuru Flow:**
- **Kuru Flow** is part of the Kuru ecosystem, optimized for Kuru CLOB integration
- **Monorail** is chain-wide neutral, aggregates ALL DEXes independently
- For maximum execution quality on large trades, try both and compare

**URL:** https://monorail.xyz

### Ambient Finance: Concentrated Liquidity AMM

**What it is:** Single-contract AMM with concentrated liquidity (similar to Uniswap V3 model). All pools live in one smart contract — more gas-efficient for multi-hop swaps.

**Key features:**
- Range orders (concentrated LP positions that act like limit orders)
- Single-sided liquidity provision
- Efficient multi-hop routing within one contract call

**URL:** https://monad.ambient.finance

### Uniswap V3

Deployed on Monad with Monad-specific addresses. Same concentrated liquidity model as other chains.

**Key Monad Addresses:**

| Contract | Address |
|----------|---------|
| UniswapV3Factory | `0x204faca1764b154221e35c0d20abb3c525710498` |
| NonfungiblePositionManager | `0x7197e214c0b767cfb76fb734ab638e2c192f4e53` |
| SwapRouter02 | `0xfe31f71c1b106eac32f1a19239c9a9a72ddfb900` |
| QuoterV2 | `0x661e93cca42afacb172121ef892830ca3b70f08d` |
| UniversalRouter | `0x0d97dc33264bfc1c226207428a79b26757fb9dc3` |
| Permit2 | `0x000000000022D473030F116dDEE9F6B43aC78BA3` |
| WMON | `0x3bd359C1119dA7Da1D913D1C4D2B7c461115433A` |

Full list: https://docs.uniswap.org/contracts/v3/reference/deployments/monad-deployments

**Critical:** These addresses are DIFFERENT from Ethereum mainnet, Base, Arbitrum, etc. Do not reuse addresses from other chains.

## Liquid Staking Protocols

### aPriori (aprMON) — MEV-Boosted Yield

Stake MON, receive aprMON. Yield comes from base staking rewards PLUS MEV capture via on-chain auctions.

- **APY:** 13-15%
- **Fees:** 10% on rewards, 0.1% withdrawal
- **DeFi integration:** Use aprMON as collateral in Curvance, LP in DEX pools
- **Raised:** $30M (Pantera, Paradigm, Dragonfly)
- **URL:** https://apr.io

### Kintsu (sMON) — Composable Simplicity

Stake MON, receive sMON. Focus on maximum DeFi composability with credibly neutral validator selection.

- **APY:** ~13%
- **DeFi integration:** Widest acceptance — integrated with Bean, Nostra, Caddy, and growing
- **Key advantage:** sMON is the most widely accepted LST across Monad DeFi protocols
- **Raised:** $4M seed
- **URL:** https://kintsu.xyz

### Fastlane / ShMonad (shMON) — Full Stack Infrastructure

The most ambitious LST — combines staking, MEV capture, gas abstraction, task scheduling, and account abstraction.

- **Atlas Framework:** Execution abstraction for MEV auctions. Apps run intent-based auctions matching UserOps with SolverOps.
- **Task Manager:** On-chain cron jobs — schedule contract calls without off-chain infrastructure
- **shBundler:** ERC-4337 bundler with gas abstraction
- **DeFi integration:** Growing — shMON is newer but backed by deep infrastructure
- **URL:** https://shmonad.xyz | Docs: https://docs.shmonad.xyz

## Lending

### Curvance: Multi-Collateral Lending

Lending protocol with aggressive capital efficiency — up to 97% LTV.

**Supported collateral includes:**
- MON (native)
- LSTs: aprMON, sMON, shMON
- LP tokens from major DEXes
- Stablecoins

**DeFi composition with Curvance:**
```
1. Stake MON -> get aprMON (earning 13-15% APY)
2. Deposit aprMON as collateral in Curvance
3. Borrow USDC at 97% LTV
4. Swap USDC for more MON
5. Stake more MON -> get more aprMON
6. Repeat (each loop costs < $0.001 gas on Monad)
```

This leveraged staking loop is economically viable on Monad because gas is negligible. On Ethereum mainnet, each loop iteration costs $5-50 in gas, making it impractical below ~$10K positions.

## Composability Patterns (Monad-Specific)

### Pattern 1: CLOB + AMM Arbitrage

Kuru's CLOB and AMM pools can have price discrepancies. Arbitrage is trivially cheap:

```
1. Detect price difference between Kuru CLOB and Uniswap V3
2. Buy on the cheaper venue
3. Sell on the more expensive venue
4. Profit (gas cost: < $0.001)
```

If the arb is unprofitable, the transaction reverts — you lose only gas (~$0.001).

### Pattern 2: Leveraged Yield Farming

```
1. Deposit MON in Kintsu -> sMON (earning ~13%)
2. Deposit sMON in Curvance as collateral
3. Borrow USDC
4. Swap USDC for MON on Monorail (best execution)
5. Stake MON for more sMON
6. Repeat (leverage 2-5x depending on risk tolerance)
```

**Effective APY:** 13% base * leverage multiplier, minus borrowing cost.

### Pattern 3: LST-LP Composition

Provide liquidity with LST pairs to earn both staking yield and swap fees:

```
1. Stake half your MON -> sMON via Kintsu
2. Keep half as MON (or WMON)
3. LP in sMON/MON pool on Ambient or Uniswap V3
4. Earn: staking yield (on sMON half) + swap fees (on LP position)
```

**Impermanent loss consideration:** sMON/MON is a correlated pair (sMON tracks MON value + yield). IL is minimal compared to uncorrelated pairs, making this a relatively safe LP position.

### Pattern 4: Flash Loan Liquidation

```
1. Monitor Curvance for undercollateralized positions
2. Flash loan the debt token
3. Repay the borrower's debt, receive collateral at discount
4. Sell collateral on Monorail for best execution
5. Repay flash loan + fee
6. Keep the liquidation bonus
```

Gas cost per liquidation: < $0.001. This makes micro-liquidations profitable — positions that would be uneconomical to liquidate on Ethereum mainnet are fair game on Monad.

### Pattern 5: Task-Scheduled DeFi (via Fastlane)

Fastlane's Task Manager enables on-chain automation without off-chain keepers:

```
1. Register a task: "If MON price drops below X, buy 100 MON on Kuru"
2. Task Manager monitors the condition
3. When triggered, executes the swap atomically
4. No Gelato, no Chainlink Keepers, no off-chain bots needed
```

This is unique to Monad's Fastlane ecosystem. On other chains, conditional execution requires off-chain infrastructure.

## Token Launch Platforms

### nad.fun (Bonding Curve)

Monad's pump.fun. Create tokens instantly with automatic bonding curve liquidity. When the curve fills, liquidity graduates to a DEX.

**Pattern:** Launch token on nad.fun -> bonding curve fills -> token graduates to Kuru/Uniswap -> trading begins on open market.

### Token Mill (LFJ)

More structured launches. Configurable bonding curves, vesting, and automated market making. The LFJ (formerly TraderJoe) team built it for projects that need more control than nad.fun offers.

## Key Differences from Ethereum DeFi

| Aspect | Ethereum Mainnet | Monad |
|--------|-----------------|-------|
| Dominant DEX type | AMM (Uniswap) | CLOB (Kuru) + AMM |
| Gas per swap | $1-10 | < $0.01 |
| Flash loan arb cost | $0.05-0.50 | < $0.001 |
| Leveraged loop viable | > $10K positions | Any size |
| On-chain limit orders | Needs off-chain keeper | Native (Kuru CLOB) |
| Block time | 12s | 0.4s |
| Finality | 12-15 min (safe) | 0.8s |
| LST landscape | Lido dominant (stETH) | Three competitors (apr/s/shMON) |
| On-chain automation | Requires Gelato/Keepers | Fastlane Task Manager (native) |

## Guardrails for Monad DeFi Composability

- **Every protocol you compose with is a dependency.** If Curvance gets exploited, your leveraged position is at risk regardless of how safe your other components are.
- **LST depeg risk is real.** aprMON, sMON, and shMON could trade below peg during market stress. If you're using them as collateral, a depeg can trigger liquidation.
- **CLOB + AMM interaction creates novel attack surfaces.** Price manipulation on the CLOB can affect AMM pools and vice versa. Audit compositions.
- **Monad's speed enables faster attacks too.** 0.4s blocks mean exploits propagate faster. Monitor positions more frequently than you would on Ethereum.
- **Impermanent loss still exists.** Concentrated liquidity on Uniswap V3 and Ambient amplifies IL. Quantify before providing liquidity.
- **Start with small amounts.** Test every DeFi composition with minimal value before scaling.
- **Flash loan attacks can manipulate prices within a single transaction.** Design oracle-dependent systems to resist single-block manipulation.

## Discovery Resources

- **DeFi Llama (Monad):** https://defillama.com/chain/monad — TVL rankings, yield data
- **Monadscan:** https://monadscan.com — on-chain analytics
- **Monad Ecosystem Directory:** https://www.monad.xyz/ecosystem — official project list
- **Kuru Docs:** https://docs.kuru.io — CLOB integration
- **ShMonad Docs:** https://docs.shmonad.xyz — Fastlane integration

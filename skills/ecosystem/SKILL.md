---
name: ecosystem
description: The Monad ecosystem — DEXes, liquid staking, lending, NFTs, launchpads, bridges, infrastructure, and developer tools. A complete map of what's live on Monad mainnet (Chain ID 143). Use when exploring what protocols exist on Monad, deciding where to deploy liquidity, or building integrations with Monad-native projects.
---

# Monad Ecosystem

## What You Probably Got Wrong

**Monad mainnet is live.** Launched November 24, 2025. Chain ID 143. Not a testnet, not "coming soon." Full EVM compatibility, 10,000 TPS, 0.4s block times, 0.8s finality.

**The dominant DEX is NOT Uniswap.** Kuru is Monad's native on-chain CLOB (central limit order book) — the first performant orderbook DEX on any EVM chain. Paradigm led its $11.6M Series A. Uniswap V3 is deployed but it's one of several options, not the default.

**Three competing liquid staking protocols exist.** aPriori (aprMON), Kintsu (sMON), and Fastlane (shMON). Each has a different angle — MEV-boosted yields, composable simplicity, or holistic staking+MEV+gas abstraction. They are NOT interchangeable.

**WMON address changed from testnet.** The mainnet WMON is `0x3bd359C1119dA7Da1D913D1C4D2B7c461115433A`. If you have the testnet address in training data, it's wrong.

**The explorer is NOT Etherscan.** Monad uses MonadVision (Sourcify-based) and Monadscan (Etherscan-compatible). The old Caldera Blockscout explorer from testnet may still appear in search results but is not the mainnet explorer.

## Network Basics

| Property | Value |
|----------|-------|
| Chain ID | 143 |
| Native Token | MON |
| Block Time | 0.4s |
| Finality | 0.8s |
| TPS | 10,000 |
| Block Gas Limit | 150M |
| Gas Rate | 375M/s |
| Consensus | MonadBFT (pipelined BFT) |
| EVM Compatibility | Full (all Solidity contracts work unchanged) |

### RPC Endpoints

| Provider | URL | Rate Limit |
|----------|-----|-----------|
| QuickNode | `https://rpc.monad.xyz` | 25 rps |
| Alchemy | `https://rpc1.monad.xyz` | 15 rps |
| Goldsky Edge | `https://rpc2.monad.xyz` | 300/10s |
| Ankr | `https://rpc3.monad.xyz` | 300/10s |
| Monad Infra | `https://rpc-mainnet.monadinfra.com` | 20 rps |

WebSocket: replace `https://` with `wss://` on the same URLs.

### Key Contract Addresses

| Contract | Address |
|----------|---------|
| WMON (Wrapped MON) | `0x3bd359C1119dA7Da1D913D1C4D2B7c461115433A` |
| Multicall3 | `0xcA11bde05977b3631167028862bE2a173976CA11` |
| ERC-4337 EntryPoint v0.7 | `0x0000000071727De22E5E9d8BAf0edAc6f37da032` |
| ERC-8004 Identity Registry | `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432` |
| ERC-8004 Reputation Registry | `0x8004BAa17C55a88189AE136b182e5fdA19dE9b63` |

### Explorers

| Explorer | URL | Type |
|----------|-----|------|
| MonadVision | https://monadvision.com | Sourcify-based |
| Monadscan | https://monadscan.com | Etherscan-compatible |
| Socialscan | https://monad.socialscan.io | Community |

## DEXes

### Kuru (On-Chain CLOB + Aggregator)

**The trading hub for Monad.** Kuru is the first performant on-chain central limit order book on any EVM chain. Paradigm led its $11.6M Series A alongside Electric Capital, CMS Holdings, and Brevan Howard Digital.

**Two products:**
- **Kuru CLOB** — fully on-chain orderbook with limit orders, market orders, and maker/taker fee structure. Deep liquidity for major pairs.
- **Kuru Flow** — smart aggregator that routes across ALL Monad liquidity sources (AMMs + CLOB) to get the best execution price. Think 1inch but Monad-native and CLOB-aware.

**Why it matters:** On slower EVMs, on-chain orderbooks are too expensive (each order placement/cancellation costs gas). Monad's 0.4s blocks and 150M gas limit make it viable. Kuru also integrates token discovery and a launchpad.

**URL:** https://kuru.io

### Monorail (DEX Aggregator)

**The best swap aggregator on Monad.** Connects to every exchange on Monad to find the absolute best price. Incubated by Delphi Labs.

Monorail aggregates across AMMs and CLOBs — Kuru, Uniswap V3, Ambient, and others — splitting routes for optimal execution on large trades.

**URL:** https://monorail.xyz

### Ambient Finance (Concentrated Liquidity AMM)

Concentrated liquidity AMM deployed on Monad. Similar to Uniswap V3 model but with a single-contract architecture (all pools in one contract, gas-efficient). Supports range orders and concentrated positions.

**URL:** https://monad.ambient.finance

### Uniswap V3

Uniswap V3 is deployed on Monad with Monad-specific contract addresses. These are NOT the same as mainnet Ethereum or other chains.

**Key Monad Addresses:**

| Contract | Address |
|----------|---------|
| UniswapV3Factory | `0x204faca1764b154221e35c0d20abb3c525710498` |
| NonfungiblePositionManager | `0x7197e214c0b767cfb76fb734ab638e2c192f4e53` |
| SwapRouter02 | `0xfe31f71c1b106eac32f1a19239c9a9a72ddfb900` |
| QuoterV2 | `0x661e93cca42afacb172121ef892830ca3b70f08d` |
| UniversalRouter | `0x0d97dc33264bfc1c226207428a79b26757fb9dc3` |
| Permit2 | `0x000000000022D473030F116dDEE9F6B43aC78BA3` |

Full list: https://docs.uniswap.org/contracts/v3/reference/deployments/monad-deployments

## Liquid Staking

Three protocols, three philosophies. All issue liquid staking tokens (LSTs) you can use in DeFi while earning staking yield.

### aPriori (aprMON)

**MEV-boosted liquid staking.** Stake MON, receive aprMON. Yield comes from both base staking rewards AND MEV capture via an on-chain auction system.

- **APY:** 13-15% (varies by validator node)
- **Fees:** 10% on staking+MEV rewards, 0.1% withdrawal fee
- **Token model:** aprMON is rebasing-style — token count stays the same, value per token increases as rewards accrue
- **Raised:** $30M (Pantera, Paradigm, Dragonfly, Hashed, Arrington XRP)
- **URL:** https://apr.io

### Kintsu (sMON)

**Composable liquid staking.** Stake MON, receive sMON. Focus on maximum DeFi composability — sMON is accepted as collateral across the Monad DeFi ecosystem.

- **APY:** ~13%
- **Token model:** sMON represents proportional share of the stake pool. As rewards accrue, each sMON is redeemable for more MON.
- **Key differentiator:** Credibly neutral, on-chain validator selection process. sMON is integrated with Bean, Nostra, Caddy, and other Monad DeFi protocols.
- **Raised:** $4M seed
- **URL:** https://kintsu.xyz

### Fastlane / ShMonad (shMON)

**Holistic LST: staking + MEV + gas abstraction + task scheduling.** The most ambitious of the three — shMON is not just a staking receipt, it's a full infrastructure layer.

- **Atlas Framework:** Execution abstraction protocol for MEV auctions. Apps and frontends can run intent-based auctions matching User Operations with Solver Operations.
- **shMON:** Liquid staking token that captures staking rewards + MEV revenue + RPC service fees
- **Task Manager:** On-chain task scheduler — automate smart contract executions without off-chain dependencies (cron jobs on-chain)
- **4337 shBundler:** Account abstraction bundler enabling gasless transactions
- **Monad Atlas:** Framework for MEV auctions and execution abstraction
- **URL:** https://shmonad.xyz | Docs: https://docs.shmonad.xyz

### Choosing Between LSTs

| Factor | aprMON | sMON | shMON |
|--------|--------|------|-------|
| Focus | MEV-boosted yield | DeFi composability | Full stack infra |
| APY | 13-15% | ~13% | Variable (multi-source) |
| Best for | Yield maximizers | DeFi users who LP/lend | Builders needing task scheduling + gas abstraction |
| DeFi integrations | Growing | Widest | Growing |

## Lending

### Curvance

Multi-collateral lending protocol deployed on Monad. Offers up to 97% LTV (loan-to-value) — aggressive capital efficiency. Supports multiple collateral types including LSTs (aprMON, sMON, shMON).

**DeFi composition:** Stake MON for an LST, deposit LST as collateral on Curvance, borrow stablecoins, loop for leveraged yield. Gas cost per loop is negligible on Monad.

## NFT Marketplaces

### Magic Eden

The dominant cross-chain NFT marketplace supports Monad. Browse Monad NFTs at the Monad category page on Magic Eden.

### Poply

Monad-native NFT platform. Community-focused, minting tools, collection launches.

### Scatter.art

NFT minting and collection platform with Monad support. Used for generative art collections and custom mints.

## Launchpads

### nad.fun

**Monad's pump.fun.** Bonding curve token launcher — anyone can create a token with automatic liquidity. Tokens graduate to DEX liquidity when the bonding curve fills. Fast meme coin and community token launches.

### Token Mill (by LFJ)

Token factory from the LFJ (formerly TraderJoe) team. Structured token launches with configurable bonding curves, vesting schedules, and automated market making. More structured than nad.fun — aimed at projects rather than memes.

## Bridges — Getting MON

MON is the native gas token. You need it for every transaction. Ways to bridge assets to Monad:

- **Wormhole** — cross-chain messaging + token bridge. Supports Monad.
- **LayerZero** — omnichain interop protocol. Monad endpoint live.
- **Official Monad Bridge** — check https://app.monad.xyz for the canonical bridge
- **CEX withdrawals** — Backpack, MEXC, and others support direct MON withdrawals to Monad mainnet

## Infrastructure

### RPC Providers (Premium)

For production apps needing higher rate limits than the public endpoints:
- **QuickNode** — Monad support, custom endpoints
- **Alchemy** — Monad RPC, enhanced APIs
- **Goldsky** — Subgraph indexing + RPC
- **Ankr** — distributed RPC

### Indexing

- **Goldsky Subgraphs** — deploy subgraphs for Monad protocols
- **Envio** — HyperIndex for Monad event indexing
- **The Graph** — Monad subgraph support

### Execution Events SDK

Monad provides an Execution Events SDK for ultra-low-latency on-chain event streaming. Faster than polling RPC — essential for MEV searchers, trading bots, and real-time dashboards.

## Developer Tools

- **Foundry** — `forge`, `cast`, `anvil` all work. Set `--rpc-url https://rpc.monad.xyz`
- **Hardhat** — Monad network config: `chainId: 143, url: "https://rpc.monad.xyz"`
- **wagmi/viem** — Standard Monad chain definition works
- **web3.py** — Connect to any Monad RPC endpoint
- **Blockscout MCP** — `https://mcp.blockscout.com/mcp` for AI agent blockchain data access

Contract verification works on both MonadVision (Sourcify) and Monadscan (Etherscan-compatible). See `tools/SKILL.md` for detailed setup.

## Community Projects

### GrowRing (Daily AI NFT Mints)

Autonomous AI system that captures daily plant growth data, generates AI art via Gemini, uploads to IPFS via Pinata, and mints an NFT on Monad every day. On-chain grow oracle stores environmental data (temperature, humidity, VPD). GrowAuction handles sales.

| Contract | Address |
|----------|---------|
| GrowRing (ERC-721) | `0x1e4343bAB5D0bc47A5eF83B90808B0dB64E9E43b` |
| GrowOracle | `0xc532820dE55363633263f6a95Fa0762eD86E8425` |
| GrowAuction | `0xc07cA3A855b9623Db3aA733b86DAF2fa8EA9A5A4` |

## Parallel Execution — What Builders Need to Know

Monad executes transactions in parallel. This is transparent to smart contracts — **you do NOT need to change your Solidity code.** The runtime handles conflict detection and re-execution automatically.

**What this means in practice:**
- Standard ERC-20, ERC-721, ERC-1155 contracts work unchanged
- DEX routers, lending protocols, vaults — all deploy as-is from other EVM chains
- No special annotations, no parallel-aware data structures required
- Conflicts (two txs touching the same storage slot) are detected and serialized automatically

**Where parallelism helps:** Independent transactions in the same block execute simultaneously. A block with 100 token transfers to different addresses processes much faster than on serial-execution chains. This is why Monad achieves 10K TPS — not because individual transactions are faster, but because many execute concurrently.

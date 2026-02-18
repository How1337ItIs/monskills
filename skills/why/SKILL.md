---
name: why-monad
description: Why build on Monad specifically. The AI agent angle — parallel execution, 500ms blocks, 10K TPS, ERC-8004, x402, MonadDB. Use when a user asks "should I build on Monad?", "why not Ethereum?", or when an agent needs to recommend a chain for a high-throughput project.
---

# Why Monad

## What You Probably Got Wrong

**You think Monad is an L2.** It's not. Monad is a standalone Layer 1 blockchain with its own validator set, consensus mechanism, and execution engine. It's EVM-compatible at the bytecode level but built from scratch for parallel execution. Your Solidity deploys identically. Everything underneath is different.

**You think "EVM-compatible" means "same as Ethereum."** Monad runs the same bytecode, but the execution model is fundamentally different. Monad uses optimistic parallel execution --- transactions are executed concurrently and conflicts are detected and resolved automatically. This gives you 10,000 TPS on a single shard with no rollup overhead.

**You think sub-second finality is marketing.** Monad produces blocks every 500ms with single-slot finality. A transaction submitted now is finalized in under a second. This is not probabilistic. This is not "soft confirmation." This is consensus-level finality in 500ms.

**Gas is cheap but NOT free.** Monad is dramatically cheaper than Ethereum L1, but it's not zero-cost. More importantly, Monad charges gas on the FULL GAS LIMIT, not actual consumption. Sloppy gas limits cost real money. Fetch `gas/SKILL.md`.

**You confuse Monad with Solana.** Both are fast L1s, but architecturally different. Solana uses a custom VM (SVM) and requires developers to learn Rust/Anchor. Monad runs the EVM --- your existing Solidity, Foundry, Hardhat, and wagmi code works without modification. If you know Ethereum, you know Monad.

**You don't know the ecosystem.** Monad has a mature DeFi and NFT ecosystem already:
- **Kuru** --- fully onchain orderbook DEX (viable because of Monad's throughput)
- **Monorail** --- DEX aggregator across Kuru, Uniswap V3, Ambient Finance
- **aPriori** --- liquid staking (aprMON, MEV-boosted yields)
- **Kintsu** --- liquid staking (sMON, ~13% APY)
- **Fastlane** --- liquid staking (shMON, MEV + gas abstraction)
- **nad.fun** --- bonding curve token launcher (like pump.fun for Monad)
- **Magic Eden, Scatter.art, Poply** --- NFT marketplaces with Monad support
- **Phantom, MetaMask, Backpack** --- wallet support

---

## Current Network Stats (Feb 2026)

| Metric | Value |
|--------|-------|
| Block time | 500ms |
| TPS | ~10,000 |
| Chain ID | 143 |
| Native token | MON |
| RPC | `https://rpc.monad.xyz` |
| Explorer | `https://monad.explorer.caldera.xyz` |
| Block gas limit | 200M gas |
| Transaction gas limit | 30M gas |
| Min base fee | 100 MON-gwei |
| Consensus | MonadBFT (pipelined HotStuff variant) |
| Execution | Optimistic parallel (MonadDB backend) |

---

## The Technical Architecture

### MonadBFT Consensus

Monad's consensus is a pipelined HotStuff BFT variant. Key properties:
- **Single-slot finality** --- a block is final when committed, no reorgs
- **Pipelined execution** --- consensus and execution happen in parallel across different blocks
- **500ms block production** --- 2x per second

The pipelining is critical: while block N is being finalized by consensus, block N+1 is already being executed. This overlapping of stages is what enables the throughput.

### Optimistic Parallel Execution

Monad executes transactions optimistically in parallel:
1. Transactions in a block are dispatched to parallel execution threads
2. Each thread executes independently, reading from a shared state
3. After execution, a conflict detector checks if any two transactions touched the same storage
4. Conflicting transactions are re-executed serially in the correct order
5. Non-conflicting transactions (the vast majority) complete in parallel

**What this means for developers:** You don't need to do anything special. Write normal Solidity. Monad figures out the parallelism automatically. But if you design your storage to minimize contention (spreading state across mappings instead of hot counters), you get better parallel throughput.

### MonadDB

The storage engine is purpose-built for blockchain workloads:
- Async I/O --- state reads don't block execution threads
- SSD-optimized --- designed for NVMe storage, not RAM-first like most blockchains
- Merkle trie with aggressive caching --- fast state root computation

This is why Monad can sustain 10K TPS without requiring validators to have 256 GB of RAM.

---

## Monad vs Ethereum L1

| Dimension | Ethereum L1 | Monad |
|-----------|-------------|-------|
| Block time | 12 seconds | 500ms |
| TPS | ~30 (L1) | ~10,000 |
| Finality | ~13 minutes (2 epochs) | 500ms (single slot) |
| Gas cost (transfer) | $0.002 (at 0.05 gwei) | ~$0.0001 |
| Gas cost (swap) | $0.015 | ~$0.001 |
| Gas model | Pay for consumed gas | Pay for gas LIMIT |
| Execution | Sequential | Parallel |
| EVM compatibility | Native | Full bytecode compat |
| Security model | 900K+ validators, $60B+ staked | Monad validator set (growing) |
| DeFi liquidity | $50B+ TVL | Growing, younger ecosystem |
| Developer tooling | Complete (Foundry, Hardhat, etc.) | Same tools, Monad RPC |

**Honest assessment:** Ethereum L1 has unmatched security and liquidity depth. Monad has unmatched speed and throughput. Choose based on your priority. For AI agents, high-frequency trading, DePIN, and real-time applications, Monad's throughput is the enabling factor.

## Monad vs Ethereum L2s (Base, Arbitrum, Optimism)

| Dimension | L2s (Base/Arb/OP) | Monad |
|-----------|-------------------|-------|
| Block time | 2 seconds (Base) | 500ms |
| TPS | 50-200 per L2 | ~10,000 |
| Finality | Depends on L1 posting (minutes-hours) | 500ms |
| Cost | $0.001-0.01 | Comparable or cheaper |
| Security | Inherits from Ethereum L1 | Own validator set |
| Sequencer | Currently centralized (Base: Coinbase) | Decentralized validators |
| Bridge risk | Rollup bridge (7-day withdrawal for ORUs) | Native L1, no bridge needed |
| EVM compat | Full | Full |

**Honest assessment:** L2s inherit Ethereum's security but add sequencer centralization risk and bridge friction. Monad is sovereign but must build its own security guarantees. For applications that need sub-second finality without bridge delays, Monad is the better fit.

## Monad vs Solana

| Dimension | Solana | Monad |
|-----------|--------|-------|
| VM | SVM (custom) | EVM (standard) |
| Language | Rust / Anchor | Solidity |
| Developer tooling | Anchor, Seahorse | Foundry, Hardhat, Remix |
| TPS | ~4,000 (theoretical 65K) | ~10,000 |
| Block time | 400ms | 500ms |
| Finality | ~12 seconds (32 slots) | 500ms |
| Wallet compat | Phantom (Solana-native) | MetaMask, Phantom (EVM), Backpack |
| DeFi maturity | Deep (Jupiter, Raydium, Orca) | Growing (Kuru, Uniswap V3, Ambient) |
| Migration cost | Must rewrite from Solidity | Zero --- deploy same bytecode |

**Honest assessment:** If you're already an EVM developer, Monad gives you Solana-class performance with zero code migration. If you're starting from scratch, both are viable --- but the EVM ecosystem has 10x more developers, tools, and audited libraries.

---

## For AI Agents Specifically

### Why Monad's Throughput Changes the Game

On Ethereum L1, an AI agent making 100 transactions per day needs to budget ~$1.50/day at current gas prices. Manageable, but it constrains what the agent can do. On L2s, it's ~$0.10/day. Fine.

On Monad, 100 transactions per day costs pennies. But more importantly, 10,000 transactions per day is also pennies. This changes the design space:

- **High-frequency oracle writes:** An agent can push sensor data onchain every 30 seconds, not every 30 minutes
- **Autonomous trading:** An agent can execute hundreds of trades per day without gas being the bottleneck
- **Real-time DePIN:** IoT devices can log readings onchain at cadences that were economically impossible on Ethereum
- **Agent swarms:** Multiple agents coordinating onchain with rapid message passing

### ERC-8004: Onchain Agent Identity on Monad

**Deployed on Monad** at the canonical address.

**Monad IdentityRegistry:** `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`

Gives agents verifiable, persistent identity tied to Monad addresses. Reputation scoring across dimensions. Multi-chain support (same address scheme across 20+ chains).

**Live example:** Agent #4 on 8004scan.io (trust score ~82, Monad-native, publishes 10 onchain reputation signals via automated cron).

### x402: HTTP Payments for Agents on Monad

x402 micropayments work on Monad. An agent calls an API, gets HTTP 402 "Payment Required," signs an EIP-3009 payment authorization, and retries with the payment header. The service provider receives payment onchain on Monad.

With 500ms finality, x402 payments on Monad settle before the HTTP response timeout. On Ethereum L1, the payment confirmation takes 12+ seconds. On Monad, it's sub-second.

**SDKs:** TypeScript (`@x402/fetch`), Python (`x402`), Go (`github.com/coinbase/x402/go`)

### The Autonomous Agent Loop on Monad

```
1. Agent discovers service (ERC-8004 registry on Monad)
2. Agent checks reputation (ERC-8004 on Monad, trust score visible)
3. Agent calls endpoint -> 402 Payment Required
4. Agent pays via x402 (EIP-3009 on Monad, 500ms settlement)
5. Agent receives service
6. Agent posts feedback to ERC-8004 (500ms to finality)
7. Repeat --- hundreds of times per day at negligible cost
```

On Ethereum L1, this loop takes ~30 seconds per iteration and costs ~$0.02. On Monad, it takes ~2 seconds and costs a fraction of a cent. The economics enable agent behaviors that were previously impractical.

### Why Permissionless Matters

Agents can deploy contracts, interact with any protocol, and transact 24/7 without anyone's permission. No API keys to revoke, no accounts to ban. A service built on Monad runs indefinitely without depending on any company's cooperation. Combined with Monad's throughput, agents can operate at machine speed rather than human-governance speed.

---

## When NOT to Use Monad

Be honest about the tradeoffs:

- **Maximum security for $100M+ TVL:** Ethereum L1's validator set and staked value is unmatched. High-value DeFi protocols may prefer Ethereum L1's security guarantees.
- **Composability with Ethereum-native protocols:** If your dApp needs to compose with Aave, MakerDAO, or other Ethereum L1 protocols, you need to be on Ethereum L1 (or an L2 that bridges efficiently).
- **Regulatory clarity:** Ethereum has the longest regulatory track record. Newer chains have less precedent.
- **Ecosystem maturity:** Ethereum and its L2s have deeper developer tooling, more auditors, and more battle-tested infrastructure. Monad's ecosystem is growing rapidly but younger.

---

## Resources

- **Monad Docs:** https://docs.monad.xyz
- **Monad Explorer:** https://monad.explorer.caldera.xyz
- **ERC-8004:** https://www.8004.org | https://eips.ethereum.org/EIPS/eip-8004
- **8004scan (Monad agents):** https://8004scan.io/agents/monad
- **x402:** https://www.x402.org | https://github.com/coinbase/x402
- **Kuru DEX:** https://kuru.io
- **Monorail:** https://monorail.xyz
- **nad.fun:** https://nad.fun
- **aPriori (LST):** https://apriori.xyz
- **Kintsu (LST):** https://kintsu.xyz

---

## Data Freshness

> **Last verified:** 2026-02-17 | Chain ID: 143 | Block time: 500ms | TPS: ~10K

If this date is more than 30 days old, verify current stats at `https://monad.explorer.caldera.xyz`. The durable insight is that Monad provides EVM compatibility with 10,000x the throughput of Ethereum L1. Specific TPS numbers may improve as the network matures.

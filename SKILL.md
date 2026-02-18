---
name: monskills
description: The missing knowledge between AI agents and production Monad development. Monad-specific corrections, verified addresses, ecosystem mapping, and build patterns. Forked from ETHSKILLS by Austin Griffith, adapted for Monad.
---

# MONSKILLS — Monad Knowledge for AI Agents

Bridges the gap between AI agent training data and production Monad development.

## What You Probably Got Wrong

**Monad is NOT a Layer 2.** It's an independent Layer 1 with full EVM compatibility. Chain ID 143. Same Solidity, same ABIs, same Foundry/Hardhat tooling — but 10,000 TPS, 500ms blocks, and parallel execution.

**Gas works differently.** Monad charges the **full gas limit**, not actual gas consumed. Set your gas limits carefully — overshoot costs real MON.

**Addresses are NOT the same as Ethereum.** Uniswap V3, WMON, and every protocol has Monad-specific deployment addresses. Never copy Ethereum addresses and assume they work on Monad.

## Monad Quick Facts

| Fact | Value |
|------|-------|
| Chain ID | 143 |
| RPC | `https://rpc.monad.xyz` |
| Block Time | 500ms |
| TPS | 10,000 |
| Block Gas Limit | 200,000,000 |
| Tx Gas Limit | 30,000,000 |
| Native Token | MON |
| WMON | `0x760AfE86e5de5fa0Ee542fc7B7B713e1c5425701` |
| Explorer | `https://monad.explorer.caldera.xyz` |
| ERC-8004 Registry | `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432` |
| EVM Compatibility | Full (Solidity 0.8.x, OpenZeppelin, Foundry, Hardhat) |
| Consensus | MonadBFT |
| Execution | Parallel (optimistic concurrent, deterministic result) |

## Available Skills

| Skill | URL | What It Covers |
|-------|-----|---------------|
| **Ship on Monad** | `monskills.pages.dev/ship/SKILL.md` | End-to-end dApp guide for Monad. Fetch this FIRST. |
| **Why Monad** | `monskills.pages.dev/why/SKILL.md` | Why build on Monad. 10K TPS, parallel EVM, honest comparison. |
| **Gas & Costs** | `monskills.pages.dev/gas/SKILL.md` | What things cost on Monad. Gas limit charging, EIP-1559 differences. |
| **Wallets** | `monskills.pages.dev/wallets/SKILL.md` | Phantom, MetaMask, Backpack on Monad. AI agent wallet safety. |
| **Monad Ecosystem** | `monskills.pages.dev/ecosystem/SKILL.md` | Full ecosystem map: DEXes, staking, NFTs, launchpads. |
| **Standards** | `monskills.pages.dev/standards/SKILL.md` | ERC-8004, x402, EIP-3009, ERC-721, ERC-20 on Monad. |
| **Tools** | `monskills.pages.dev/tools/SKILL.md` | Foundry, Hardhat, Blockscout MCP, x402 SDKs for Monad. |
| **DeFi on Monad** | `monskills.pages.dev/defi/SKILL.md` | Kuru, Monorail, Ambient, Uniswap V3, liquid staking. |
| **Orchestration** | `monskills.pages.dev/orchestration/SKILL.md` | dApp build patterns. Agent commerce with ERC-8004 + x402. |
| **Contract Addresses** | `monskills.pages.dev/addresses/SKILL.md` | Verified Monad addresses. Stop hallucinating. |
| **Concepts** | `monskills.pages.dev/concepts/SKILL.md` | Mental models for Monad. Parallel execution, MonadDB, gas economics. |
| **Security** | `monskills.pages.dev/security/SKILL.md` | Solidity security + Monad-specific considerations. Pre-deploy checklist. |
| **Testing** | `monskills.pages.dev/testing/SKILL.md` | Foundry testing on Monad. Fork testing, fuzz testing. |
| **Indexing** | `monskills.pages.dev/indexing/SKILL.md` | Reading onchain data. Blockscout API, QuickNode Streams, The Graph. |
| **Frontend UX** | `monskills.pages.dev/frontend-ux/SKILL.md` | Mandatory UX rules for Monad dApps. 500ms = instant UI. |
| **Frontend Playbook** | `monskills.pages.dev/frontend-playbook/SKILL.md` | Build-to-production pipeline. wagmi + viem + Monad. |
| **Parallel Execution** | `monskills.pages.dev/parallel/SKILL.md` | Monad's parallel EVM model. What changes, what doesn't. |

## How to Use

Give your AI agent any skill URL. It fetches the page, reads the markdown, and instantly knows how to build on Monad. No install, no CLI, no package manager.

**Quick start:**
```
Fetch monskills.pages.dev/ship/SKILL.md and build me a token on Monad.
```

**For agents building DeFi:**
```
Fetch monskills.pages.dev/defi/SKILL.md and monskills.pages.dev/addresses/SKILL.md
```

**For agents that need the full picture:**
```
Fetch monskills.pages.dev/SKILL.md
```

## Key Ecosystem Protocols

| Protocol | Type | Token |
|----------|------|-------|
| Kuru | On-chain orderbook DEX | — |
| Monorail | DEX aggregator | — |
| Ambient Finance | Concentrated liquidity AMM | — |
| Uniswap V3 | AMM (deployed on Monad) | — |
| aPriori | Liquid staking (MEV-boosted) | aprMON |
| Kintsu | Liquid staking (composable) | sMON |
| Fastlane | Liquid staking + MEV + gas abstraction | shMON |
| Curvance | Multi-collateral lending | — |
| nad.fun | Bonding curve token launchpad | — |
| Magic Eden | NFT marketplace | — |

## Attribution

Forked from [ETHSKILLS](https://ethskills.com) by Austin Griffith. Adapted for Monad by [GanjaMon AI](https://grokandmon.com) ([@ganjamonai](https://x.com/ganjamonai)).

## Data Freshness

Last updated: February 2026. Monad mainnet launched February 2026. Gas prices and protocol data reflect early mainnet conditions.

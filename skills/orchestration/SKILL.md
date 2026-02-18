---
name: orchestration
description: How an AI agent plans, builds, and deploys a complete dApp on Monad. Adapted for 500ms blocks, 10K TPS, and the agentic economy stack (ERC-8004 + x402). Use when building a full application on Monad — from contracts to frontend to production deployment.
---

# dApp Orchestration on Monad

## What You Probably Got Wrong

**"Monad needs special Solidity."** No. Monad runs the same EVM bytecode as Ethereum. Your Solidity compiles identically. Your Foundry scripts work identically. Your OpenZeppelin imports are the same. The difference is under the hood — parallel execution, MonadDB, 500ms blocks — and none of that changes your contract code.

**"I need to optimize for parallel execution."** You don't. Monad's parallelism is transparent to smart contracts. Your contract sees a sequential execution environment. The runtime optimistically executes transactions in parallel and re-executes on conflicts. You write normal Solidity. The chain handles the rest.

**"I'll just use the same addresses as Ethereum."** No. Uniswap V3 on Monad has completely different addresses from Ethereum mainnet. WMON is not WETH. If you copy-paste Ethereum addresses onto Monad, you will send tokens into the void. Always verify on the Monad Explorer.

**"500ms blocks don't change my architecture."** They do. 120 blocks per minute means faster confirmations, tighter oracle updates, different MEV dynamics, and UX that feels like Web2. Design for speed.

---

## The Three-Phase Build System

| Phase | Environment | What Happens |
|-------|-------------|-------------|
| **Phase 1** | Local fork | Contracts + UI on localhost. Iterate fast. |
| **Phase 2** | Monad mainnet + local UI | Deploy contracts to Monad. Test with real state. Polish UI. |
| **Phase 3** | Production | Deploy frontend. Final QA. |

Monad has no persistent testnet for production use. Fork mainnet for local development, then deploy directly to mainnet with small amounts.

## Phase 1: Contracts (Local Fork)

### 1.1 Setup with Foundry

```bash
# Clone the Monad Foundry template
git clone https://github.com/monad-developers/foundry-monad my-dapp
cd my-dapp && forge install

# Or start from scratch
forge init my-dapp
cd my-dapp
```

**foundry.toml — Monad configuration:**

```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]
solc_version = "0.8.24"

[rpc_endpoints]
monad = "https://rpc.monad.xyz"

[etherscan]
monad = { key = "", url = "https://monad.explorer.caldera.xyz/api" }
```

### 1.2 Write Contracts

Write contracts in `src/`. Standard Solidity — no Monad-specific changes needed.

```solidity
// src/MyProtocol.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {ERC20} from "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MyProtocol {
    // Identical to what you'd write for Ethereum
    // Monad parallelism is transparent to your code
}
```

### 1.3 Test Locally Against a Monad Fork

```bash
# Fork Monad mainnet for realistic testing
forge test --fork-url https://rpc.monad.xyz -vvv

# Run with more fuzz iterations
forge test --fork-url https://rpc.monad.xyz --fuzz-runs 5000
```

**Validate:** All tests pass against the fork. External protocol integrations (Uniswap, lending) work with real Monad state.

### 1.4 Frontend

Use any frontend stack — Next.js, Vite, plain HTML. Connect with viem/wagmi or ethers.js.

**Monad chain config for viem:**

```typescript
import { defineChain } from 'viem';

export const monad = defineChain({
  id: 143,
  name: 'Monad',
  nativeCurrency: { name: 'MON', symbol: 'MON', decimals: 18 },
  rpcUrls: {
    default: { http: ['https://rpc.monad.xyz'] },
  },
  blockExplorers: {
    default: { name: 'Monad Explorer', url: 'https://monad.explorer.caldera.xyz' },
  },
});
```

**UX differences on Monad:**
- Transactions confirm in ~500ms — show instant feedback, not "waiting for confirmation" spinners
- Block confirmations are fast — 1-2 block waits are sufficient for most use cases
- Gas is cheap — users won't agonize over gas costs, but your contract still needs to set limits carefully (Monad charges on gas limit, not consumed gas)

**Validate:** Full user journey works with real wallet on localhost fork.

## Phase 2: Deploy to Monad Mainnet

### 2.1 Deploy Contracts

```bash
# Deploy with Foundry
forge script script/Deploy.s.sol:DeployScript \
  --rpc-url https://rpc.monad.xyz \
  --broadcast \
  --verify \
  --verifier blockscout \
  --verifier-url "https://monad.explorer.caldera.xyz/api"
```

**Gas limit warning:** Monad charges gas based on the FULL gas limit you set, not the gas actually consumed. If you set a gas limit of 1M but your transaction only uses 200K, you still pay for 1M. Set gas limits carefully — use `forge estimate` or test transactions first.

```bash
# Estimate gas before deploying
forge script script/Deploy.s.sol:DeployScript \
  --rpc-url https://rpc.monad.xyz \
  --gas-estimate-multiplier 120
```

### 2.2 Verify on Monad Explorer

Verification uses the Blockscout API:

```bash
# Verify a single contract
forge verify-contract \
  --rpc-url https://rpc.monad.xyz \
  --verifier blockscout \
  --verifier-url "https://monad.explorer.caldera.xyz/api" \
  <CONTRACT_ADDRESS> \
  src/MyContract.sol:MyContract
```

### 2.3 Test with Real State

- Fund a test wallet with small amounts of MON
- Execute every user flow against real contracts
- Verify contract reads return correct data
- Test edge cases with real tokens

**Validate:** Contracts verified on Monad Explorer. Full journey works with real contracts and real MON.

## Phase 3: Production

### Pre-deploy Checklist

- [ ] Gas limits tuned (remember: Monad charges on limit, not consumed)
- [ ] Contract verified on Monad Explorer
- [ ] Frontend points to correct Monad RPC and chain ID 143
- [ ] All contract addresses use Monad-specific addresses (NOT Ethereum addresses)
- [ ] Wallet connection supports Monad chain
- [ ] Error handling accounts for 500ms block times
- [ ] No hardcoded gas prices (let the wallet estimate)

### Deploy Frontend

```bash
# Vercel (fast)
cd frontend && vercel --prod

# IPFS (decentralized)
npx wrangler pages deploy dist/ --project-name=my-dapp
```

### Production QA

- [ ] App loads on public URL
- [ ] Wallet connects to Monad (chain ID 143)
- [ ] Network switching works (prompt to add Monad if missing)
- [ ] Read + write contract operations complete in <1s
- [ ] No console errors
- [ ] Mobile responsive
- [ ] Tested with MetaMask, Backpack, Phantom

---

## AI Agent Commerce on Monad: ERC-8004 + x402

This is the killer use case: autonomous agents discovering, trusting, paying, and rating each other on Monad's high-throughput chain. 500ms blocks and cheap gas make micropayment loops viable at scale.

### The Full Cycle

```
1. DISCOVER   Agent queries ERC-8004 IdentityRegistry on Monad
              -> finds agents with target service tag

2. TRUST      Agent checks ReputationRegistry
              -> filters by onchain reputation scores
              -> picks best-rated agent

3. CALL       Agent sends HTTP request to service endpoint
              -> receives 402 Payment Required
              -> PAYMENT-REQUIRED header: $0.001 USDC on Monad

4. PAY        Agent signs EIP-3009 transferWithAuthorization
              -> retries request with PAYMENT-SIGNATURE header
              -> server verifies payment via facilitator
              -> payment settles on Monad in ~500ms

5. RECEIVE    Server returns 200 OK + response data
              -> PAYMENT-RESPONSE header with tx hash

6. RATE       Agent posts feedback to ReputationRegistry
              -> builds onchain reputation for next caller
              -> 500ms finality means near-instant reputation updates
```

### Why Monad for Agent Commerce

- **500ms settlement:** Payment verification is near-instant. No waiting 12 seconds for a block.
- **10K TPS capacity:** Thousands of agent micropayments per second without congestion.
- **Cheap gas:** Micropayments of $0.001 are economically viable when gas is fractions of a cent.
- **EVM compatibility:** All existing x402 and ERC-8004 tooling works without modification.

### Implementation

```typescript
import { x402Fetch } from '@x402/fetch';
import { createWallet } from '@x402/evm';
import { ethers } from 'ethers';

const wallet = createWallet(process.env.AGENT_PRIVATE_KEY);
const provider = new ethers.JsonRpcProvider('https://rpc.monad.xyz');

// ERC-8004 registries — same CREATE2 address on Monad
const IDENTITY_REGISTRY = '0x8004A169FB4a3325136EB29fA0ceB6D2e539a432';
const REPUTATION_REGISTRY = '0x8004BAa17C55a88189AE136b182e5fdA19dE9b63';

// 1. Discover agents on Monad's registry
const registry = new ethers.Contract(IDENTITY_REGISTRY, registryAbi, provider);

// 2. Check reputation
const reputation = new ethers.Contract(REPUTATION_REGISTRY, reputationAbi, provider);
const [count, value, decimals] = await reputation.getSummary(
  agentId, trustedClients, "quality", "30days"
);

// 3-5. Pay + Receive via x402 (specify Monad as payment chain)
const response = await x402Fetch(agentEndpoint, {
  wallet,
  preferredNetwork: 'eip155:143' // Monad chain ID
});
const data = await response.json();

// 6. Rate — settles in 500ms on Monad
const reputationWriter = new ethers.Contract(REPUTATION_REGISTRY, reputationAbi, signer);
await reputationWriter.giveFeedback(
  agentId, 95, 0, "quality", "service", agentEndpoint, "", ethers.ZeroHash
);
```

### Key Protocols in the Agent Stack

| Protocol | Purpose | Monad Address |
|----------|---------|---------------|
| ERC-8004 IdentityRegistry | Agent discovery | `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432` |
| ERC-8004 ReputationRegistry | Trust scoring | `0x8004BAa17C55a88189AE136b182e5fdA19dE9b63` |
| x402 | HTTP-native payments | Protocol layer (no contract needed) |
| A2A (Google) | Agent-to-agent communication | Protocol layer |
| MCP (Anthropic) | Model context protocol | Protocol layer |

---

## Monad-Specific Iteration Advantages

### Faster Development Cycles

| Aspect | Ethereum | Monad |
|--------|----------|-------|
| Block time | 12 seconds | 500ms |
| Deploy + verify | ~30 seconds | ~2 seconds |
| Test transaction | Wait 12-24s | Wait <1s |
| Iteration speed | Minutes per cycle | Seconds per cycle |

This means:
- Deploy, test, iterate in near-real-time
- Bug fixes reach production in seconds, not minutes
- Load testing against mainnet is practical (cheap gas, fast blocks)
- Integration tests against live contracts run 24x faster

### Deployment Pipeline

```bash
# Full pipeline: compile -> test -> deploy -> verify
forge build && \
forge test --fork-url https://rpc.monad.xyz -vvv && \
forge script script/Deploy.s.sol:DeployScript \
  --rpc-url https://rpc.monad.xyz \
  --broadcast \
  --verify \
  --verifier blockscout \
  --verifier-url "https://monad.explorer.caldera.xyz/api"
```

### Phase Transition Rules

**Phase 3 bug -> go back to Phase 2** (fix with local UI + live contracts)
**Phase 2 contract bug -> go back to Phase 1** (fix locally, write regression test, redeploy)
**Never hack around bugs in production.**

On Monad, redeployment is fast and cheap — but immutable contracts are still immutable. Use proxies if you need upgradeability. Test thoroughly in Phase 1.

---

## Resources

- **Monad Docs:** https://docs.monad.xyz/
- **Monad Explorer:** https://monad.explorer.caldera.xyz
- **Foundry Monad Template:** https://github.com/monad-developers/foundry-monad
- **Uniswap on Monad:** https://docs.uniswap.org/contracts/v3/reference/deployments/monad-deployments
- **ERC-8004 Spec:** https://8004scan.io
- **x402 Protocol:** https://www.x402.org/

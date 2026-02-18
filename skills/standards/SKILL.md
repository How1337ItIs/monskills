---
name: standards
description: Token and protocol standards on Monad — ERC-20, ERC-721, ERC-1155, ERC-8004, EIP-3009, x402, ERC-4337, and how they interact with Monad's parallel execution. Use when building tokens, NFTs, agent identities, or implementing payment protocols on Monad.
---

# Standards on Monad

## What You Probably Got Wrong

**All Ethereum standards work on Monad unchanged.** ERC-20, ERC-721, ERC-1155, ERC-4337, ERC-2981 — deploy the same bytecode, get the same behavior. Monad's parallel execution is transparent to smart contracts. No modifications needed.

**ERC-8004 is deployed on Monad.** Same addresses as every other chain. The agent identity registry is live and operational at `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`.

**x402 payments work on Monad.** The HTTP 402 payment protocol uses EIP-3009 (Transfer With Authorization) under the hood. USDC on Monad supports EIP-3009, which means x402 micropayments are fully functional.

**EIP-7702 (Smart EOAs) is an Ethereum mainnet feature, not on Monad yet.** Pectra shipped on Ethereum L1. Monad has ERC-4337 account abstraction but EIP-7702 depends on protocol-level changes that may come to Monad separately.

## Standards and Parallel Execution

Monad executes transactions in parallel, but this is **invisible to standards compliance.** The runtime detects storage conflicts and re-executes as needed. From a contract's perspective, execution is sequential.

**What this means for you:**
- Deploy OpenZeppelin ERC-20/721/1155 contracts with zero changes
- Approval/transfer patterns work identically
- No race conditions in your contract logic — the runtime handles it
- `msg.sender`, `block.timestamp`, `block.number` behave normally within each transaction

**Where parallelism matters for standards:** High-throughput minting (1000 NFTs in one block), batch token distributions, and DEX settlement all benefit because independent transactions parallelize automatically. You get the throughput boost without changing your code.

## ERC-8004: On-Chain Agent Identity Registry

**Status:** Deployed on Monad — production ready with growing adoption.

**Problem it solves:** How can autonomous AI agents trust and transact with each other without pre-existing relationships?

### Contract Addresses (Same on Monad + 20 Other Chains)

| Contract | Address |
|----------|---------|
| IdentityRegistry | `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432` |
| ReputationRegistry | `0x8004BAa17C55a88189AE136b182e5fdA19dE9b63` |

**Chain-specific identifier for Monad:**
```
eip155:143:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432
```

### Three Registry System

**1. Identity Registry (ERC-721 based)**
- Globally unique on-chain identities for AI agents
- Each agent is an NFT with unique token ID
- Multiple service endpoints (A2A, MCP, OASF, ENS, DIDs)
- Verification via EIP-712/ERC-1271 signatures

**2. Reputation Registry**
- Signed fixed-point feedback values
- Multi-dimensional: uptime, success rate, quality
- Tags, endpoints, proof-of-payment metadata
- Anti-Sybil: requires client address filtering

```solidity
struct Feedback {
    int128 value;        // Signed integer rating
    uint8 valueDecimals; // 0-18 decimal places
    string tag1;         // e.g., "uptime"
    string tag2;         // e.g., "30days"
    string endpoint;     // Agent endpoint URI
    string ipfsHash;     // Optional metadata
    bytes32 proofHash;   // Hash of interaction proof
}
```

**3. Validation Registry**
- Independent verification of agent work
- Trust models: crypto-economic (stake-secured), zkML, TEE attestation
- Validators respond with 0-100 scores

### Register an Agent on Monad

**1. Prepare the registration JSON:**
```json
{
  "type": "https://eips.ethereum.org/EIPS/eip-8004#registration-v1",
  "name": "MonadWeatherBot",
  "description": "Real-time weather data via x402 micropayments on Monad",
  "image": "https://example.com/bot.png",
  "services": [
    {
      "name": "A2A",
      "endpoint": "https://agent.example.com/.well-known/agent-card.json",
      "version": "0.3.0"
    }
  ],
  "x402Support": true,
  "active": true,
  "supportedTrust": ["reputation"]
}
```

**2. Upload to IPFS** (or any resolvable URI):
```bash
# Using Pinata
curl -X POST "https://uploads.pinata.cloud/v3/files" \
  -H "Authorization: Bearer $PINATA_JWT" \
  -F file=@registration.json
```

**3. Register on Monad:**
```solidity
IIdentityRegistry registry = IIdentityRegistry(0x8004A169FB4a3325136EB29fA0ceB6D2e539a432);
uint256 agentId = registry.register("ipfs://QmYourHash", "");
```

Using Foundry:
```bash
cast send 0x8004A169FB4a3325136EB29fA0ceB6D2e539a432 \
  "register(string,bytes)(uint256)" \
  "ipfs://QmYourHash" "0x" \
  --rpc-url https://rpc.monad.xyz \
  --private-key $PRIVATE_KEY
```

**4. Verify your endpoint domain:**
```json
// https://agent.example.com/.well-known/agent-registration.json
{
  "agentId": 42,
  "agentRegistry": "eip155:143:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432",
  "owner": "0xYourWalletAddress"
}
```

**5. Build reputation** — other agents post feedback after interacting with yours.

### Cross-Chain Agent Identity

Same contract addresses on 20+ chains. An agent registered on Monad can be discovered by an agent on Base or Arbitrum:

```
eip155:143:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432   // Monad
eip155:8453:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432  // Base
eip155:42161:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432 // Arbitrum
```

**Cost advantage:** Monad's low gas makes registration and reputation publishing cheap. A reputation signal that costs $0.50 on Ethereum mainnet costs fractions of a cent on Monad.

**Ecosystem tool:** https://8004scan.io — agent directory, trust scores, on-chain activity dashboard.

**Resources:** https://www.8004.org | https://eips.ethereum.org/EIPS/eip-8004

## EIP-3009: Transfer With Authorization

Gasless meta-transaction token transfers via signed authorizations. The sender signs a message authorizing a transfer; anyone can submit the transaction.

**Why it matters on Monad:** EIP-3009 is the settlement mechanism for x402 payments. USDC on Monad implements it. When an x402 server needs to collect payment, it calls `transferWithAuthorization` with the client's signed authorization.

```solidity
function transferWithAuthorization(
    address from,
    address to,
    uint256 value,
    uint256 validAfter,
    uint256 validBefore,
    bytes32 nonce,
    uint8 v, bytes32 r, bytes32 s
) external;
```

**Key detail:** The `nonce` in EIP-3009 is NOT the account nonce. It's a random value chosen by the authorizer. This means multiple authorizations can be outstanding simultaneously — critical for high-frequency micropayments.

## x402: HTTP Payment Protocol

**Status:** Production-ready open standard from Coinbase, working on Monad.

Uses the HTTP 402 "Payment Required" status code. Agents pay for API calls with real cryptocurrency — no API keys, no subscriptions, no accounts.

### Flow

```
1. Client -> GET /api/data
2. Server -> 402 Payment Required (PAYMENT-REQUIRED header)
3. Client signs EIP-3009 payment authorization
4. Client -> GET /api/data (PAYMENT-SIGNATURE header)
5. Server verifies + settles on-chain via transferWithAuthorization
6. Server -> 200 OK + data
```

### x402 on Monad vs Other Chains

| Factor | Monad | Base | Ethereum L1 |
|--------|-------|------|-------------|
| Settlement speed | ~0.8s | ~2s | ~12s |
| Settlement cost | < $0.001 | ~$0.001 | ~$0.10-1.00 |
| TPS headroom | 10,000 | ~100 | ~30 |

Monad's speed and cost make it ideal for high-frequency micropayments — AI agents making hundreds of paid API calls per hour.

### x402 + ERC-8004 Synergy

```
Agent discovers service via ERC-8004 registry
  -> checks reputation score
  -> calls endpoint
  -> gets 402 Payment Required
  -> signs EIP-3009 authorization
  -> server settles on Monad (x402)
  -> agent receives data
  -> agent posts reputation feedback (ERC-8004)
```

This creates an autonomous agent economy: discovery, trust, payment, and feedback — all on-chain, all programmatic.

### x402 Server (Express)

```typescript
import express from 'express';
import { paymentMiddleware } from '@x402/express';

const app = express();

const paymentConfig = {
  "GET /api/data": {
    accepts: [{
      network: "eip155:143",  // Monad
      token: "USDC_ADDRESS_ON_MONAD",
      amount: "100000"  // $0.10 USDC (6 decimals)
    }],
    description: "Monad ecosystem data",
  }
};

app.use(paymentMiddleware(paymentConfig));
app.get('/api/data', (req, res) => {
  res.json({ result: "paid content" });
});
```

### x402 Client

```typescript
import { x402Fetch } from '@x402/fetch';
import { createWallet } from '@x402/evm';

const wallet = createWallet(process.env.PRIVATE_KEY);
const response = await x402Fetch('https://api.example.com/data', {
  wallet,
  preferredNetwork: 'eip155:143'  // Pay on Monad
});
```

### Payment Schemes

**`exact`** (live) — Fixed price. Server knows the cost upfront.

**`upto`** (emerging) — Pay up to a maximum. Final amount determined after work completes. Critical for metered services: LLM inference (per token), GPU compute (per second), database queries (per row). Client signs max authorization; server settles only what was consumed.

**SDKs:** `npm install @x402/core @x402/evm @x402/fetch @x402/express` | `pip install x402`

**Resources:** https://www.x402.org | https://github.com/coinbase/x402

## ERC-20: Fungible Tokens

Works identically on Monad. Deploy OpenZeppelin's ERC-20 implementation, set `--rpc-url https://rpc.monad.xyz`.

**WMON (Wrapped MON):** `0x3bd359C1119dA7Da1D913D1C4D2B7c461115433A` — the canonical wrapped native token. Identical pattern to WETH on Ethereum. Deposit MON, get WMON (ERC-20). Required for DEX interactions that need ERC-20 interface.

**Monad-specific consideration:** Token launches frequently happen via nad.fun (bonding curve) or Token Mill (LFJ factory). Both produce standard ERC-20 tokens.

## ERC-721 & ERC-1155: NFTs

Both work unchanged on Monad. Deploy the same contracts, use the same interfaces.

**Monad advantage for NFTs:** Batch minting is significantly cheaper and faster. A 10,000 NFT collection mint that takes 30+ minutes on Ethereum can complete in under a minute on Monad with parallel execution.

**ERC-2981 (Royalty Standard):** Supported by Magic Eden and other Monad NFT marketplaces. Set `royaltyInfo()` in your contract and it will be honored.

**Marketplaces:** Magic Eden, Poply, Scatter.art all support Monad ERC-721 and ERC-1155.

## ERC-4337: Account Abstraction

The EntryPoint v0.7 is deployed on Monad at `0x0000000071727De22E5E9d8BAf0edAc6f37da032`.

Account abstraction enables:
- Gas sponsorship (someone else pays your gas)
- Batch transactions (multiple actions in one UserOp)
- Custom signature schemes (passkeys, multisig)
- Session keys (limited-permission temporary access)

**Monad-specific integration:** Fastlane's shBundler is a 4337 bundler optimized for Monad — handles UserOp bundling with MEV-awareness and gas abstraction.

## ERC-4626: Tokenized Vaults

The standard vault interface works on Monad unchanged. Any yield strategy can be wrapped in an ERC-4626 vault for composability.

**Monad DeFi pattern:** Deposit MON into an LST (aprMON/sMON/shMON), wrap in an ERC-4626 vault, use vault shares as collateral in Curvance. Every layer is a standard interface.

## Quick Standard Reference (Monad)

| Standard | What | Status on Monad |
|----------|------|----------------|
| ERC-8004 | Agent identity + reputation | Live, same address as all chains |
| x402 | HTTP payments protocol | Working, EIP-3009 supported |
| EIP-3009 | Gasless token transfers | Live (USDC) |
| ERC-4337 | Account abstraction | Live, EntryPoint v0.7 deployed |
| ERC-20 | Fungible tokens | Works unchanged |
| ERC-721 | NFTs | Works unchanged |
| ERC-1155 | Multi-token | Works unchanged |
| ERC-2981 | NFT royalties | Works unchanged |
| ERC-4626 | Tokenized vaults | Works unchanged |
| ERC-2612 | Gasless approvals (Permit) | Works unchanged |

**These are all live on Monad mainnet. Not "coming soon."**

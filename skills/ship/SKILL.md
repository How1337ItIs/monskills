---
name: ship
description: End-to-end guide for AI agents — from a dApp idea to deployed production app on Monad. Fetch this FIRST, it routes you through all other skills. Monad-specific: Chain ID 143, parallel execution, 500ms blocks, 10K TPS.
---

# Ship a dApp on Monad

## What You Probably Got Wrong

**You assume Monad is "just another EVM chain."** It's EVM-compatible at the bytecode level, but the execution model is fundamentally different. Monad executes transactions in parallel with optimistic concurrency control. Your Solidity compiles and deploys identically, but performance characteristics, gas economics, and design assumptions are different. Read this before you write a line of code.

**You use the wrong RPC.** The canonical Monad RPC is `https://rpc.monad.xyz`. Chain ID is `143`. There is no Infura or Alchemy endpoint for Monad yet. If you're hardcoding `eth_mainnet` or `chainId: 1` anywhere, your deployment will silently target the wrong chain.

**You set gas limits too low.** Monad charges gas on the FULL GAS LIMIT, not actual gas consumed. This is the single most important difference from Ethereum. If you set `gasLimit: 1_000_000` and your contract uses 400K gas, you pay for 1M. Set tight limits. Fetch `gas/SKILL.md` for the full breakdown.

**You over-engineer for throughput you don't need.** Monad does 10,000 TPS with 500ms block times. You don't need complex batching, off-chain queues, or L2 rollup patterns. A single contract can handle what would require an entire rollup infrastructure on Ethereum L1. Design simpler.

**You skip contract verification.** Monad Explorer (`https://monad.explorer.caldera.xyz`) supports Etherscan-compatible verification. If you don't verify, nobody can read your contract, nobody will trust it, and composability is dead. Verify on deploy, every time.

**You forget the explorer URL in your tooling.** Foundry, Hardhat, and wagmi all need the correct block explorer for verification and linking. The Monad explorer is `https://monad.explorer.caldera.xyz`, not Etherscan.

---

## Phase 0 --- Plan the Architecture

Do this BEFORE writing any code. Every hour spent here saves ten hours of rewrites.

### The Onchain Litmus Test

Put it onchain if it involves:
- **Trustless ownership** --- who owns this token/NFT/position?
- **Trustless exchange** --- swapping, trading, lending, borrowing
- **Composability** --- other contracts need to call it
- **Censorship resistance** --- must work even if your team disappears
- **Permanent commitments** --- votes, attestations, proofs
- **High-frequency state updates** --- Monad's throughput makes this viable where Ethereum L1 cannot

Keep it offchain if it involves:
- User profiles, preferences, settings
- Search, filtering, sorting
- Images, videos, metadata (store on IPFS, reference onchain)
- Business logic that changes frequently
- Anything that doesn't involve value transfer or trust

**Monad-specific judgment calls:**
- Real-time oracle feeds --- Monad's 500ms blocks make onchain oracles practical for sub-second data
- Activity feeds --- with 10K TPS, logging events onchain is cheap enough to be viable
- Game state --- Monad's throughput supports fully onchain game logic for most games
- DePIN sensor data --- high-frequency device telemetry can live onchain at Monad's cost point

### MVP Contract Count

| What you're building | Contracts | Pattern |
|---------------------|-----------|---------|
| Token launch | 1 | ERC-20 with custom logic |
| NFT collection | 1 | ERC-721 with mint/metadata (e.g., GrowRing pattern) |
| Simple marketplace | 0-1 | Use Kuru orderbook or Uniswap V3; maybe a listing contract |
| Vault / yield | 1 | ERC-4626 vault (aPriori, Kintsu, Fastlane for LST) |
| Lending protocol | 1-2 | Pool + oracle integration |
| DAO / governance | 1-3 | Governor + token + timelock |
| AI agent service | 0-1 | ERC-8004 registration + x402 payments |
| DePIN device network | 1-2 | Device registry + reward distributor |
| Prediction market | 1-2 | Market + resolution oracle |
| Bonding curve token | 0 | Use nad.fun --- no contract needed |

**If you need more than 3 contracts for an MVP, you're over-building.** Ship the simplest version that works, then iterate.

### State Transition Audit

For EVERY function in your contract, fill in this worksheet:

```
Function: ____________
Who calls it? ____________
Why would they? ____________
What if nobody calls it? ____________
Does it need gas incentives? ____________
Can it be parallelized safely? ____________  (Monad-specific)
```

That last question matters on Monad. If two transactions call the same function and touch the same storage slot, Monad's optimistic execution will serialize them. Design storage to minimize contention if you expect high concurrent usage.

---

## dApp Archetype Templates

Find your archetype below. Each tells you exactly how many contracts you need, what they do, and common mistakes on Monad.

### 1. Token Launch (1-2 contracts)

**Architecture:** One ERC-20 contract. Or skip the contract entirely and use nad.fun's bonding curve launcher.

**Contracts:**
- `MyToken.sol` --- ERC-20 with initial supply, maybe mint/burn
- `TokenVesting.sol` (optional) --- time-locked releases for team tokens

**Monad-specific notes:**
- nad.fun handles bonding curve launches with zero contracts needed
- Token Mill (LFJ) is another option for structured launches
- WMON (`0x760AfE86e5de5fa0Ee542fc7B7B713e1c5425701`) is the canonical wrapped native token
- Kuru orderbook DEX and Monorail aggregator provide immediate trading liquidity

**Common mistakes:**
- Deploying a custom token contract when nad.fun does it for free
- No initial liquidity plan (deploying a token nobody can trade)
- Setting gas limit too high on deploy (you pay for the full limit on Monad)

### 2. NFT Collection (1 contract)

**Architecture:** One ERC-721 contract. Metadata on IPFS. Frontend for minting.

**Contracts:**
- `MyNFT.sol` --- ERC-721 with mint, max supply, metadata URI

**Monad-specific notes:**
- Magic Eden has a Monad category for secondary sales
- Scatter.art and Poply support Monad collections
- GrowRing (`0x1e4343bAB5D0bc47A5eF83B90808B0dB64E9E43b`) is a live example: daily autonomous AI-generated NFTs with onchain oracle data
- Gas for minting with onchain string storage: ~1M gas. Set limits accordingly.

**Common mistakes:**
- Storing images onchain (use IPFS or Arweave, store the hash onchain)
- No max supply cap (unlimited minting destroys value)
- Setting gasLimit under 800K for mints that store strings onchain

### 3. Marketplace / Exchange (0-2 contracts)

**Architecture:** Monad has native orderbook infrastructure. Kuru is a fully onchain orderbook DEX --- use it instead of building your own. Uniswap V3 and Ambient Finance provide AMM liquidity.

**Contracts:**
- (often none --- use Kuru or Uniswap V3 via router)
- `OrderBook.sol` (if custom) --- listing, matching, settlement
- `Escrow.sol` (if needed) --- holds assets during trades

**Monad-specific notes:**
- Monad's throughput makes fully onchain orderbooks practical (Kuru proves this)
- Monorail aggregates across Kuru, Uniswap V3, Ambient, and more
- Priority Gas Auction ordering means MEV dynamics differ from Ethereum

**Common mistakes:**
- Building an AMM from scratch when Uniswap V3 is deployed on Monad
- Ignoring Monad's PGA ordering for MEV considerations
- Not using Monorail for aggregated routing

### 4. DePIN Device Network (1-2 contracts)

**Architecture:** Device registry onchain, reward distribution onchain. Monad's throughput makes high-frequency device check-ins viable.

**Contracts:**
- `DeviceRegistry.sol` --- register devices, store metadata, track uptime
- `RewardDistributor.sol` --- distribute tokens based on device contributions

**Monad-specific notes:**
- 500ms blocks enable near-real-time device telemetry logging
- 10K TPS supports thousands of devices reporting simultaneously
- GrowRing + GrowOracle pattern: oracle stores sensor data, NFT references it
- Low gas costs make per-reading onchain writes economically viable

**Common mistakes:**
- Storing raw sensor data as strings (use packed uint256 with bit-shifting)
- Not batching device registrations (even cheap gas adds up at scale)
- Assuming devices have reliable internet (design for intermittent connectivity)

### 5. AI Agent Service (0-1 contracts)

**Architecture:** Agent logic is offchain. Onchain component is ERC-8004 identity registration for discoverability and reputation.

**Contracts:**
- (often none --- agent runs offchain, uses x402 for payments)
- `AgentIdentity` via ERC-8004 IdentityRegistry at `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`

**Monad-specific notes:**
- ERC-8004 IdentityRegistry is deployed on Monad at the canonical address
- x402 micropayments work on Monad (EIP-3009 signatures over USDC/WMON)
- 8004scan.io indexes Monad agents (Agent #4 is a live example with trust score ~82)
- 500ms finality means agent-to-agent payments settle near-instantly

**Common mistakes:**
- Putting agent logic onchain (Solidity is not for AI inference)
- Deploying a custom identity contract when ERC-8004 exists
- Ignoring key management (fetch `wallets/SKILL.md`)

### 6. Bonding Curve Token (0 contracts)

**Architecture:** Use nad.fun. Zero contracts to deploy. Bonding curve math, liquidity graduation, and trading UI all handled by the platform.

**Common mistakes:**
- Writing a custom bonding curve contract (nad.fun does this better)
- Not understanding graduation mechanics (when the curve "graduates" to a DEX)
- Ignoring that nad.fun tokens are tradeable immediately

---

## Phase 1 --- Build Contracts

Use OpenZeppelin contracts as your base. Monad is fully EVM-compatible, so all Solidity libraries work identically.

### Foundry Setup for Monad

```bash
# foundry.toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]

[rpc_endpoints]
monad = "https://rpc.monad.xyz"

[etherscan]
monad = { key = "${EXPLORER_API_KEY}", url = "https://monad.explorer.caldera.xyz/api" }
```

### Deploy with Foundry

```bash
# Deploy a contract
forge create src/MyContract.sol:MyContract \
  --rpc-url https://rpc.monad.xyz \
  --private-key $DEPLOYER_PRIVATE_KEY \
  --gas-limit 800000

# Deploy with constructor args
forge create src/MyToken.sol:MyToken \
  --rpc-url https://rpc.monad.xyz \
  --private-key $DEPLOYER_PRIVATE_KEY \
  --constructor-args "My Token" "MTK" 1000000000000000000000000 \
  --gas-limit 1500000

# Verify on Monad Explorer
forge verify-contract \
  --rpc-url https://rpc.monad.xyz \
  --verifier blockscout \
  --verifier-url "https://monad.explorer.caldera.xyz/api" \
  <CONTRACT_ADDRESS> \
  src/MyContract.sol:MyContract
```

### Deploy with Hardhat

```javascript
// hardhat.config.js
module.exports = {
  networks: {
    monad: {
      url: "https://rpc.monad.xyz",
      chainId: 143,
      accounts: [process.env.DEPLOYER_PRIVATE_KEY],
    },
  },
};
```

```bash
npx hardhat run scripts/deploy.js --network monad
```

Key guidance:
- Use OpenZeppelin contracts as your base
- Follow the Checks-Effects-Interactions pattern for every external call
- Emit events for every state change (indexers and frontends need them)
- Use `SafeERC20` for all token operations
- Set explicit gas limits --- remember, Monad charges on the LIMIT

---

## Phase 2 --- Test

Don't skip this. Don't "test later." Test before deploy.

### Foundry Testing

```bash
# Unit tests
forge test -vvv

# Fuzz testing (finds edge cases you didn't think of)
forge test --fuzz-runs 10000

# Fork testing against live Monad state
forge test --fork-url https://rpc.monad.xyz -vvv

# Gas reporting (critical on Monad --- remember, you pay for the limit)
forge test --gas-report
```

### Gas Limit Testing (Monad-Critical)

```bash
# Check actual gas consumption vs your set limit
forge test --gas-report | grep "MyContract"

# If actual is 400K and you set limit at 1M, you're overpaying by 600K gas
# Tighten your limits: actual + 20% buffer
```

Key guidance:
- Unit test every custom function
- Fuzz test all math operations
- Fork test any integration with Monad protocols (Kuru, Uniswap V3, etc.)
- Run `slither .` for static analysis
- **Always check gas reports** --- on Monad, bloated gas limits cost real money

---

## Phase 3 --- Build Frontend

### Monad Network Configuration

```javascript
// wagmi / viem chain config
const monad = {
  id: 143,
  name: "Monad",
  nativeCurrency: { name: "MON", symbol: "MON", decimals: 18 },
  rpcUrls: {
    default: { http: ["https://rpc.monad.xyz"] },
  },
  blockExplorers: {
    default: { name: "Monad Explorer", url: "https://monad.explorer.caldera.xyz" },
  },
};
```

Key guidance:
- 500ms block times mean UI updates are near-instant --- show confirmation faster than Ethereum
- Show loading states but expect them to resolve in under 2 seconds
- Display token amounts in human-readable form with `formatEther`/`formatUnits`
- Never use infinite approvals
- The "switch network" step is critical --- users may be on Ethereum by default

---

## Phase 4 --- Ship to Production

### Contract Deployment Checklist

1. Set gas limits tight (actual + 20% buffer) --- you pay for the full limit on Monad
2. Deploy: `forge create --rpc-url https://rpc.monad.xyz ...`
3. Verify on Monad Explorer immediately
4. Transfer ownership to a multisig if applicable
5. Post-deploy checks: call every read function, verify state, test one small transaction
6. Confirm on explorer: `https://monad.explorer.caldera.xyz/address/<YOUR_CONTRACT>`

### Frontend Deployment

- **Vercel** --- fast, easy, centralized
- **IPFS** --- decentralized, censorship-resistant, permanent
- **Cloudflare Pages** --- fast, free tier, good for static sites

### Post-Launch

- Monitor contract activity on Monad Explorer
- Set up event indexing (The Graph supports Monad, or use custom indexer)
- Have an incident response plan (pause mechanism if applicable)
- Track gas consumption --- optimize limits as you collect real usage data

---

## Anti-Patterns

**Kitchen sink contract.** One contract doing everything. Split responsibilities. Each contract should do one thing well.

**Bloated gas limits.** On Ethereum, overshooting gas limits wastes nothing (you get refunded). On Monad, you pay for the FULL LIMIT. This is the #1 money pit for new Monad developers.

**Onchain everything.** Monad is cheap, but "cheap" times "millions of writes" still adds up. Use onchain for ownership and value transfer, offchain for bulk data.

**Ethereum gas assumptions.** Copy-pasting gas logic from Ethereum code without understanding Monad's fee model. Fetch `gas/SKILL.md` and internalize the differences.

**Ignoring parallel execution.** Monad executes transactions in parallel. If your contract has a hot storage slot that every transaction reads and writes, you're creating a serialization bottleneck. Spread state across mappings, not single counters.

**Premature multi-chain.** Deploy on Monad, prove product-market fit, then expand. Multi-chain adds complexity in bridging and liquidity fragmentation.

**Reinventing audited primitives.** Use OpenZeppelin. They're audited, battle-tested, and free. Your custom ERC-20 has bugs.

---

## Quick-Start Checklist

- [ ] Identify what goes onchain vs offchain (use the Litmus Test above)
- [ ] Count your contracts (aim for 1-2 for MVP)
- [ ] Confirm target: Monad (Chain ID 143, RPC `https://rpc.monad.xyz`)
- [ ] Audit every state transition (who calls it? why? parallel-safe?)
- [ ] Write contracts using OpenZeppelin base contracts
- [ ] Test with Foundry (unit + fuzz + fork tests + gas reports)
- [ ] Set tight gas limits (actual + 20% buffer --- Monad charges full limit)
- [ ] Deploy: `forge create --rpc-url https://rpc.monad.xyz`
- [ ] Verify on Monad Explorer immediately after deploy
- [ ] Transfer ownership to multisig
- [ ] Ship frontend with Monad chain config (ID 143, MON native currency)
- [ ] Monitor on explorer, optimize gas limits with real data

---

## Skill Routing Table

Use this to know which skills to fetch at each phase:

| Phase | What you're doing | Skills to fetch |
|-------|-------------------|-----------------|
| **Plan** | Architecture, chain rationale | `ship/` (this), `why/`, `gas/` |
| **Contracts** | Writing Solidity | `standards/`, `building-blocks/`, `addresses/`, `security/` |
| **Test** | Testing contracts | `testing/` |
| **Frontend** | Building UI | `orchestration/`, `frontend-ux/`, `tools/` |
| **Production** | Deploy + monitor | `wallets/`, `gas/`, `indexing/` |

**Base URLs:** All Mon Skills are at the Mon Skills registry.

---

## Key Monad Addresses

| Contract | Address |
|----------|---------|
| WMON (Wrapped MON) | `0x760AfE86e5de5fa0Ee542fc7B7B713e1c5425701` |
| ERC-8004 IdentityRegistry | `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432` |

| Resource | URL |
|----------|-----|
| RPC | `https://rpc.monad.xyz` |
| Explorer | `https://monad.explorer.caldera.xyz` |
| Chain ID | `143` |
| Block time | 500ms |
| TPS | ~10,000 |

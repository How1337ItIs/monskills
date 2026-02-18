---
name: addresses
description: Verified contract addresses for major protocols on Monad (Chain ID 143). Use this instead of guessing or hallucinating addresses. Includes WMON, Uniswap V3, ERC-8004, nad.fun, infrastructure contracts, and community tokens. NEVER guess a Monad address — wrong addresses mean lost funds. Always verify on the Monad Explorer before sending transactions.
---

# Contract Addresses on Monad

> **CRITICAL:** Never hallucinate a Monad contract address. Monad addresses are DIFFERENT from Ethereum, Arbitrum, Base, and every other chain. If an address isn't listed here, look it up on the Monad Explorer or the protocol's official docs before using it. Wrong addresses mean lost funds — permanently.

> **CRITICAL FOR AI AGENTS:** You cannot assume that a contract deployed on Ethereum exists at the same address on Monad. Even protocols that use CREATE2 for deterministic deployment may have different addresses on Monad due to different deployer nonces, different bytecode versions, or simply not being deployed yet. ALWAYS VERIFY.

**Chain:** Monad (Chain ID 143)
**Explorer:** https://monad.explorer.caldera.xyz
**RPC:** https://rpc.monad.xyz (25 rps rate limit)
**Last Verified:** February 2026

---

## Native Token

| Token | Address | Notes |
|-------|---------|-------|
| MON | Native (no contract address) | Monad's native gas token, like ETH on Ethereum |
| WMON (Wrapped MON) | `0x760AfE86e5de5fa0Ee542fc7B7B713e1c5425701` | ERC-20 wrapped version of MON |

**Note:** An alternate WMON address (`0x3bd359C1119dA7Da1D913D1C4D2B7c461115433A`) appears in some protocol deployments (including Uniswap). Verify which WMON a protocol expects before interacting.

---

## Uniswap V3

Uniswap V3 is live on Monad. These addresses are COMPLETELY DIFFERENT from Ethereum mainnet. Do not use Ethereum Uniswap addresses on Monad.

**Reference:** https://docs.uniswap.org/contracts/v3/reference/deployments/monad-deployments

| Contract | Address | Status |
|----------|---------|--------|
| UniswapV3Factory | `0x204faca1764b154221e35c0d20abb3c525710498` | Deployed |
| SwapRouter02 | `0xfe31f71c1b106eac32f1a19239c9a9a72ddfb900` | Deployed |
| QuoterV2 | `0x661e93cca42afacb172121ef892830ca3b70f08d` | Deployed |
| NonfungiblePositionManager | `0x7197e214c0b767cfb76fb734ab638e2c192f4e53` | Deployed |
| UniversalRouter | `0x0d97dc33264bfc1c226207428a79b26757fb9dc3` | Deployed |
| TickLens | `0xf025e0fe9e331a0ef05c2ad3c4e9c64b625cda6f` | Deployed |
| Multicall (Uniswap) | `0xd1b797d92d87b688193a2b976efc8d577d204343` | Deployed |
| V3Migrator | `0x7078c4537c04c2b2e52ddba06074dbdacf23ca15` | Deployed |

---

## AI & Agent Standards

### ERC-8004 (CREATE2 — same address on all chains)

| Contract | Address | Status |
|----------|---------|--------|
| IdentityRegistry | `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432` | Deployed |
| ReputationRegistry | `0x8004BAa17C55a88189AE136b182e5fdA19dE9b63` | Deployed |

These use CREATE2 deterministic deployment — same address on Monad, Ethereum, Base, Arbitrum, and 20+ other chains.

---

## nad.fun (Token Launchpad)

Native Monad token launcher. Click-and-deploy tokens with bonding curves.

| Contract | Address | Status |
|----------|---------|--------|
| DEX Factory | `0x6B5F564339DbAD6b780249827f2198a841FEB7F3` | Deployed |
| DEX Router | `0x0B79d71AE99528D1dB24A4148b5f4F865cc2b137` | Deployed |
| Bonding Curve | `0xA7283d07812a02AFB7C09B60f8896bCEA3F90aCE` | Deployed |
| Bonding Curve Router | `0x6F6B8F1a20703309951a5127c45B49b1CD981A22` | Deployed |
| Lens | `0x7e78A8DE94f21804F7a17F4E8BF9EC2c872187ea` | Deployed |

**Source:** https://github.com/Naddotfun/contract-v3-abi

---

## Infrastructure Contracts

### Canonical Deployments (from Monad docs)

| Contract | Address | Notes |
|----------|---------|-------|
| Multicall3 | `0xcA11bde05977b3631167028862bE2a173976CA11` | Same as other chains |
| Permit2 | `0x000000000022d473030f116ddee9f6b43ac78ba3` | CREATE2, same on all chains |
| Create2Deployer | `0x13b0D85CcB8bf860b6b79AF3029fCA081AE9beF2` | Monad canonical |
| Foundry Deterministic Deployer | `0x4e59b44847b379578588920ca78fbf26c0b4956c` | Arachnid's, same on all chains |

### Account Abstraction (ERC-4337)

| Contract | Address | Notes |
|----------|---------|-------|
| EntryPoint v0.6 | `0x5FF137D4b0FDCD49DcA30c7CF57E578a026d2789` | CREATE2, same on all chains |
| EntryPoint v0.7 | `0x0000000071727De22E5E9d8BAf0edAc6f37da032` | CREATE2, same on all chains |
| SimpleAccount | `0x914d7Fec6aaC8cd542e72Bca78B30650d45643d7` | Monad deployment |

### Safe (Multisig)

| Contract | Address | Notes |
|----------|---------|-------|
| Safe | `0x69f4D1788e39c87893C980c06EdF4b7f686e2938` | Monad deployment |
| SafeL2 | `0xfb1bffC9d739B8D520DaF37dF666da4C687191EA` | Monad deployment |
| MultiSend | `0x998739BFdAAdde7C933B942a68053933098f9EDa` | Monad deployment |

---

## Community & Ecosystem Tokens

### GanjaMon Project (Example: Live NFT + Token on Monad)

| Contract | Address | Type |
|----------|---------|------|
| $MON (GanjaMon token) | `0x0eb75e7168af6ab90d7415fe6fb74e10a70b5c0b` | ERC-20 |
| GrowRing NFT | `0x1e4343bAB5D0bc47A5eF83B90808B0dB64E9E43b` | ERC-721 |
| GrowOracle | `0xc532820dE55363633263f6a95Fa0762eD86E8425` | Oracle |
| GrowAuction | `0xc07cA3A855b9623Db3aA733b86DAF2fa8EA9A5A4` | Auction |

---

## What Is NOT on Monad (Do Not Assume)

Many protocols from Ethereum have NOT deployed on Monad, or have deployed at different addresses. Do not copy-paste addresses from other chains.

**Protocols to verify before using:**
- Aave, Compound, Curve, Balancer — check DeFi Llama for Monad TVL
- Chainlink price feeds — check Chainlink docs for Monad support
- OpenSea Seaport — check OpenSea for Monad support
- ENS — does not exist on Monad (Monad has no native name service equivalent yet)
- Lido, Rocket Pool — ETH liquid staking, not applicable to MON

**General rule:** If a protocol is listed in the Ethereum addresses skill but not listed here, it is NOT confirmed on Monad. Verify before using.

---

## How to Verify Addresses

```bash
# Check bytecode exists on Monad
cast code <ADDRESS> --rpc-url https://rpc.monad.xyz

# Check if it's an ERC-20 token
cast call <ADDRESS> "name()(string)" --rpc-url https://rpc.monad.xyz
cast call <ADDRESS> "symbol()(string)" --rpc-url https://rpc.monad.xyz
cast call <ADDRESS> "decimals()(uint8)" --rpc-url https://rpc.monad.xyz

# Check if it's an ERC-721 NFT
cast call <ADDRESS> "supportsInterface(bytes4)(bool)" "0x80ac58cd" --rpc-url https://rpc.monad.xyz
```

**Cross-reference:** Protocol docs -> Monad Explorer -> GitHub deployments -> DeFi Llama.

---

## Address Discovery Resources

- **Monad Docs (Network Info):** https://docs.monad.xyz/developer-essentials/network-information
- **Monad Explorer:** https://monad.explorer.caldera.xyz
- **Monad Ecosystem:** https://www.monad.xyz/ecosystem
- **Uniswap Monad Deployments:** https://docs.uniswap.org/contracts/v3/reference/deployments/monad-deployments
- **DeFi Llama (Monad):** https://defillama.com/chain/monad
- **nad.fun ABI:** https://github.com/Naddotfun/contract-v3-abi
- **ERC-8004 Registry:** https://8004scan.io

## Cross-Chain Address Rules

- **CREATE2 deployments** (same address on Monad and other chains): Permit2, Multicall3, ERC-4337 EntryPoint, ERC-8004 registries, Arachnid's Deployer
- **Different addresses on Monad:** WMON, Uniswap V3 (all contracts), Safe, nad.fun, all ecosystem tokens
- **Does not exist on Monad:** ENS, Lido/rETH, L2 bridge contracts, Chainlink CCIP (verify availability)

---

> **All addresses should be verified onchain via `cast code` before sending any transaction. Presence in this document does NOT guarantee safety or current deployment status. Always verify on the Monad Explorer before interacting with any contract.**

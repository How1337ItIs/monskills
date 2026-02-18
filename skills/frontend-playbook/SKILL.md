---
name: frontend-playbook
description: The complete build-to-production pipeline for Monad dApps. Local dev with forked Monad, wagmi v2 chain config, deployment to Vercel/Cloudflare/IPFS, and the full production checklist. Covers scaffold setup, fork mode, and what's different about shipping on a 500ms block time chain.
---

# Frontend Playbook for Monad

## What You Probably Got Wrong

**"I'll use a local Hardhat/Anvil chain for development."** Wrong. A blank local chain has no protocols, no tokens, no state. `anvil --fork-url https://rpc.monad.xyz` gives you a copy of real Monad with all deployed contracts, real token balances, and real protocol state. Always fork.

**"I'll just add Monad's RPC to my existing Ethereum project."** You need a proper chain definition — chain ID 143, native currency MON (not ETH), correct block explorer URL. Without these, wallet interactions silently break: wrong chain detection, broken explorer links, "ETH" displayed instead of "MON".

**"I set up polling at 12 seconds like Ethereum."** Monad produces blocks every 500ms. With 12-second polling, your UI is 24 blocks behind. Set polling to 2-4 seconds for normal use, or use WebSockets for real-time applications.

**"I deployed to production and it works."** Did you test the wallet connection flow? Did you verify MetaMask adds Monad correctly? Did you check that all explorer links point to `monad.explorer.caldera.xyz` and not `etherscan.io`? Did you confirm the native token shows as MON? Production on Monad requires a chain-specific verification pass.

---

## Project Scaffolding

### Option 1: Scaffold-ETH 2 (Recommended for Contract + Frontend)

```bash
npx create-eth@latest
# Select: foundry, name your project
cd <project-name>
yarn install
```

Then configure for Monad (see Chain Configuration below).

### Option 2: Vite + wagmi + viem (Lightweight Frontend Only)

```bash
npm create vite@latest my-monad-dapp -- --template react-ts
cd my-monad-dapp
npm install wagmi viem @tanstack/react-query @rainbow-me/rainbowkit
```

### Option 3: Next.js + wagmi (Full-Stack)

```bash
npx create-next-app@latest my-monad-dapp --typescript --tailwind --app
cd my-monad-dapp
npm install wagmi viem @tanstack/react-query @rainbow-me/rainbowkit
```

---

## Chain Configuration

### The Monad Chain Definition

This is the single source of truth for Monad's chain config. Use it everywhere.

```typescript
// lib/chains/monad.ts
import { defineChain } from 'viem';

export const monad = defineChain({
  id: 143,
  name: 'Monad',
  nativeCurrency: {
    name: 'MON',
    symbol: 'MON',
    decimals: 18,
  },
  rpcUrls: {
    default: {
      http: ['https://rpc.monad.xyz'],
      webSocket: ['wss://rpc.monad.xyz'],
    },
  },
  blockExplorers: {
    default: {
      name: 'Monad Explorer',
      url: 'https://monad.explorer.caldera.xyz',
    },
  },
  testnet: false,
});
```

### wagmi v2 Configuration

```typescript
// lib/wagmi.ts
import { createConfig, http } from 'wagmi';
import { monad } from './chains/monad';
import { getDefaultConfig } from '@rainbow-me/rainbowkit';

// Option A: With RainbowKit
export const config = getDefaultConfig({
  appName: 'My Monad dApp',
  projectId: process.env.NEXT_PUBLIC_WALLETCONNECT_ID!,
  chains: [monad],
  transports: {
    [monad.id]: http(
      process.env.NEXT_PUBLIC_MONAD_RPC || 'https://rpc.monad.xyz'
    ),
  },
  pollingInterval: 2_000,
});

// Option B: Without RainbowKit
export const config = createConfig({
  chains: [monad],
  transports: {
    [monad.id]: http(
      process.env.NEXT_PUBLIC_MONAD_RPC || 'https://rpc.monad.xyz'
    ),
  },
  pollingInterval: 2_000,
});
```

### Scaffold-ETH 2 Configuration

```typescript
// scaffold.config.ts
import { monad } from './lib/chains/monad';

const scaffoldConfig = {
  targetNetworks: [monad],
  pollingInterval: 2000,
  rpcOverrides: {
    [monad.id]: process.env.NEXT_PUBLIC_MONAD_RPC || 'https://rpc.monad.xyz',
  },
} as const satisfies ScaffoldConfig;

export default scaffoldConfig;
```

---

## Fork Mode — Local Development

### Why Fork, Not Empty Chain

```
Empty chain (WRONG)                  Fork of Monad (CORRECT)
- No deployed protocols              - All live contracts available
- No tokens                          - Real token balances
- No state                           - Real protocol state
- Testing in isolation               - Test against production state
```

### Setup with Anvil (Foundry)

```bash
# Terminal 1: Fork Monad
anvil --fork-url https://rpc.monad.xyz --block-time 1

# Terminal 2: Deploy your contracts to the fork
forge script script/Deploy.s.sol --rpc-url http://localhost:8545 --broadcast

# Terminal 3: Frontend
yarn dev  # or npm run dev
```

### Fork Mode Chain ID

When forking, Anvil runs with chain ID 31337. Your frontend must target `chains.foundry` during development, NOT `monad`:

```typescript
// Development config
import { foundry } from 'viem/chains';

const isDev = process.env.NODE_ENV === 'development';

const scaffoldConfig = {
  targetNetworks: [isDev ? foundry : monad],
  // ...
};
```

**Switch to `monad` only when deploying contracts to the real network and building for production.**

### Block Mining in Fork Mode

```bash
# Enable automatic block mining (required for timestamp-dependent logic)
cast rpc anvil_setIntervalMining 1
```

Without this, `block.timestamp` stays frozen. Deadlines, vesting, and any time-dependent logic will break silently.

**Better: Add `--block-time 1` to your fork command:**
```bash
anvil --fork-url https://rpc.monad.xyz --block-time 1
```

### Impersonating Accounts

Test with real whale accounts on your fork:

```bash
# Impersonate a whale address for testing
cast rpc anvil_impersonateAccount "0xWhaleAddress"

# Send tokens from whale to your test account
cast send TOKEN_ADDRESS "transfer(address,uint256)" YOUR_ADDRESS AMOUNT \
  --from 0xWhaleAddress --rpc-url http://localhost:8545 --unlocked
```

---

## External Contracts

Any contract you didn't deploy (tokens, protocols, etc.) must be registered before your frontend hooks can use it.

### Scaffold-ETH 2

```typescript
// packages/nextjs/contracts/externalContracts.ts
export default {
  143: {  // Monad chain ID
    USDC: {
      address: "0xUSCDAddressOnMonad",
      abi: erc20Abi,
    },
    UniswapRouter: {
      address: "0xRouterAddress",
      abi: routerAbi,
    },
  },
} as const;
```

**Do this BEFORE building frontend components.** Scaffold hooks (`useScaffoldReadContract`, `useScaffoldWriteContract`) only work with registered contracts.

### wagmi / viem (Without Scaffold)

```typescript
// No registration needed — pass address and ABI directly
const { data: balance } = useReadContract({
  address: '0xTokenAddress',
  abi: erc20Abi,
  functionName: 'balanceOf',
  args: [userAddress],
});
```

---

## Deploying to Production

### Option 1: Vercel (Simplest)

For a standard Next.js project:

```bash
npm install -g vercel
vercel
```

For Scaffold-ETH 2 monorepo:
1. Set Root Directory to `packages/nextjs`
2. Set Install Command to `cd ../.. && yarn install`
3. Add environment variables: `NEXT_PUBLIC_MONAD_RPC`, `NEXT_PUBLIC_WALLETCONNECT_ID`

### Option 2: Cloudflare Pages

```bash
# Build static output
npm run build

# Deploy to Cloudflare Pages
npx wrangler pages deploy out/ --project-name=my-monad-dapp
```

For Next.js with Cloudflare Pages:
```bash
# next.config.ts must include:
# output: 'export'  (for static) or use @cloudflare/next-on-pages (for SSR)
```

### Option 3: IPFS (Fully Decentralized)

```bash
cd packages/nextjs
rm -rf .next out

NEXT_PUBLIC_PRODUCTION_URL="https://your-domain.com" \
  NEXT_PUBLIC_IPFS_BUILD=true \
  NEXT_PUBLIC_IGNORE_BUILD_ERROR=true \
  yarn build

# Upload to IPFS (use Pinata, web3.storage, or BuidlGuidl IPFS)
npx @pinata/sdk upload out/
# or
yarn bgipfs upload out
```

**IPFS routing requirement:** Set `trailingSlash: true` in `next.config.ts`. Without it, all routes except `/` return 404 on IPFS gateways.

```typescript
// next.config.ts — IPFS-safe config
const isIpfs = process.env.NEXT_PUBLIC_IPFS_BUILD === "true";
if (isIpfs) {
  nextConfig.output = "export";
  nextConfig.trailingSlash = true;
  nextConfig.images = { unoptimized: true };
}
```

---

## Environment Variables

```bash
# .env.local (never commit this)
NEXT_PUBLIC_MONAD_RPC=https://rpc.monad.xyz          # Or your dedicated provider
NEXT_PUBLIC_WALLETCONNECT_ID=your_walletconnect_id    # For RainbowKit
NEXT_PUBLIC_PRODUCTION_URL=https://your-domain.com    # For OG metadata
```

**Public RPC is fine for development** and light production use. For high-traffic dApps, get a dedicated endpoint from QuickNode or other Monad RPC providers.

---

## Go to Production — Complete Checklist

When it's time to ship, follow this exact sequence.

### Step 1: Code Review

- [ ] Monad chain config is correct (ID 143, MON native token, correct RPC)
- [ ] `pollingInterval` is 2000-4000ms
- [ ] All explorer links point to `monad.explorer.caldera.xyz`
- [ ] Native token displays as "MON" everywhere (not "ETH")
- [ ] All addresses use proper display components
- [ ] All amounts show human-readable values with USD
- [ ] Every transaction button has its own loading state + disabled prop
- [ ] Approve flow works: connect -> switch network -> approve -> action
- [ ] No duplicate h1 matching header
- [ ] No raw hex addresses displayed
- [ ] No hardcoded testnet values in production code
- [ ] Gas limits are reasonable (not wildly over-estimated)

### Step 2: Contract Verification

- [ ] All deployed contract addresses match what the frontend references
- [ ] Contracts are verified on Monad Explorer (source code visible)
- [ ] ABIs in frontend match deployed contract ABIs

### Step 3: Metadata

- [ ] OG image exists and URL is absolute with production domain
- [ ] OG title and description are set (not defaults)
- [ ] Twitter card metadata is set
- [ ] Browser tab title is correct
- [ ] Favicon is custom (not default)

### Step 4: Build and Deploy

```bash
# Clean build
rm -rf .next out dist

# Set production URL for OG metadata
NEXT_PUBLIC_PRODUCTION_URL="https://your-domain.com" npm run build

# Verify build output
ls out/*/index.html    # Routes exist (if static export)

# Deploy
vercel --prod          # Vercel
# or
npx wrangler pages deploy out/ --project-name=my-dapp  # Cloudflare
```

### Step 5: Post-Deploy Verification

- [ ] Site loads without JavaScript errors
- [ ] Wallet connects and detects Monad (chain ID 143)
- [ ] Wrong network shows "Switch to Monad" button
- [ ] A test transaction confirms within ~1 second
- [ ] Explorer links open correct pages on Monad Explorer
- [ ] OG metadata unfurls correctly when shared (check with og-image debuggers)
- [ ] Mobile wallet connection works (WalletConnect)

### Step 6: Performance Baseline

With Monad's 500ms blocks, your frontend can be more responsive than any Ethereum dApp. Verify:

- [ ] State reads refresh every 2-4 seconds (not stale)
- [ ] Transaction feedback appears within ~1 second of wallet confirmation
- [ ] No unnecessary loading spinners that flash for <500ms
- [ ] WebSocket connections stable (if using real-time features)

---

## Monad vs Ethereum — Frontend Differences Summary

| Aspect | Ethereum | Monad |
|--------|----------|-------|
| Block time | ~12 seconds | 500ms |
| Polling interval | 12-30 seconds | 2-4 seconds |
| Confirmation UX | Spinner for 12-30s | Brief disable, instant success |
| Chain ID | 1 (mainnet) | 143 |
| Native token | ETH | MON |
| Block explorer | etherscan.io | monad.explorer.caldera.xyz |
| Gas on revert | Charged consumed gas | Charged full gas limit |
| Block gas limit | 30M | 200M |
| Tx gas limit | 30M | 30M |
| Multicall capacity | Limited by 30M gas | Higher throughput via parallel exec |
| ENS | Native support | Not native (Ethereum L1 only) |
| Wallet support | All EVM wallets | All EVM wallets (add as custom network) |

---

## Don't Do These

- Do not use `pollingInterval: 30000` — that's 60 blocks behind on Monad
- Do not show "ETH" anywhere — the native token is MON
- Do not link to etherscan.io — use monad.explorer.caldera.xyz
- Do not use chain ID 1 — Monad is 143
- Do not set gas limits to 30M "just in case" — reverts charge the full limit
- Do not show 15-second loading spinners — Monad confirms in <1 second
- Do not use `yarn chain` for development — fork real Monad with Anvil
- Do not hardcode API keys in committed config files — use `.env.local`

---

## Resources

- **Monad Documentation:** https://docs.monad.xyz
- **Monad Explorer:** https://monad.explorer.caldera.xyz
- **Monad RPC:** https://rpc.monad.xyz
- **viem:** https://viem.sh
- **wagmi:** https://wagmi.sh
- **RainbowKit:** https://rainbowkit.com
- **Scaffold-ETH 2:** https://docs.scaffoldeth.io
- **Foundry (Anvil):** https://book.getfoundry.sh

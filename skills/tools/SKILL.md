---
name: tools
description: Development tools, frameworks, libraries, RPCs, and block explorers for building on Monad. What actually works today — Foundry, Hardhat, viem, web3.py, Blockscout MCP, x402 SDKs, and contract verification. Use when setting up a dev environment, choosing tools, deploying contracts, or when an AI agent needs to discover what's available on Monad.
---

# Monad Development Tools

## What You Probably Got Wrong

**Foundry and Hardhat both work on Monad with zero changes.** Point at `--rpc-url https://rpc.monad.xyz`, set chain ID 143, and everything works. No custom plugins, no Monad-specific forks.

**Contract verification uses both MonadVision and Monadscan.** MonadVision is Sourcify-based; Monadscan is Etherscan-compatible. The Hardhat Monad template verifies on both simultaneously. Foundry uses `forge verify-contract` with the Sourcify API endpoint.

**Blockscout MCP gives AI agents structured blockchain data.** URL: `https://mcp.blockscout.com/mcp` — a Model Context Protocol server for transaction, address, contract, and token queries. This is cutting-edge infrastructure specifically useful for LLM-powered agents.

**The testnet explorer URL is stale.** If you have `monad.explorer.caldera.xyz` in training data, that was testnet. Mainnet explorers are MonadVision and Monadscan.

**x402 SDKs are production-ready.** TypeScript, Python, and Go libraries for HTTP micropayments. These are not experimental.

## Tool Discovery Pattern for AI Agents

When an agent needs to interact with Monad:

1. **Read operations:** Blockscout MCP or Monadscan API
2. **Write operations:** Foundry `cast send` or viem
3. **Contract exploration:** abi.ninja (browser) or `cast interface` (CLI)
4. **Testing:** Fork Monad with `anvil`, test locally
5. **Deployment:** `forge create` or `forge script`
6. **Verification:** `forge verify-contract` or Hardhat verify task
7. **Aggregated swaps:** Monorail API or Kuru Flow

## Foundry

Foundry is the default toolchain for Monad development. `forge`, `cast`, and `anvil` all work.

### Configuration

```toml
# foundry.toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]

[rpc_endpoints]
monad = "https://rpc.monad.xyz"
```

### Essential cast Commands

```bash
# Set RPC for all commands
export ETH_RPC_URL=https://rpc.monad.xyz

# Read contract state
cast call 0xContractAddr "balanceOf(address)(uint256)" 0xWallet

# Send transaction
cast send 0xContractAddr "transfer(address,uint256)" 0xTo 1000000 \
  --private-key $PRIVATE_KEY

# Check MON balance (native token)
cast balance 0xWallet

# Get current gas price
cast gas-price

# Decode calldata
cast 4byte-decode 0xa9059cbb...

# Get block info
cast block latest

# Call a view function on the ERC-8004 registry
cast call 0x8004A169FB4a3325136EB29fA0ceB6D2e539a432 \
  "getAgentURI(uint256)(string)" 42

# Fork Monad locally for testing
anvil --fork-url https://rpc.monad.xyz

# Deploy a contract
forge create src/MyContract.sol:MyContract \
  --rpc-url https://rpc.monad.xyz \
  --private-key $PRIVATE_KEY \
  --constructor-args "arg1" 42

# Deploy via script (recommended for complex deployments)
forge script script/Deploy.s.sol:DeployScript \
  --rpc-url https://rpc.monad.xyz \
  --private-key $PRIVATE_KEY \
  --broadcast
```

### Contract Verification (Foundry)

```bash
# Verify on Monadscan (Etherscan-compatible)
forge verify-contract 0xDeployedAddr src/MyContract.sol:MyContract \
  --chain-id 143 \
  --etherscan-api-key $MONADSCAN_API_KEY \
  --verifier-url https://api.monadscan.com/api

# Verify on MonadVision (Sourcify)
forge verify-contract 0xDeployedAddr src/MyContract.sol:MyContract \
  --chain-id 143 \
  --verifier sourcify \
  --verifier-url https://sourcify.dev/server
```

**Gotcha:** Verification may appear to fail with an error message but actually succeed. Always check the explorer link to confirm.

## Hardhat

Hardhat works on Monad with standard configuration. The `hardhat-monad` template comes pre-configured.

### Network Configuration

```javascript
// hardhat.config.js
module.exports = {
  solidity: "0.8.24",
  networks: {
    monad: {
      url: "https://rpc.monad.xyz",
      chainId: 143,
      accounts: [process.env.PRIVATE_KEY],
    },
  },
  etherscan: {
    apiKey: {
      monad: process.env.MONADSCAN_API_KEY,
    },
    customChains: [
      {
        network: "monad",
        chainId: 143,
        urls: {
          apiURL: "https://api.monadscan.com/api",
          browserURL: "https://monadscan.com",
        },
      },
    ],
  },
};
```

### Deploy and Verify

```bash
# Deploy
npx hardhat run scripts/deploy.js --network monad

# Verify (verifies on both MonadVision and Monadscan simultaneously)
npx hardhat verify --network monad 0xDeployedAddr "constructor_arg_1" 42
```

**Gotcha:** The verify command may show an error but the contract is usually verified successfully on both Sourcify and Monadscan. Check the explorer links.

## Block Explorers

| Explorer | URL | API | Type |
|----------|-----|-----|------|
| MonadVision | https://monadvision.com | Sourcify-compatible | Primary |
| Monadscan | https://monadscan.com | https://api.monadscan.com/api | Etherscan-compatible |
| Socialscan | https://monad.socialscan.io | — | Community |

**Monadscan API** follows the Etherscan API format. If you have code that works with Etherscan's API, change the base URL and it works on Monad.

## Blockscout MCP Server

**URL:** `https://mcp.blockscout.com/mcp`

A Model Context Protocol server giving AI agents structured blockchain data:
- Transaction, address, contract queries
- Token info and balances
- Smart contract interaction helpers
- Multi-chain support (including Monad)
- Standardized interface optimized for LLM consumption

**Why this matters for Monad:** Instead of scraping explorers or making raw RPC calls, AI agents get structured, type-safe blockchain data via MCP. Essential for autonomous agents operating on Monad.

**MCP configuration for Claude/other agents:**
```json
{
  "mcpServers": {
    "blockscout": {
      "url": "https://mcp.blockscout.com/mcp"
    }
  }
}
```

## abi.ninja

**URL:** https://abi.ninja

Paste any verified contract address, get a UI to call any function. Supports Monad. Zero setup. Perfect for quick contract exploration and debugging.

**Use case:** Paste the ERC-8004 registry address (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`), see all functions, call `getAgentURI(tokenId)` directly from the browser.

## x402 SDKs (HTTP Payments)

Production-ready libraries for implementing HTTP micropayments on Monad.

### TypeScript

```bash
npm install @x402/core @x402/evm @x402/fetch @x402/express
```

```typescript
import { x402Fetch } from '@x402/fetch';
import { createWallet } from '@x402/evm';

const wallet = createWallet(process.env.PRIVATE_KEY);

// x402Fetch handles the 402 -> sign -> retry flow automatically
const response = await x402Fetch('https://api.example.com/data', {
  wallet,
  preferredNetwork: 'eip155:143'  // Pay on Monad
});

const data = await response.json();
```

### Python

```bash
pip install x402
```

### Go

```bash
go get github.com/coinbase/x402/go
```

**Resources:** https://www.x402.org | https://github.com/coinbase/x402

## viem (TypeScript)

Modern TypeScript library for EVM interaction. Smaller and more type-safe than ethers.js.

### Monad Chain Configuration

```typescript
import { createPublicClient, createWalletClient, http, defineChain } from 'viem';
import { privateKeyToAccount } from 'viem/accounts';

export const monad = defineChain({
  id: 143,
  name: 'Monad',
  nativeCurrency: { name: 'MON', symbol: 'MON', decimals: 18 },
  rpcUrls: {
    default: { http: ['https://rpc.monad.xyz'] },
  },
  blockExplorers: {
    default: { name: 'Monadscan', url: 'https://monadscan.com' },
  },
});

const publicClient = createPublicClient({
  chain: monad,
  transport: http(),
});

const account = privateKeyToAccount('0xYOUR_PRIVATE_KEY');
const walletClient = createWalletClient({
  account,
  chain: monad,
  transport: http(),
});

// Read: get MON balance
const balance = await publicClient.getBalance({
  address: '0xYourAddress',
});

// Write: send MON
const hash = await walletClient.sendTransaction({
  to: '0xRecipient',
  value: parseEther('1.0'),
});

// Wait for confirmation (0.8s finality)
const receipt = await publicClient.waitForTransactionReceipt({ hash });
```

### wagmi (React)

```typescript
import { http, createConfig } from 'wagmi';
import { monad } from './chains';  // Your chain definition above

export const config = createConfig({
  chains: [monad],
  transports: {
    [monad.id]: http('https://rpc.monad.xyz'),
  },
});
```

## web3.py (Python)

```python
from web3 import Web3

w3 = Web3(Web3.HTTPProvider('https://rpc.monad.xyz'))

# Verify connection
assert w3.is_connected()
print(f"Chain ID: {w3.eth.chain_id}")  # 143
print(f"Latest block: {w3.eth.block_number}")

# Read balance
balance = w3.eth.get_balance('0xYourAddress')
print(f"Balance: {w3.from_wei(balance, 'ether')} MON")

# Send transaction
tx = {
    'to': '0xRecipient',
    'value': w3.to_wei(1.0, 'ether'),
    'gas': 21000,
    'gasPrice': w3.eth.gas_price,
    'nonce': w3.eth.get_transaction_count('0xYourAddress'),
    'chainId': 143,
}
signed = w3.eth.account.sign_transaction(tx, private_key='0xYOUR_KEY')
tx_hash = w3.eth.send_raw_transaction(signed.raw_transaction)
receipt = w3.eth.wait_for_transaction_receipt(tx_hash)
```

## RPC Providers (Premium)

For production apps needing higher rate limits:

| Provider | Free Tier | Monad Support |
|----------|----------|---------------|
| QuickNode | Generous | Yes (powers rpc.monad.xyz) |
| Alchemy | 300M CU/month | Yes (powers rpc1.monad.xyz) |
| Ankr | Limited | Yes (powers rpc3.monad.xyz) |
| Goldsky | Limited | Yes (powers rpc2.monad.xyz) |

## Execution Events SDK

Monad provides an Execution Events SDK for ultra-low-latency on-chain event streaming. Faster than polling RPC endpoints — essential for:
- MEV searchers needing sub-second event detection
- Trading bots reacting to on-chain state changes
- Real-time dashboards and monitoring

Check Monad's developer documentation for the latest SDK version and integration guide.

## Choosing Your Stack (2026)

| Need | Tool |
|------|------|
| Contract-focused dev | **Foundry** (forge + cast + anvil) |
| Quick contract interaction | **abi.ninja** (browser) or **cast** (CLI) |
| React frontends | **wagmi + viem** with Monad chain config |
| Python backends | **web3.py** |
| Agent blockchain reads | **Blockscout MCP** |
| Agent payments | **x402 SDKs** |
| Local testing | **anvil** (`anvil --fork-url https://rpc.monad.xyz`) |
| Full-stack dApp scaffold | **Scaffold-ETH 2** with Monad network config |

## Testing on Monad

### Fork Mainnet Locally

```bash
# Fork Monad state into a local Anvil instance
anvil --fork-url https://rpc.monad.xyz
# Now test against real Monad contracts with fake MON at http://localhost:8545
```

### Gas Considerations

- Block gas limit: 150M
- Gas rate: 375M/s
- Gas is cheap — complex contract interactions cost fractions of a cent
- When deploying contracts that store strings on-chain (like NFT metadata URIs), set gas limit to at least 800K-1M

### Transaction Confirmation

Monad finality is 0.8s. If you are polling for receipts, use short intervals:

```typescript
// viem: waitForTransactionReceipt handles it automatically
const receipt = await publicClient.waitForTransactionReceipt({ hash });

// web3.py: similarly automatic
receipt = w3.eth.wait_for_transaction_receipt(tx_hash)
```

## What Changed from Ethereum Tooling

- **Same tools, different RPC.** Every Ethereum tool works — just change the RPC URL and chain ID.
- **Faster feedback loops.** 0.4s blocks mean deployments and tests resolve almost instantly.
- **Cheaper iterations.** Gas costs are negligible, so you can deploy-test-redeploy rapidly.
- **New explorers.** MonadVision + Monadscan instead of Etherscan. Both support verification.
- **Parallel execution is invisible to tooling.** Your Foundry tests, Hardhat scripts, and viem calls behave identically.

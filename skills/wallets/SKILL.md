---
name: wallets
description: How to create, manage, and use wallets on Monad. Covers EOAs, multisig patterns, and AI agent key management. Essential for any agent that needs to send transactions, sign messages, or manage funds on Monad (Chain ID 143). Includes critical guardrails for safe key handling.
---

# Wallets on Monad

## What You Probably Got Wrong

**You think you need a Monad-specific wallet.** You don't. Monad is EVM-compatible. Any Ethereum wallet works. MetaMask, Phantom (EVM mode), Backpack, Rainbow, Rabby --- they all work with Monad by adding a custom network. The address you use on Ethereum is the same address on Monad.

**You don't configure the network correctly.** Most wallet errors on Monad come from wrong network config. The correct settings:

| Field | Value |
|-------|-------|
| Network Name | Monad |
| RPC URL | `https://rpc.monad.xyz` |
| Chain ID | `143` |
| Currency Symbol | `MON` |
| Block Explorer | `https://monad.explorer.caldera.xyz` |

If your Chain ID is not `143`, you're on the wrong network. If your RPC is not `https://rpc.monad.xyz`, you're talking to the wrong chain.

**You assume gas refunds work like Ethereum.** On Monad, you pay for the full gas LIMIT, not consumed gas. This affects wallet UX: the "estimated fee" shown by MetaMask is what you'll actually pay, not a pessimistic upper bound. Fetch `gas/SKILL.md` for the full breakdown.

**You use the same wallet for agent operations and personal funds.** Never do this. An AI agent's private key is inherently more exposed than a human's --- it's in memory, possibly in environment variables, accessible by the agent process. Use a dedicated wallet with limited funds for agent operations.

**You skip address checksumming.** EVM addresses are case-insensitive for execution but case-sensitive for checksum validation (EIP-55). A single wrong character means permanent loss. Always validate with `ethers.getAddress()` or equivalent before sending.

---

## Wallet Options for Monad

### MetaMask (Most Common)

Add Monad as a custom network:

1. Open MetaMask > Settings > Networks > Add Network
2. Enter:
   - Network Name: `Monad`
   - RPC URL: `https://rpc.monad.xyz`
   - Chain ID: `143`
   - Currency Symbol: `MON`
   - Block Explorer: `https://monad.explorer.caldera.xyz`
3. Save and switch to Monad network

Or programmatically request the network switch in your dApp:

```javascript
await window.ethereum.request({
  method: "wallet_addEthereumChain",
  params: [{
    chainId: "0x8F",  // 143 in hex
    chainName: "Monad",
    nativeCurrency: { name: "MON", symbol: "MON", decimals: 18 },
    rpcUrls: ["https://rpc.monad.xyz"],
    blockExplorerUrls: ["https://monad.explorer.caldera.xyz"],
  }],
});
```

### Phantom (EVM Mode)

Phantom natively supports Monad. If Monad isn't listed in Phantom's network selector, add it manually using the same parameters as MetaMask. Phantom's EVM mode uses the same private key derivation as MetaMask, so your address is identical across both wallets.

### Backpack

Backpack supports Monad. Add the network with the same RPC and Chain ID. Backpack is popular in the Monad community and has native integrations with Monad dApps.

### Programmatic Wallets (Agents)

For AI agents, you're not using a browser extension. You're using ethers.js, viem, or cast with a raw private key or keystore.

```javascript
// ethers.js v6
import { ethers } from "ethers";

const provider = new ethers.JsonRpcProvider("https://rpc.monad.xyz", {
  chainId: 143,
  name: "monad",
});

// From private key (env variable)
const wallet = new ethers.Wallet(process.env.AGENT_PRIVATE_KEY, provider);
console.log("Agent address:", wallet.address);
console.log("Balance:", ethers.formatEther(await provider.getBalance(wallet.address)), "MON");
```

```python
# Python (web3.py)
from web3 import Web3

w3 = Web3(Web3.HTTPProvider("https://rpc.monad.xyz"))
assert w3.eth.chain_id == 143

account = w3.eth.account.from_key(os.environ["AGENT_PRIVATE_KEY"])
balance = w3.eth.get_balance(account.address)
print(f"Agent: {account.address}, Balance: {w3.from_wei(balance, 'ether')} MON")
```

```bash
# Foundry (cast)
cast balance --rpc-url https://rpc.monad.xyz $AGENT_ADDRESS
cast send --rpc-url https://rpc.monad.xyz \
  --private-key $AGENT_PRIVATE_KEY \
  <TO_ADDRESS> \
  --value 0.1ether \
  --gas-limit 21000
```

---

## NEVER COMMIT SECRETS TO GIT

**This is the #1 way AI agents lose funds and leak credentials.** Bots scrape GitHub in real-time and exploit leaked secrets within seconds --- even from private repos, even if deleted immediately. A secret committed to Git is compromised forever.

**This happens constantly with AI coding agents.** The agent generates a deploy script, hardcodes a key, runs `git add .`, and the wallet is drained before the next prompt.

**This applies to ALL secrets:**
- **Wallet private keys** --- funds drained instantly
- **RPC URLs with embedded API keys** --- rate-limited or billed
- **OAuth tokens, bearer tokens, passwords**

### Prevention

```bash
# .gitignore (MUST exist in every project)
.env
.env.*
*.key
*.pem
broadcast/
cache/
```

```bash
# Verify before every commit
git diff --cached --name-only | grep -iE '\.env|key|secret|private'
# If this matches ANYTHING, stop and fix it

# Scan repo history for leaked keys
git log --all -p | grep -iE 'private.?key|0x[a-fA-F0-9]{64}'
```

### If You Already Committed a Key

1. **Assume it's compromised.** Don't hope nobody saw it.
2. **Transfer all funds immediately** to a new wallet.
3. **Generate a new key.** The old one is burned forever.
4. **Clean Git history** with `git filter-repo` or BFG Repo Cleaner --- damage control only, the key is already compromised.
5. **Revoke any token approvals** from the compromised address on Monad.

---

## AI Agent Wallet Architecture

### Pattern 1: Dedicated Hot Wallet (Simple)

The minimum viable setup. One wallet, limited funds, agent-controlled.

```
[Agent Process] --> [Hot Wallet (limited MON)]
                         |
                    Monad Network
```

**Setup:**
1. Generate a fresh keypair (`cast wallet new`)
2. Fund with small amount of MON (enough for ~1 week of operations)
3. Store private key in `.env` file (local only, never committed)
4. Agent reads key from environment variable

**Risks:** If agent process is compromised, all funds in hot wallet are at risk.
**Mitigation:** Only keep 1-2 weeks of gas budget in the wallet. Refill manually or via automated top-up from a more secure source.

### Pattern 2: Tiered Wallets (Recommended for Production)

```
[Cold Wallet] --manual refill--> [Warm Wallet] --auto top-up--> [Hot Wallet]
  (hardware)                      (encrypted)                     (agent)
  (bulk MON)                      (1 month gas)                   (1 week gas)
```

**Hot wallet:** Agent-controlled, ~1 week gas budget, private key in env var.
**Warm wallet:** Encrypted keystore, ~1 month gas budget, used to refill hot wallet. Can be a script triggered by balance threshold.
**Cold wallet:** Hardware wallet or multisig, bulk MON holdings. Human-only access.

### Pattern 3: Multisig with Agent Signer

If Safe (Gnosis Safe) is deployed on Monad, use a 1-of-2 multisig:
- Owner 1: Agent's hot wallet (automated)
- Owner 2: Human's wallet (recovery)
- Threshold: 1 (agent can act alone for normal operations)

Benefits: If agent key is compromised, human removes it. Human can always recover funds. This pattern is well-proven on Ethereum and works identically on Monad (same Safe contracts, same bytecode).

**Note:** Verify Safe deployment status on Monad at `https://monad.explorer.caldera.xyz` before relying on this pattern. Safe is expanding to new chains regularly.

---

## CRITICAL Guardrails for AI Agents

### Key Safety Rules

1. **NEVER extract a private key from any wallet without explicit human permission.**
2. **NEVER store private keys in:** chat logs, plain text files committed to git, environment variables in shared/cloud environments, unencrypted databases.
3. **NEVER move funds without human confirmation.** Show: amount, destination (checksummed), gas cost, what it does. Wait for explicit "yes."
4. **Use a dedicated wallet with limited funds** for agent operations. Never the human's main wallet.
5. **Double-check addresses.** Use `ethers.getAddress()` or equivalent for EIP-55 checksum validation. A single wrong character = permanent loss on Monad just like Ethereum.
6. **Test on a fork first.** Use Foundry's Anvil to fork Monad state locally before sending real transactions.
7. **Implement spending limits.** Require human approval above a threshold (e.g., >10 MON per transaction).
8. **Log all transactions (never keys).** Keep an audit trail of every onchain action.
9. **Assume keys will be compromised.** Design so a compromised agent key doesn't mean total loss. Limited funds + ability to revoke = survivable.
10. **Monitor the hot wallet balance.** Alert if it drops unexpectedly (possible compromise) or runs low (needs refill).

### Storage Options (Worst to Best)

- Plain text in code/logs --- NEVER
- Environment variables in shared environments --- NEVER
- Committed to Git --- NEVER
- Local `.env` file --- testing/development only
- Encrypted keystore (password-protected) --- good for warm wallets
- Hardware wallet / Cloud KMS / TEE --- best for cold storage

---

## Safe Transaction Pattern for Monad

```javascript
import { ethers } from "ethers";

const provider = new ethers.JsonRpcProvider("https://rpc.monad.xyz", {
  chainId: 143,
  name: "monad",
});

async function sendSafely(wallet, to, value, approvalThresholdMON = 10) {
  // Validate address (EIP-55 checksum)
  const checksummedTo = ethers.getAddress(to);

  // Estimate gas (this is what you'll PAY on Monad)
  const gasEstimate = await wallet.estimateGas({ to: checksummedTo, value });

  // Get fee data
  const feeData = await provider.getFeeData();

  // Calculate cost (on Monad, gasEstimate IS the cost basis -- no refund)
  const tightLimit = gasEstimate * 120n / 100n;  // 20% buffer
  const gasCost = tightLimit * feeData.maxFeePerGas;
  const totalMON = Number(ethers.formatEther(value + gasCost));

  // Require human approval above threshold
  if (totalMON > approvalThresholdMON) {
    console.log(`APPROVAL REQUIRED: Sending ${ethers.formatEther(value)} MON to ${checksummedTo}`);
    console.log(`Gas cost: ${ethers.formatEther(gasCost)} MON (limit: ${tightLimit})`);
    console.log(`Total: ${totalMON} MON`);
    // Wait for human approval here
    return null;
  }

  const tx = await wallet.sendTransaction({
    to: checksummedTo,
    value,
    gasLimit: tightLimit,  // TIGHT limit -- critical on Monad
    maxFeePerGas: feeData.maxFeePerGas * 2n,  // headroom for base fee increase
    maxPriorityFeePerGas: feeData.maxPriorityFeePerGas || ethers.parseUnits("1", "gwei"),
  });

  const receipt = await tx.wait();

  // Log transaction (never log keys)
  console.log({
    action: "send",
    hash: tx.hash,
    to: checksummedTo,
    value: ethers.formatEther(value),
    gasUsed: receipt.gasUsed.toString(),
    gasLimit: tightLimit.toString(),
    block: receipt.blockNumber,
    explorer: `https://monad.explorer.caldera.xyz/tx/${tx.hash}`,
  });

  return receipt;
}
```

---

## Token Approvals on Monad

Same rules as Ethereum. Never approve unlimited amounts. Approve exactly what's needed.

```javascript
// WRONG: Infinite approval (common in tutorials, dangerous in production)
await token.approve(spender, ethers.MaxUint256);

// RIGHT: Exact amount
await token.approve(spender, exactAmount, {
  gasLimit: 55_000n,  // ERC-20 approve is ~46K gas, tight limit
});
```

Check and revoke approvals:
```javascript
const allowance = await token.allowance(wallet.address, spenderAddress);
if (allowance > 0n) {
  await token.approve(spenderAddress, 0n, { gasLimit: 55_000n });
}
```

### WMON Specifics

WMON (Wrapped MON) at `0x760AfE86e5de5fa0Ee542fc7B7B713e1c5425701` is the canonical wrapped native token on Monad. Same pattern as WETH on Ethereum.

```javascript
// Wrap MON -> WMON
const wmon = new ethers.Contract("0x760AfE86e5de5fa0Ee542fc7B7B713e1c5425701", WMON_ABI, wallet);
await wmon.deposit({ value: ethers.parseEther("1.0"), gasLimit: 50_000n });

// Unwrap WMON -> MON
await wmon.withdraw(ethers.parseEther("1.0"), { gasLimit: 50_000n });
```

---

## Generating New Wallets

```bash
# Foundry (recommended)
cast wallet new
# Outputs: address and private key. SAVE THE KEY SECURELY. DO NOT COMMIT.

# Or generate an encrypted keystore
cast wallet new --json --password "your-strong-password" > keystore.json
# Store keystore.json securely. Add to .gitignore.
```

```javascript
// ethers.js
const wallet = ethers.Wallet.createRandom();
console.log("Address:", wallet.address);
console.log("Private key:", wallet.privateKey);  // SAVE SECURELY, THEN DELETE FROM LOGS
```

```python
# web3.py
from eth_account import Account
account = Account.create()
print(f"Address: {account.address}")
print(f"Key: {account.key.hex()}")  # SAVE SECURELY
```

---

## Checking Wallet State on Monad

```bash
# Balance
cast balance --rpc-url https://rpc.monad.xyz <ADDRESS>
cast balance --rpc-url https://rpc.monad.xyz <ADDRESS> --ether

# Nonce (useful for stuck transactions)
cast nonce --rpc-url https://rpc.monad.xyz <ADDRESS>

# Transaction count
cast nonce --rpc-url https://rpc.monad.xyz <ADDRESS>

# View on explorer
echo "https://monad.explorer.caldera.xyz/address/<ADDRESS>"
```

---

## Stuck Transactions on Monad

With 500ms block times, stuck transactions are rare on Monad. But if a transaction is pending:

```bash
# Check pending nonce vs confirmed nonce
PENDING=$(cast nonce --rpc-url https://rpc.monad.xyz <ADDRESS> --pending)
CONFIRMED=$(cast nonce --rpc-url https://rpc.monad.xyz <ADDRESS>)
echo "Pending: $PENDING, Confirmed: $CONFIRMED"
# If pending > confirmed, you have stuck transactions

# Replace with higher gas price (same nonce)
cast send --rpc-url https://rpc.monad.xyz \
  --private-key $KEY \
  --nonce $CONFIRMED \
  --gas-price 500gwei \
  --priority-gas-price 100gwei \
  <TO> --value 0
```

Since Monad uses Priority Gas Auction ordering, the replacement transaction just needs a higher total gas price to overtake the stuck one.

---

## ERC-8004 Agent Identity Wallet

If your agent has an ERC-8004 identity on Monad, the wallet that owns the identity is critical infrastructure.

**ERC-8004 IdentityRegistry:** `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`

- The identity owner address controls the agent's onchain reputation
- If this key is compromised, someone can modify your agent's identity and reputation
- Use the tiered wallet pattern: agent's hot wallet for daily operations, but the ERC-8004 identity owner should be a more secure wallet (warm or cold)
- You can transfer identity ownership --- use this to move from a hot wallet to a multisig once operational

---

## Further Reading

- **Monad Docs:** https://docs.monad.xyz
- **Monad Explorer:** https://monad.explorer.caldera.xyz
- **ERC-8004:** https://www.8004.org
- **Safe Docs:** https://docs.safe.global
- **Foundry wallet tools:** https://book.getfoundry.sh/reference/cast/wallet

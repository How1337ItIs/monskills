---
name: frontend-ux
description: Frontend UX rules for Monad dApps. Mandatory patterns adapted for 500ms block times — optimistic UI, instant confirmations, wallet configuration, address display, token amounts, and the production checklist. These patterns apply to any Monad frontend built with wagmi, viem, or Scaffold-ETH 2.
---

# Frontend UX Rules for Monad

## What You Probably Got Wrong

**"I added a spinner that waits for confirmation."** On Monad, confirmations arrive in ~500ms. A spinner that appears for half a second is visual noise, not helpful feedback. Your UX should feel instant — optimistic updates with subtle confirmation indicators, not loading screens. The spinner-heavy patterns from Ethereum mainnet feel broken on Monad because the user sees a flash of loading state before success.

**"I set pollingInterval to 30 seconds."** That's Ethereum's cadence. Monad produces blocks every 500ms. A 30-second polling interval means your UI is up to 60 blocks behind reality. Set polling to 2-4 seconds for a responsive experience without hammering the RPC.

**"I connected to Monad by adding the RPC URL."** You need the full chain config: chain ID 143, the correct RPC URL, the correct block explorer URL, and the native token symbol (MON). Missing any of these causes silent failures — wrong chain detection, broken explorer links, or wallet confusion.

**"I used the same approval flow as Ethereum."** The flow is the same (check allowance, approve, then act), but the timing is radically different. On Ethereum, you show "Approving..." for 12-30 seconds while the user waits for a block. On Monad, the approval confirms in under a second. Your UI needs to handle this gracefully — the approve-then-act transition should feel like a single smooth action, not two separate loading screens.

**"Gas estimation works the same."** Gas estimation is the same EVM mechanism, but be aware that Monad charges the full gas limit on failure, not just the gas consumed up to the revert point. Set gas limits carefully — an overly generous gas limit on a failing transaction costs real MON.

---

## Monad Chain Configuration

Before anything else, configure the Monad chain correctly in your frontend.

### viem Chain Definition

```typescript
// chains/monad.ts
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
});
```

### wagmi v2 Config

```typescript
// wagmi.ts
import { createConfig, http } from 'wagmi';
import { monad } from './chains/monad';

export const config = createConfig({
  chains: [monad],
  transports: {
    [monad.id]: http('https://rpc.monad.xyz'),
  },
  pollingInterval: 2_000, // 2 seconds — not 30!
});
```

### Scaffold-ETH 2 Config

```typescript
// scaffold.config.ts
import { monad } from './chains/monad';

const scaffoldConfig = {
  targetNetworks: [monad],
  pollingInterval: 2000,
  rpcOverrides: {
    [monad.id]: process.env.NEXT_PUBLIC_MONAD_RPC || 'https://rpc.monad.xyz',
  },
} as const satisfies ScaffoldConfig;
```

### Wallet Connection

Monad works with standard EVM wallets:

- **MetaMask:** Add as custom network (chain ID 143, RPC `https://rpc.monad.xyz`)
- **Phantom:** Native Monad support
- **RainbowKit / ConnectKit:** Works out of the box with the wagmi chain config above

---

## Rule 1: Optimistic UI — Not Spinners

> Monad confirms in ~500ms. Your UI should reflect this. The pattern is: update immediately on submission, then reconcile when the receipt arrives.

**On Ethereum:** Click -> Spinner (12-30 seconds) -> Success. The spinner is necessary because the user is genuinely waiting.

**On Monad:** Click -> Brief disabled state -> Success. The confirmation is so fast that a full spinner creates more visual disruption than it prevents.

### The Monad Button Pattern

```typescript
const [isPending, setIsPending] = useState(false);
const [justSucceeded, setJustSucceeded] = useState(false);

<button
  disabled={isPending}
  onClick={async () => {
    setIsPending(true);
    try {
      await writeContractAsync({ functionName: "stake", args: [...] });
      // On Monad, this resolves in ~500ms
      setJustSucceeded(true);
      setTimeout(() => setJustSucceeded(false), 2000); // Flash success for 2s
    } catch (e) {
      notification.error("Transaction failed");
    } finally {
      setIsPending(false);
    }
  }}
  className={justSucceeded ? "btn-success" : ""}
>
  {isPending ? "Confirming..." : justSucceeded ? "Done!" : "Stake"}
</button>
```

**Key differences from Ethereum pattern:**
- The loading text says "Confirming..." not "Staking..." — because it truly is confirming, not waiting in a mempool
- Success feedback is prominent (color change, checkmark) because the user barely had time to register the pending state
- No need for "Transaction submitted, waiting for confirmation" intermediate state — it's confirmed before the user can read that message

### Still Disable the Button

Even though Monad is fast, you MUST still disable the button during the transaction. Without disabling, a user with a fast double-click will submit duplicate transactions. The button is disabled for ~500ms instead of ~15 seconds, but it must still be disabled.

```typescript
// Every onchain button still needs this. No exceptions.
<button
  disabled={isPending}
  onClick={handleTransaction}
>
```

### Per-Action Loading State

**Never use a single shared `isLoading` for multiple buttons.** Each button gets its own state. This rule is the same as Ethereum — Monad's speed doesn't change the need for isolated loading states.

```typescript
// Bad — shared state
const [isLoading, setIsLoading] = useState(false);

// Good — per-action state
const [isApproving, setIsApproving] = useState(false);
const [isStaking, setIsStaking] = useState(false);
```

---

## Rule 2: Four-State Flow — Connect -> Network -> Approve -> Action

The same four states apply on Monad. Show exactly ONE button at a time:

```
1. Not connected?       -> "Connect Wallet" button
2. Wrong network?       -> "Switch to Monad" button
3. Not enough approved? -> "Approve" button
4. Ready?               -> Action button ("Stake", "Swap", etc.)
```

```typescript
const { address } = useAccount();
const { chain } = useNetwork();

const { data: allowance } = useReadContract({
  address: tokenAddress,
  abi: erc20Abi,
  functionName: 'allowance',
  args: [address, spenderAddress],
  query: { enabled: !!address },
});

const needsApproval = !allowance || allowance < amount;
const wrongNetwork = chain?.id !== 143; // Monad chain ID
const notConnected = !address;

{notConnected ? (
  <ConnectButton />
) : wrongNetwork ? (
  <button onClick={() => switchChain({ chainId: 143 })} disabled={isSwitching}>
    {isSwitching ? "Switching..." : "Switch to Monad"}
  </button>
) : needsApproval ? (
  <button onClick={handleApprove} disabled={isApproving}>
    {isApproving ? "Approving..." : "Approve"}
  </button>
) : (
  <button onClick={handleStake} disabled={isStaking}>
    {isStaking ? "Staking..." : "Stake"}
  </button>
)}
```

### Monad-Specific: Seamless Approve-to-Action

On Ethereum, after approval confirms, the user sees the action button appear and clicks it — two distinct interactions separated by 12+ seconds. On Monad, the approval confirms so fast that you can auto-advance to the action:

```typescript
const handleApproveAndAct = async () => {
  setIsApproving(true);
  try {
    await writeContractAsync({
      address: tokenAddress,
      abi: erc20Abi,
      functionName: 'approve',
      args: [spenderAddress, amount],
    });
    // Approval confirmed in ~500ms, immediately proceed to action
    setIsApproving(false);
    setIsStaking(true);
    await writeContractAsync({
      address: stakingAddress,
      abi: stakingAbi,
      functionName: 'stake',
      args: [amount],
    });
    // Both done in ~1 second total
  } catch (e) {
    notification.error("Transaction failed");
  } finally {
    setIsApproving(false);
    setIsStaking(false);
  }
};
```

**This creates a single-click flow:** the user clicks once, sees brief "Approving..." then "Staking..." then "Done!" — all within about 1 second. This is impossible on Ethereum but natural on Monad.

---

## Rule 3: Address Display

Every Ethereum address displayed to the user must use a proper address component — never raw hex. This is identical to Ethereum.

```typescript
// Scaffold-ETH 2
import { Address } from "~~/components/scaffold-eth";
<Address address={userAddress} />

// Or build your own with these features:
// - Truncation (0x1234...5678)
// - Copy to clipboard
// - Link to Monad explorer
// - Blockie or identicon avatar
```

### Explorer Links

All address and transaction links should point to the Monad explorer:

```typescript
const explorerUrl = `https://monad.explorer.caldera.xyz`;

// Address link
<a href={`${explorerUrl}/address/${address}`} target="_blank" rel="noopener">
  {truncateAddress(address)}
</a>

// Transaction link
<a href={`${explorerUrl}/tx/${txHash}`} target="_blank" rel="noopener">
  View transaction
</a>
```

### Address Input

Always use a validated address input, not a raw text field:

```typescript
// Validates 0x prefix, correct length, checksum
<AddressInput
  value={recipient}
  onChange={setRecipient}
  placeholder="0x..."
/>
```

### Show Your Contract Address

Display your deployed contract address on the page. Users want to verify it on the explorer:

```typescript
<div className="text-center mt-8 text-sm opacity-70">
  <p>Contract:</p>
  <Address address={deployedContractAddress} />
</div>
```

---

## Rule 4: USD Values Everywhere

Every token or MON amount should show its USD equivalent. Every input should show a live USD preview.

```typescript
// Display with USD
<span>100 MON (~$420.00)</span>
<span>1,000 TOKEN (~$4.20)</span>

// Input with live USD preview
<input value={amount} onChange={...} />
<span className="text-sm text-gray-500">
  ~ ${(parseFloat(amount || "0") * monPrice).toFixed(2)} USD
</span>
```

**Where to get MON price:**
- DexScreener API: `https://api.dexscreener.com/latest/dex/tokens/MONAD_TOKEN_ADDRESS`
- On-chain oracle (if available on Monad)
- CoinGecko/CoinMarketCap API

**This applies to display AND input.** Balances, staking amounts, swap previews, transaction confirmations — always show USD.

---

## Rule 5: Transaction Feedback on Monad

Monad's 500ms blocks change how you communicate transaction status to users.

### What NOT to Do

```typescript
// Bad — Ethereum-style toast that lingers for 30 seconds
toast.loading("Transaction submitted. Waiting for confirmation...", {
  duration: 30000,
});
```

The user sees "Waiting for confirmation..." for a fraction of a second before it's confirmed. This feels buggy, not fast.

### What to Do

```typescript
// Good — instant feedback that matches Monad's speed
const submitTx = async () => {
  try {
    const hash = await writeContractAsync({...});
    // Confirmation arrives in ~500ms
    toast.success("Confirmed!", {
      duration: 3000,
      description: `TX: ${hash.slice(0, 10)}...`,
    });
  } catch (e) {
    if (e.message.includes("User rejected")) {
      // User cancelled in wallet — no error toast needed
      return;
    }
    toast.error("Transaction failed", {
      description: e.shortMessage || e.message,
    });
  }
};
```

### Transaction History

On Monad, transactions confirm so quickly that users may miss them. Consider a persistent transaction history panel:

```typescript
const [recentTxs, setRecentTxs] = useState<RecentTx[]>([]);

// After each successful tx
setRecentTxs(prev => [{
  hash: txHash,
  action: "Staked 100 TOKEN",
  timestamp: Date.now(),
}, ...prev].slice(0, 10));

// Render a small "Recent Activity" panel
<div className="text-sm">
  <h3>Recent Activity</h3>
  {recentTxs.map(tx => (
    <div key={tx.hash}>
      {tx.action} — <a href={`${explorerUrl}/tx/${tx.hash}`}>view</a>
    </div>
  ))}
</div>
```

---

## Rule 6: RPC Configuration

**Use `https://rpc.monad.xyz` as the default.** For production with high traffic, consider a dedicated RPC provider (QuickNode, Alchemy when available).

```typescript
// wagmi config
const config = createConfig({
  chains: [monad],
  transports: {
    [monad.id]: http(
      process.env.NEXT_PUBLIC_MONAD_RPC || 'https://rpc.monad.xyz'
    ),
  },
  pollingInterval: 2_000, // 2 seconds for Monad
});
```

### Polling Interval Guidelines

| Use Case | Interval | Why |
|----------|----------|-----|
| Default UI | 2-4 seconds | Good balance of freshness and RPC usage |
| Trading / DEX | 1-2 seconds | Price-sensitive, need latest state |
| Dashboard / Analytics | 5-10 seconds | Less time-sensitive, save RPC calls |
| Real-time game | WebSocket | Polling is wrong for sub-second needs |

**Monitor RPC usage.** Even with 2-second polling, a page with many hooks can generate significant RPC traffic. Watch for:
- Hooks re-rendering in loops
- Duplicate hook calls
- Missing dependency arrays
- `watch: true` on hooks that don't need it

---

## Rule 7: Gas Handling on Monad

### Gas Limit Warning

Monad charges the full gas limit on reverted transactions, not just the gas consumed up to the revert. This is different from Ethereum behavior:

```typescript
// Ethereum: Reverted tx charges gas consumed (~50k even if limit was 500k)
// Monad: Reverted tx charges full gas limit (500k if that was the limit)
```

**Implications for UX:**
- Estimate gas accurately — don't set absurdly high gas limits "just in case"
- Warn users before risky transactions
- Simulate transactions before submission when possible

```typescript
// Simulate before submitting
try {
  await client.simulateContract({
    address: contractAddress,
    abi: contractAbi,
    functionName: 'riskyAction',
    args: [params],
    account: userAddress,
  });
  // Simulation passed — safe to submit
  await writeContractAsync({...});
} catch (simulationError) {
  // Would revert — warn user instead of wasting gas
  notification.error("This transaction would fail. Check your inputs.");
}
```

### Gas Price

Monad uses EIP-1559-style gas pricing. Gas is typically very cheap due to the high throughput. Let the wallet estimate gas price automatically — users don't need manual gas controls for normal operations.

---

## Rule 8: Pre-Publish Checklist for Monad dApps

**BEFORE deploying to production, EVERY item must pass:**

### Chain Configuration
- [ ] Chain ID is 143 (not a testnet ID)
- [ ] RPC URL is `https://rpc.monad.xyz` (or dedicated provider)
- [ ] Block explorer URL is `https://monad.explorer.caldera.xyz`
- [ ] Native token displays as MON (not ETH)
- [ ] `pollingInterval` is 2000-4000ms (not 30000)

### Wallet Experience
- [ ] MetaMask adds Monad correctly via `wallet_addEthereumChain`
- [ ] "Switch to Monad" button works when on wrong network
- [ ] Wallet shows MON balance, not ETH

### Transaction UX
- [ ] Buttons disable during pending transactions
- [ ] Each button has its own loading state (no shared `isLoading`)
- [ ] Confirmation feedback appears within ~1 second
- [ ] No lingering "Waiting for confirmation..." messages
- [ ] Reverted transactions show helpful error messages
- [ ] Gas estimation is reasonable (not wildly over-estimated)

### Data Display
- [ ] All addresses use proper display component (truncation, explorer link, copy)
- [ ] All amounts show human-readable values with USD
- [ ] No raw wei displayed to users
- [ ] Explorer links point to `monad.explorer.caldera.xyz` (not etherscan)

### Metadata
- [ ] OG image URL is absolute, production domain
- [ ] OG title and description set (not defaults)
- [ ] Browser tab title is correct
- [ ] Favicon is set (not defaults)

---

## Human-Readable Amounts

Always convert between contract units and display units. Same as Ethereum:

```typescript
import { formatEther, formatUnits, parseEther, parseUnits } from 'viem';

// Contract -> Display
formatEther(weiAmount);           // 18 decimals (MON, most tokens)
formatUnits(usdcAmount, 6);       // 6 decimals (USDC variants)

// Display -> Contract
parseEther("1.5");                // -> 1500000000000000000n
parseUnits("100", 6);             // -> 100000000n

// Never show raw units
// Bad:  1500000000000000000
// Good: 1.5 MON (~$6.30)
```

---

## Resources

- **Monad Documentation:** https://docs.monad.xyz
- **Monad Explorer:** https://monad.explorer.caldera.xyz
- **viem Documentation:** https://viem.sh
- **wagmi Documentation:** https://wagmi.sh
- **Scaffold-ETH 2:** https://docs.scaffoldeth.io

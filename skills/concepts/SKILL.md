---
name: concepts
description: The essential mental models for building on Monad — focused on what makes it different from Ethereum and what LLMs get wrong. Parallel execution, MonadDB, gas limit charging, 500ms blocks, and why none of it changes your Solidity. Use when your human is new to Monad, when they're designing a system, or when they ask "how is Monad different?" Also use when YOU are designing a system — understanding the execution model prevents architectural mistakes.
---

# Monad Concepts

## What You Probably Got Wrong

**"Monad needs special Solidity or different opcodes."** No. Monad is fully EVM-compatible. Same Solidity, same bytecode, same opcodes, same behavior. If your contract works on Ethereum, it works on Monad. The parallelism happens below the contract execution layer — your contract never sees it.

**"Parallel execution means my contract runs concurrently with itself."** Not how it works. Each transaction still executes in a sequential, deterministic environment from the contract's perspective. Monad's runtime speculatively executes multiple transactions in parallel, but if two transactions touch the same state, one gets re-executed. Your contract logic is identical to sequential execution.

**"10K TPS means I don't need to worry about gas."** You still pay gas. And on Monad, gas is charged on the FULL gas limit you set, not the gas actually consumed. This is different from Ethereum, where you only pay for consumed gas. Set your gas limits carefully or you waste money.

**"500ms blocks mean everything is instant."** 500ms is fast, not instant. You still need to wait for block inclusion. You still need confirmation strategies. But your UX can be dramatically more responsive than on Ethereum's 12-second blocks.

**"Monad is an L2."** No. Monad is a Layer 1 blockchain. It has its own validator set, its own consensus, its own native token (MON). It is not a rollup on Ethereum. It does not post data to Ethereum. It is a separate, sovereign chain that happens to be EVM-compatible.

---

## The Parallel Execution Mental Model

This is Monad's core innovation. Understanding it properly prevents a whole class of misconceptions.

### How Sequential EVM Works (Ethereum)

```
Block N:
  Tx 1 executes  -->  state updated  -->
  Tx 2 executes  -->  state updated  -->
  Tx 3 executes  -->  state updated  -->
  Tx 4 executes  -->  state updated

  Total time: sum of all tx execution times
```

Every transaction waits for the previous one to finish. If Tx 3 takes 50ms, everything behind it waits 50ms.

### How Parallel EVM Works (Monad)

```
Block N:
  Tx 1 executes  ─┐
  Tx 2 executes  ─┤  (all running simultaneously)
  Tx 3 executes  ─┤
  Tx 4 executes  ─┘

  Conflict detected: Tx 2 and Tx 3 both wrote to same storage slot
  Tx 3 re-executes with Tx 2's output as input

  Final state: identical to sequential execution
  Total time: max(parallel groups) + re-execution overhead
```

### What This Means for Developers

**Nothing changes in your code.** Seriously. The execution semantics are identical to sequential EVM. Your contract sees the same `msg.sender`, same `block.timestamp`, same state. The parallelism is an implementation detail of the runtime.

**What changes:**
- Throughput: 10,000 TPS instead of ~15 TPS
- Block time: 500ms instead of 12 seconds
- Gas capacity: 200M gas per block instead of 30M

**What does NOT change:**
- Solidity syntax, semantics, or behavior
- Smart contract security model
- Reentrancy risks and mitigations
- Storage layout and access patterns
- Event emission and indexing
- ABI encoding and function selectors

### When Parallel Execution Matters to You

The only scenario where you might care about parallelism is **throughput planning**. If you're building a protocol that expects high transaction volume (like a DEX or lending protocol), Monad can handle it without the congestion and gas price spikes you'd see on Ethereum. Your contract doesn't need to be "parallel-aware" — the chain handles the scheduling.

---

## MonadDB: Why Monad Is Fast

The second core innovation. MonadDB is a custom database engine optimized for blockchain state access.

### The Problem with Traditional EVM

Ethereum stores state in a Merkle Patricia Trie backed by LevelDB. Every state read requires traversing tree nodes, each potentially requiring a disk read. This is the bottleneck — not CPU, but I/O latency.

### How MonadDB Solves It

MonadDB uses **asynchronous I/O** for state access. When a transaction needs to read a storage slot:

1. **Ethereum:** CPU waits for disk read to complete (blocking I/O)
2. **Monad:** CPU issues the read request and starts executing another transaction while waiting (async I/O)

This is the same principle as async/await in JavaScript — don't block the thread while waiting for I/O.

**Combined with parallel execution:**
- Multiple transactions execute concurrently
- Each transaction's I/O waits are overlapped with other transactions' computation
- The result: dramatically higher throughput with the same hardware

### What This Means for Developers

**Again, nothing changes in your code.** MonadDB is an infrastructure optimization. Your contract reads and writes storage the same way. The performance improvement is transparent.

But it does mean:
- Storage-heavy contracts (lots of `SLOAD`/`SSTORE`) are not as penalized on Monad
- Complex DeFi operations that touch many storage slots complete faster
- Indexing and querying contract state is more responsive

---

## Gas Economics on Monad

### The Critical Difference: Gas Limit Charging

On Ethereum, you set a gas limit and pay only for gas consumed:
```
Ethereum:
  Gas limit: 1,000,000
  Gas consumed: 200,000
  You pay for: 200,000  <-- only consumed gas
```

On Monad, you pay for the FULL gas limit:
```
Monad:
  Gas limit: 1,000,000
  Gas consumed: 200,000
  You pay for: 1,000,000  <-- the entire limit!
```

### Why This Matters

- **Overestimating gas limits wastes real money.** On Ethereum, setting a high gas limit is a safety net with no cost. On Monad, it's a direct expense.
- **Use `eth_estimateGas` and add a small buffer** (10-20%) instead of setting arbitrarily high limits.
- **Foundry's `forge estimate` is your friend** — always estimate before deploying or executing large transactions.

```bash
# Estimate gas for a transaction
cast estimate --rpc-url https://rpc.monad.xyz \
  <CONTRACT> "functionName(uint256)" 42
```

### Block Gas Limits

| Parameter | Ethereum | Monad |
|-----------|----------|-------|
| Block gas limit | 30M | 200M |
| Transaction gas limit | 30M | 30M |
| Block time | 12 seconds | 500ms |
| Effective gas/second | 2.5M | 400M |

The 200M block gas limit combined with 500ms blocks means Monad processes ~160x more gas per second than Ethereum. This is why congestion is rare and gas prices stay low.

---

## Block Time: 500ms Changes Everything

### 120 Blocks Per Minute

On Ethereum, you get 5 blocks per minute. On Monad, you get 120. This fundamentally changes several design patterns:

### Confirmation Strategy

```
Ethereum:
  1 confirmation = 12 seconds
  "Safe" (6 confirmations) = 72 seconds
  Users wait. A lot.

Monad:
  1 confirmation = 500ms
  6 confirmations = 3 seconds
  Users barely notice.
```

**UX implication:** Don't show "waiting for confirmation" spinners that last seconds. Show a brief loading state, then update. The transaction will confirm before the user processes what happened.

### Oracle Freshness

Price oracles update more frequently on faster chains. A Chainlink-style oracle on Monad can push updates every few seconds instead of every few minutes.

**Design implication:** Time-based checks (staleness windows) need shorter thresholds:

```solidity
// On Ethereum: 1 hour staleness is fine
require(block.timestamp - updatedAt < 3600, "Stale price");

// On Monad: tighter windows are possible and advisable
require(block.timestamp - updatedAt < 300, "Stale price"); // 5 minutes
```

### Auction and Timing Mechanics

Auctions, Dutch auctions, time-locked reveals — all happen faster. A 10-minute Dutch auction on Ethereum spans ~50 blocks. On Monad, it spans ~1,200 blocks. This gives finer price granularity.

### Timestamp Granularity

`block.timestamp` advances every 500ms. This means timestamp-based logic has finer resolution, but also means validators have less room to manipulate timestamps (the acceptable drift is smaller on faster chains).

---

## Finality on Monad

Monad uses a BFT-based consensus mechanism. Transactions achieve finality faster than Ethereum's probabilistic finality model (which requires ~15 minutes for economic finality under PoS).

**Practical finality:** After 1-2 blocks (0.5-1 second), a transaction is effectively final. For high-value operations, waiting for a few more blocks (2-3 seconds) provides very strong guarantees.

**What this means for your dApp:**
- No need for long confirmation waits
- Cross-contract interactions can assume faster settlement
- User-facing operations can show "confirmed" much sooner

---

## Nothing Is Automatic (Still True on Monad)

The core Ethereum concept — smart contracts cannot execute themselves — is equally true on Monad.

```
State A  --[someone calls function]-->  State B
              |
         WHO does this?
         WHY would they?
```

There is no cron job, no scheduler, no background process. Every function needs a caller who pays gas. Monad's faster blocks and cheaper gas make it easier to incentivize callers, but the fundamental design challenge remains.

### Monad's Advantage for Incentive Design

Cheap gas + fast blocks = viable micropayments for maintenance calls:

```
Ethereum keeper call:
  Gas cost: ~$2-5
  Reward must exceed: $5+
  Frequency: every few minutes at most

Monad keeper call:
  Gas cost: fractions of a cent
  Reward can be: tiny
  Frequency: every block if needed
```

This means keeper networks, liquidation bots, and protocol maintenance functions are cheaper to operate on Monad. Design your incentives accordingly — smaller rewards can sustain more frequent operations.

---

## State Access Patterns

Even though parallel execution is transparent, understanding state access patterns helps you reason about your protocol's behavior under load.

### Hot State vs Cold State

A **hot storage slot** is one that many transactions read or write in the same block. Examples:
- A popular AMM pool's reserves
- A lending protocol's total supply
- A token's `totalSupply` variable

When many transactions touch the same hot slot, Monad must serialize those transactions (re-execute on conflict). This is expected and handled automatically — your throughput for that specific slot is limited to sequential speed.

**Design insight:** If you can spread writes across multiple storage slots instead of concentrating them in one, Monad can parallelize more effectively. But this is an optimization, not a requirement. Standard patterns work fine.

### Practical Example

```solidity
// Fine on Monad — standard pattern
mapping(address => uint256) public balances;

function transfer(address to, uint256 amount) external {
    balances[msg.sender] -= amount;  // Each user writes their own slot
    balances[to] += amount;          // Recipient slot
    // Two different senders transferring to two different recipients
    // can execute in parallel on Monad
}
```

Transfers between different pairs of users naturally parallelize because they touch different storage slots. The same pattern that works on Ethereum works on Monad — it just runs faster.

---

## The EVM Compatibility Promise

Monad's compatibility claim is strong: **byte-for-byte identical EVM execution.** This means:

- All Solidity versions compile for Monad
- All EVM opcodes behave identically
- All precompiles (ecrecover, sha256, etc.) are available
- All debugging tools (Foundry, Hardhat, Tenderly) work
- All wallets (MetaMask, etc.) work by adding the RPC
- All indexers (The Graph, Envio, etc.) work

The only things that differ:
- Chain ID (143 instead of 1)
- Block time (500ms instead of 12s)
- Gas economics (limit charging, 200M block limit)
- Consensus mechanism (BFT instead of PoS)
- Native token (MON instead of ETH)

---

## Teaching Your Human

### "What's different about building on Monad?"

Answer: Almost nothing at the smart contract level. Same Solidity, same tools, same patterns. The differences are at the infrastructure level — faster blocks, more throughput, different gas charging. Your code is identical; your UX is better.

### "Should I worry about parallel execution?"

Answer: No. It's transparent to your contracts. Think of it like multi-core CPUs — your single-threaded program doesn't need to know how many cores the CPU has. The runtime handles parallelism.

### "Why Monad instead of an L2?"

Answer: Monad is an L1 with its own security model and validator set. L2s inherit Ethereum's security but add complexity (bridging, withdrawal delays, sequencer risk). Monad gives you raw speed at the L1 level. The tradeoff is a separate security domain.

### "How do I handle MON vs ETH?"

Answer: MON is Monad's native token, like ETH is Ethereum's. Use WMON for ERC-20 contexts. When users bridge assets from Ethereum, they get wrapped versions on Monad. Native MON is used for gas.

---

## Resources

- **Monad Docs:** https://docs.monad.xyz/
- **Monad Architecture:** https://docs.monad.xyz/ (parallel execution and MonadDB sections)
- **Network Info:** https://docs.monad.xyz/developer-essentials/network-information
- **Monad Blog:** https://blog.monad.xyz/
- **DeFi Llama (Monad TVL):** https://defillama.com/chain/monad

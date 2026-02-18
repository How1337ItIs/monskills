---
name: parallel
description: How Monad's parallel execution works and what it means for developers. The short version — your Solidity code doesn't change, but the throughput changes everything. Covers optimistic concurrent execution, MonadDB, what stays the same, what changes, and why this matters for dApp design and AI agents.
---

# Parallel Execution on Monad

## What You Probably Got Wrong

**"I need to write special parallel-safe Solidity."** No. Your Solidity code is identical. Same bytecode, same ABI, same compiler. Monad's parallel execution is a consensus-layer optimization that is completely transparent to smart contract developers. If your contract works on Ethereum, it works on Monad. Period.

**"Parallel execution means transactions execute out of order."** No. Transactions within a block are ordered deterministically, exactly as they would be on Ethereum. Monad executes them concurrently for speed, but detects conflicts and re-executes as needed to produce the exact same result as sequential execution. The final state is identical to what a sequential EVM would produce. No exceptions.

**"I need to worry about race conditions in my contracts."** No. There are no race conditions at the smart contract level. The EVM execution model is single-threaded per transaction — your contract sees the world as if it's the only thing running. Monad's parallelism happens below the level your contract can observe. The Solidity execution model hasn't changed.

**"Parallel execution is only useful for unrelated transactions."** Partially right, but misleading. Yes, transactions touching completely different state slots run in parallel with zero overhead. But even transactions that DO conflict still benefit — the optimistic execution model means most work happens in parallel, and only the conflicting state reads/writes trigger re-execution. In practice, the vast majority of transactions in a block have non-overlapping state access patterns.

**"10K TPS is theoretical and I should plan for Ethereum-level throughput."** Plan for real Monad throughput. Monad sustains thousands of transactions per second in production. This isn't a theoretical number. Build your dApp assuming you have abundant block space, because you do.

---

## How Parallel Execution Works

### The Core Mechanism: Optimistic Concurrent Execution

Monad processes transactions using a technique inspired by optimistic concurrency control in databases:

1. **Transactions arrive ordered** in a block, just like Ethereum. The canonical ordering is fixed before execution begins.

2. **Multiple transactions execute simultaneously.** The validator runs many transactions in parallel, each against what it believes to be the correct state.

3. **Conflict detection.** If transaction B reads a storage slot that transaction A (which is earlier in the block order) wrote to, and B was executing with stale data, the system detects this conflict.

4. **Re-execution of conflicts.** Transaction B is re-executed with the correct state (the state that includes A's writes). This re-execution is targeted — only conflicting transactions redo work.

5. **Deterministic result.** The final state after the block is identical to what sequential execution would produce. The ordering of transactions within the block is the same. The state transitions are the same. The receipts are the same.

### Why This Is Fast

Most transactions in a block do NOT touch the same state. Consider a block with 5,000 transactions:
- 200 different users swapping on 50 different DEX pools
- 300 NFT mints across 20 different collections
- 100 oracle updates writing to different price feeds
- 4,400 other transactions (transfers, governance votes, etc.)

The vast majority of these access completely independent state slots. They can all execute simultaneously with zero conflicts. The small minority that DO conflict (e.g., two swaps on the same pool) get re-executed cheaply, because re-executing one transaction is fast.

### Diagram

```
Traditional EVM (Sequential):
  Tx1 ──────> Tx2 ──────> Tx3 ──────> Tx4 ──────> Tx5
  [====]      [====]      [====]      [====]      [====]
  Total time: 5x single transaction time

Monad (Parallel with conflict detection):
  Tx1 ──────>
  Tx2 ──────>           (Tx2 conflicts with Tx1, re-execute)
  Tx3 ──────>                                      Tx2' ─>
  Tx4 ──────>
  Tx5 ──────>
  Total time: ~1x single transaction time + small re-execution overhead
  Same final state as sequential execution.
```

---

## MonadDB — Why Parallel State Access Is Possible

Traditional EVM implementations (geth, etc.) use synchronous disk I/O for state reads and writes. Reading a storage slot blocks the execution thread until the disk responds. This makes parallelism impractical — if every transaction blocks on disk I/O, running them in parallel just means many threads all waiting on disk.

### How MonadDB Solves This

MonadDB is Monad's custom state database built for parallel access:

- **Asynchronous disk I/O.** State reads are non-blocking. A transaction can request a storage slot read and continue doing other work (or another transaction can execute) while the disk responds.

- **In-memory caching with SSD persistence.** Hot state lives in RAM. MonadDB manages an optimized cache that keeps frequently accessed state in memory, with persistent storage on SSD for the full state trie.

- **Optimized for concurrent reads.** Multiple transactions can read from the state trie simultaneously without lock contention. Writes are buffered and applied in order during the commit phase.

### Why This Matters

Without MonadDB, parallel transaction execution would be bottlenecked on state access. Even if you ran 100 transactions in parallel, they'd all be waiting for the same disk I/O pipeline. MonadDB makes the disk I/O pipeline parallel too, so the full execution stack — from EVM bytecode execution to state reads/writes to persistence — benefits from concurrency.

**For developers:** You don't interact with MonadDB directly. It's the storage engine underneath the EVM. Your `SLOAD` and `SSTORE` operations work exactly the same way. The performance benefit is automatic.

---

## What Stays the Same for Developers

This is the most important section. Almost everything is the same:

### Smart Contracts

| Aspect | Same as Ethereum? | Notes |
|--------|-------------------|-------|
| Solidity source code | Identical | No changes needed |
| Bytecode | Identical | Same compiler output |
| ABI encoding | Identical | Same function signatures, same calldata |
| Storage layout | Identical | Same slot assignments |
| `msg.sender`, `msg.value`, `block.timestamp` | Identical | Same global variables |
| Reentrancy behavior | Identical | Same call stack model |
| Gas metering | Identical | Same opcode costs |
| EVM opcodes | Identical | Full EVM equivalence |
| Events / logs | Identical | Same emission and storage |

### Tooling

| Tool | Works on Monad? | Notes |
|------|----------------|-------|
| Foundry (forge, cast, anvil) | Yes | `--rpc-url https://rpc.monad.xyz` |
| Hardhat | Yes | Add Monad to `hardhat.config.ts` networks |
| Remix | Yes | Add custom RPC in deploy tab |
| OpenZeppelin contracts | Yes | No modifications needed |
| viem / ethers.js | Yes | Use Monad chain config |
| wagmi | Yes | Use Monad chain definition |
| The Graph | Yes | Deploy subgraph targeting Monad |
| Tenderly | Check availability | Simulation and debugging |

### Security Model

| Property | Same? | Details |
|----------|-------|---------|
| Transaction isolation | Yes | Each tx sees consistent state snapshot |
| Reentrancy protection | Yes | Same call stack, same checks-effects-interactions |
| Access control | Yes | Same `msg.sender`, same modifiers |
| Integer overflow | Yes | Same Solidity 0.8+ checks |
| Determinism | Yes | Same inputs produce same outputs |
| Transaction ordering | Yes | Block proposer determines tx order |
| Audit applicability | Yes | An Ethereum audit applies directly to Monad |

---

## What Changes Under the Hood

### Throughput

| Metric | Ethereum | Monad |
|--------|----------|-------|
| Transactions per second | ~15 | ~10,000 |
| Block time | ~12 seconds | 500ms |
| Block gas limit | 30M | 200M |
| Transactions per block | ~150 | ~5,000 |
| Blocks per day | ~7,200 | ~172,800 |

### Latency

- **Time to inclusion:** On Ethereum, a transaction waits in the mempool for ~12 seconds (average) before being included in a block. On Monad, the average wait is under 500ms.
- **Time to finality:** Monad achieves single-slot finality — once a block is produced, it's final. No waiting for 12+ block confirmations.
- **UX impact:** Frontend can treat transaction submission and confirmation as nearly simultaneous.

### Gas Economics

- **Gas prices are lower** because supply (block space) is dramatically higher. More TPS means less competition per transaction.
- **Block gas limit is 200M** (vs 30M on Ethereum), so more complex transactions can fit in a single block.
- **Transaction gas limit is still 30M** — individual transactions can't exceed this.
- **Revert behavior:** Monad charges the full gas limit on reverted transactions. Set gas limits carefully.

### State Access Patterns (Validator Performance)

While parallel execution is transparent to smart contracts, state access patterns DO affect validator performance (not correctness):

- **Low conflict:** Transactions touching different storage slots execute fully in parallel. Best case.
- **High conflict:** Many transactions touching the same storage slot cause re-executions. Still correct, but slower for the validator.
- **In practice:** Most real-world workloads have naturally low conflict rates. DEX swaps on different pools, NFT mints of different tokens, transfers between different accounts — all parallelize perfectly.

**You do NOT need to optimize for this.** Your contract should be designed for correctness and usability. The validator handles parallelism automatically. But if you're curious why some blocks process faster than others, state access patterns are the reason.

---

## Implications for dApp Design

### You Can Afford More On-Chain Writes

On Ethereum, every on-chain write is expensive. This pushes developers toward off-chain computation with minimal on-chain footprint. On Monad, you have 200M gas per block and much lower gas prices. This changes the design calculus:

- **On-chain oracles** can update more frequently (every block if needed)
- **On-chain activity logs** become practical (not just events, but stored state)
- **On-chain governance** with per-block voting is feasible
- **On-chain order books** become viable (vs off-chain matching engines)

### Real-Time Applications Are Feasible

500ms blocks mean:
- **Live dashboards** that update twice per second
- **Real-time games** with on-chain state
- **Streaming payments** with per-second granularity
- **High-frequency trading** patterns that require sub-second inclusion

### MEV Landscape Is Different

More transactions per block means a more complex MEV landscape:
- **More opportunities per block** — 5,000 txs vs 150 txs means more potential sandwiching, arbitrage, and liquidation opportunities
- **Lower individual tx value** — gas is cheaper, so the minimum profitable MEV extraction is lower
- **Faster iteration** — MEV searchers operate on a 500ms cycle, not a 12-second cycle
- **Same protections apply** — use Flashbots-style protection, commit-reveal schemes, slippage limits, and private mempools where available

### Composability Gets Faster

Cross-protocol interactions (flash loans, aggregator routes, liquidation cascades) execute with the same composability guarantees as Ethereum, but confirm in 500ms instead of 12 seconds. Multi-step DeFi operations that were painful to build on Ethereum (user waiting through multiple confirmation cycles) become smooth on Monad.

---

## For AI Agents Specifically

Monad's throughput makes it the ideal chain for autonomous AI agent workloads.

### Why Agents Love Monad

**High transaction volume without congestion.** An AI agent that submits 100 transactions per minute won't cause gas spikes or mempool congestion on Monad. On Ethereum, this would be prohibitively expensive and could move gas prices.

**Sub-second confirmation.** An agent's decision loop can be: observe state -> decide -> submit tx -> confirm -> observe new state, all within 1-2 seconds. On Ethereum, this loop takes 12-30 seconds minimum, making reactive strategies impractical.

**Affordable on-chain logging.** Agents can write observation logs, decision rationale, and state snapshots on-chain without gas cost being a blocker. This enables verifiable, auditable agent behavior.

### Agent Use Cases That Become Viable

| Use Case | Why It Needs Monad |
|----------|-------------------|
| On-chain oracle agent | Needs to write price data every few seconds |
| NFT minting agent | Needs to mint + list + promote in rapid succession |
| Trading agent | Needs sub-second execution for arbitrage |
| Governance agent | Needs to vote on multiple proposals per block |
| Monitoring agent | Needs to write alerts/status on-chain in real-time |
| Reputation agent | Needs to publish trust scores frequently |

### Gas Costs Scale Linearly

On congested chains, gas costs scale superlinearly — when blocks are full, gas prices spike exponentially. On Monad, with 10K TPS of capacity, you're unlikely to hit congestion for normal agent workloads. Gas costs remain predictable and proportional to the computation performed.

```
Agent doing 100 txs/minute:
  Ethereum: ~$50-500/minute (depending on gas price)
  Monad:    ~$0.10-1.00/minute (stable, low gas)
```

### Multi-Agent Coordination

Multiple AI agents can interact on-chain with Monad's throughput:
- Agent A writes an observation
- Agent B reads it in the next block (500ms later)
- Agent B writes a response
- Agent A reads and acts (another 500ms)

Full round-trip: ~1 second. This enables real-time agent-to-agent communication through smart contracts — a pattern that's impractical on slower chains.

---

## Practical Code Examples

### Deploying to Monad (Foundry)

```bash
# Deploy with forge
forge create src/MyContract.sol:MyContract \
  --rpc-url https://rpc.monad.xyz \
  --private-key $PRIVATE_KEY \
  --gas-limit 1000000

# Or with a deploy script
forge script script/Deploy.s.sol \
  --rpc-url https://rpc.monad.xyz \
  --private-key $PRIVATE_KEY \
  --broadcast
```

Same commands as Ethereum. Just change the RPC URL.

### Deploying to Monad (Hardhat)

```typescript
// hardhat.config.ts
const config: HardhatUserConfig = {
  networks: {
    monad: {
      url: "https://rpc.monad.xyz",
      chainId: 143,
      accounts: [process.env.PRIVATE_KEY!],
    },
  },
};
```

```bash
npx hardhat run scripts/deploy.ts --network monad
```

### Verifying Contracts

```bash
# Verify on Monad Explorer (Blockscout)
forge verify-contract \
  --rpc-url https://rpc.monad.xyz \
  --verifier blockscout \
  --verifier-url "https://monad.explorer.caldera.xyz/api" \
  CONTRACT_ADDRESS \
  src/MyContract.sol:MyContract
```

### Reading Chain State (viem)

```typescript
import { createPublicClient, http } from 'viem';
import { monad } from './chains/monad';

const client = createPublicClient({
  chain: monad,
  transport: http('https://rpc.monad.xyz'),
});

// These calls are identical to Ethereum
const blockNumber = await client.getBlockNumber();
const balance = await client.getBalance({ address: '0x...' });
const block = await client.getBlock({ blockNumber: 12345n });
```

### Sending Transactions (viem)

```typescript
import { createWalletClient, http } from 'viem';
import { privateKeyToAccount } from 'viem/accounts';
import { monad } from './chains/monad';

const account = privateKeyToAccount('0xYOUR_PRIVATE_KEY');

const client = createWalletClient({
  account,
  chain: monad,
  transport: http('https://rpc.monad.xyz'),
});

// Identical to Ethereum
const hash = await client.writeContract({
  address: '0xContractAddress',
  abi: contractAbi,
  functionName: 'doSomething',
  args: [42n],
  gas: 500_000n, // Set reasonable gas limit — reverts charge full limit
});
```

---

## Common Misconceptions — Quick Reference

| Misconception | Reality |
|--------------|---------|
| "Need special Solidity for Monad" | No. Same Solidity, same bytecode. |
| "Transactions can execute out of order" | No. Ordering is deterministic, identical to sequential. |
| "Race conditions are possible" | No. Each tx sees a consistent state snapshot. |
| "My Ethereum audit doesn't apply" | It does. Same execution model, same security properties. |
| "I need to restructure storage for parallelism" | No. Write for correctness. Parallelism is automatic. |
| "10K TPS means less security" | No. Same EVM security model, just faster. |
| "Parallel execution breaks composability" | No. Same atomic transaction model, same reentrancy rules. |
| "I need to learn new tools" | No. Foundry, Hardhat, viem, ethers — all work unchanged. |

---

## Resources

- **Monad Documentation:** https://docs.monad.xyz
- **Monad Explorer:** https://monad.explorer.caldera.xyz
- **Monad RPC:** https://rpc.monad.xyz (Chain ID: 143)
- **Foundry Book:** https://book.getfoundry.sh
- **viem Documentation:** https://viem.sh
- **wagmi Documentation:** https://wagmi.sh

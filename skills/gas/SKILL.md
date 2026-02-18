---
name: gas
description: Monad gas prices, transaction costs, and the critical difference from Ethereum — you pay for the full gas LIMIT, not consumed gas. Use when estimating costs, setting gas parameters, or when a user asks about Monad costs. The #1 thing developers get wrong on Monad.
---

# Gas & Costs on Monad

## What You Probably Got Wrong

**You assume Ethereum gas rules apply.** They don't. The single most important thing to understand about Monad gas: **you are charged for the full gas LIMIT you set on your transaction, not the gas actually consumed.** On Ethereum, if you set a limit of 1M and use 400K, you pay for 400K and get 600K refunded. On Monad, you pay for 1M. Period.

**You copy-paste gas settings from Ethereum tutorials.** Every Ethereum tutorial says "set gas limit high for safety, you'll get the unused portion refunded." On Monad, that "safety buffer" is money burned. Set your gas limits as tight as possible.

**You think "cheap chain = don't worry about gas."** Monad is cheap, but cheap times sloppy times thousands of transactions equals real money. An agent making 1,000 transactions per day with a 2x gas overestimate is throwing away half its gas budget.

**You use default gas estimates from ethers.js/web3.js.** These libraries estimate gas by simulating the transaction and returning the consumed amount. That's fine for Ethereum. On Monad, the estimate IS what you pay. But many libraries add a buffer on top (1.2x-2x). That buffer costs you real money on Monad. Override it.

**You don't know the fee parameters.** Monad uses EIP-1559 but with different parameters than Ethereum:
- Block gas limit: 200M (not 30M like Ethereum pre-Fusaka or 60M post-Fusaka)
- Transaction gas limit: 30M
- Minimum base fee: 100 MON-gwei
- Target gas usage: 160M (80% of 200M block limit)
- Max base fee step: 1/28 per block (not 1/8 like Ethereum)
- Smoothing factor beta: 0.96

---

## The Gas Limit Rule (Burn This Into Memory)

```
ETHEREUM:  You pay for gas CONSUMED. Unused gas is REFUNDED.
MONAD:     You pay for gas LIMIT.   There is NO REFUND for unused gas.
```

This changes everything about how you set gas parameters. On Ethereum, setting `gasLimit: 10_000_000` for a 200K gas operation is wasteful but costs nothing extra. On Monad, it costs you 50x more than necessary.

### The Right Way to Set Gas on Monad

```javascript
// WRONG (Ethereum habit)
const tx = await contract.myFunction({
  gasLimit: 1_000_000,  // "safe" high limit -- costs 1M gas on Monad
});

// RIGHT (Monad-aware)
const estimate = await contract.myFunction.estimateGas();
const tx = await contract.myFunction({
  gasLimit: estimate * 120n / 100n,  // actual + 20% buffer
});
```

```bash
# WRONG (Foundry default)
forge create ... --gas-limit 5000000

# RIGHT (Monad-aware)
# First, estimate:
cast estimate --rpc-url https://rpc.monad.xyz <CONTRACT> "myFunction()"
# Then deploy with tight limit:
forge create ... --gas-limit <ESTIMATE_PLUS_20_PERCENT>
```

### The 20% Rule

Always set gas limit to: `estimated_gas * 1.2`

Why 20% and not 5%? State-dependent operations can vary slightly between estimation and execution (different block, different state). 20% gives enough room for variance without being wasteful. If you're doing the same operation repeatedly and see consistent gas usage, tighten to 10%.

---

## What Things Actually Cost on Monad (Feb 2026)

Base fee fluctuates but stays near the minimum of 100 MON-gwei during normal conditions.

| Action | Gas Used | Cost at 100 MON-gwei | Cost at 500 MON-gwei (busy) | Cost at 2000 MON-gwei (spike) |
|--------|----------|----------------------|------------------------------|-------------------------------|
| MON transfer | 21,000 | **0.0000021 MON** | 0.0000105 MON | 0.000042 MON |
| ERC-20 transfer | ~65,000 | **0.0000065 MON** | 0.0000325 MON | 0.00013 MON |
| ERC-20 approve | ~46,000 | **0.0000046 MON** | 0.000023 MON | 0.000092 MON |
| Uniswap V3 swap | ~180,000 | **0.000018 MON** | 0.00009 MON | 0.00036 MON |
| Kuru orderbook trade | ~120,000 | **0.000012 MON** | 0.00006 MON | 0.00024 MON |
| NFT mint (ERC-721) | ~150,000 | **0.000015 MON** | 0.000075 MON | 0.0003 MON |
| NFT mint w/ onchain strings | ~1,000,000 | **0.0001 MON** | 0.0005 MON | 0.002 MON |
| Oracle data write | ~80,000 | **0.000008 MON** | 0.00004 MON | 0.00016 MON |
| Simple contract deploy | ~500,000 | **0.00005 MON** | 0.00025 MON | 0.001 MON |
| ERC-20 deploy | ~1,200,000 | **0.00012 MON** | 0.0006 MON | 0.0024 MON |
| Complex DeFi deploy | ~3,000,000 | **0.0003 MON** | 0.0015 MON | 0.006 MON |

**Key insight:** At 100 MON-gwei base fee, a Uniswap swap costs 0.000018 MON. Even at elevated fees, operations are fractions of a cent.

---

## Monad vs Ethereum vs L2 Costs

| Action | Ethereum L1 ($0.05 gwei) | Base L2 | Monad (100 MON-gwei) |
|--------|--------------------------|---------|----------------------|
| Native transfer | $0.002 | $0.0003 | ~$0.0001* |
| ERC-20 transfer | $0.006 | $0.001 | ~$0.0003* |
| Swap | $0.015 | $0.003 | ~$0.001* |
| NFT mint | $0.015 | $0.002 | ~$0.0007* |
| ERC-20 deploy | $0.118 | $0.020 | ~$0.006* |

*MON-denominated costs converted at approximate MON market price. Actual USD cost depends on MON price.

**Comparison notes:**
- Monad is roughly 10-100x cheaper than Ethereum L1 for execution
- Comparable to or cheaper than L2s, without bridge risk or sequencer centralization
- Monad costs are MON-denominated; USD equivalents fluctuate with MON price

---

## EIP-1559 on Monad (Modified Parameters)

Monad implements EIP-1559 with different tuning than Ethereum:

| Parameter | Ethereum | Monad |
|-----------|----------|-------|
| Block gas limit | 60M (post-Fusaka) | 200M |
| Transaction gas limit | 30M | 30M |
| Target gas usage | 50% of block limit (30M) | 80% of block limit (160M) |
| Max base fee step | 1/8 per block | 1/28 per block |
| Min base fee | 0 (effectively) | 100 MON-gwei |
| Smoothing factor | None | beta = 0.96 |

### What This Means

- **Higher target (80%):** Monad aims for blocks to be 80% full, not 50%. The fee controller is more tolerant of high utilization before raising fees.
- **Smaller step (1/28):** Base fee adjusts more slowly. Spikes are gentler and resolve faster. Less volatility in gas prices.
- **Smoothing (beta=0.96):** Exponential moving average dampens fee oscillation. Prevents the sawtooth pattern Ethereum sometimes exhibits.
- **Min base fee (100 MON-gwei):** There's a floor. Even with empty blocks, base fee never drops below 100 MON-gwei. This prevents dust-spam attacks.

---

## Priority Gas Auction (PGA) Ordering

Monad orders transactions within a block by **total gas price, descending.** Highest bidder goes first. This is a Priority Gas Auction.

**What this means for MEV:**
- Searchers compete by bidding higher priority fees
- First-come-first-served is NOT the ordering rule
- If you need transaction ordering guarantees, you must bid competitively
- For normal users/agents, the minimum priority fee gets included --- just not first in the block

**For agents doing time-sensitive operations (arbitrage, liquidations):**
```javascript
// Bid above the crowd
const tx = await contract.liquidate(target, {
  maxPriorityFeePerGas: ethers.parseUnits("1000", "gwei"),  // aggressive
  maxFeePerGas: ethers.parseUnits("2000", "gwei"),
  gasLimit: estimatedGas * 110n / 100n,  // tight limit, save on gas
});
```

**For normal operations:**
```javascript
// Default priority is fine
const tx = await contract.transfer(to, amount, {
  maxPriorityFeePerGas: ethers.parseUnits("1", "gwei"),
  maxFeePerGas: ethers.parseUnits("200", "gwei"),
  gasLimit: estimatedGas * 120n / 100n,
});
```

---

## Practical Fee Settings for Monad (Feb 2026)

### Default Settings (Normal Conditions)

```javascript
// JavaScript (ethers.js v6)
const tx = await contract.myFunction({
  maxFeePerGas: ethers.parseUnits("200", "gwei"),         // 2x min base fee
  maxPriorityFeePerGas: ethers.parseUnits("1", "gwei"),   // minimal tip
  gasLimit: estimatedGas * 120n / 100n,                    // TIGHT limit
});
```

```bash
# Foundry (cast)
cast send --rpc-url https://rpc.monad.xyz \
  --gas-limit <ESTIMATE_PLUS_20_PERCENT> \
  --gas-price 200gwei \
  --priority-gas-price 1gwei \
  <CONTRACT> "myFunction()" \
  --private-key $KEY
```

### Spike Detection

```javascript
const block = await provider.getBlock("latest");
const baseFee = block.baseFeePerGas;
const minBaseFee = ethers.parseUnits("100", "gwei");

if (baseFee > minBaseFee * 10n) {
  console.warn(`Gas spike: base fee is ${ethers.formatUnits(baseFee, "gwei")} gwei (${baseFee / minBaseFee}x normal). Consider waiting.`);
}
```

### Agent Gas Budget Planning

```
Daily budget calculation:
  transactions_per_day * avg_gas_per_tx * gas_price_in_MON_gwei * 1e-9 = MON/day

Example: Trading agent doing 200 swaps/day
  200 * 180,000 * 100 * 1e-9 = 0.0036 MON/day

Example: DePIN sensor logging every 30 seconds
  2,880 * 80,000 * 100 * 1e-9 = 0.023 MON/day

Example: NFT minting pipeline (1 mint/day with onchain data)
  1 * 1,000,000 * 100 * 1e-9 = 0.0001 MON/day
```

---

## Checking Gas Programmatically

```bash
# Current gas price
cast gas-price --rpc-url https://rpc.monad.xyz

# Current base fee
cast base-fee --rpc-url https://rpc.monad.xyz

# Estimate gas for a specific call
cast estimate --rpc-url https://rpc.monad.xyz \
  <CONTRACT_ADDRESS> "transfer(address,uint256)" <TO> <AMOUNT>

# Check block gas usage
cast block latest --rpc-url https://rpc.monad.xyz -f gasUsed,gasLimit
```

```javascript
// ethers.js
const feeData = await provider.getFeeData();
console.log("Base fee:", ethers.formatUnits(feeData.maxFeePerGas, "gwei"), "gwei");
console.log("Priority:", ethers.formatUnits(feeData.maxPriorityFeePerGas, "gwei"), "gwei");
```

---

## Common Gas Mistakes on Monad

### 1. The "Safe" High Limit

```javascript
// COSTS YOU 10x MORE THAN NECESSARY ON MONAD
const tx = await contract.transfer(to, amount, { gasLimit: 500_000 });
// Actual gas used: ~65,000
// Gas paid on Monad: 500,000 (you paid for 435K of nothing)
```

### 2. Library Default Buffers

ethers.js and web3.js add buffers to gas estimates. On Ethereum, this is free insurance. On Monad, it's a tax.

```javascript
// ethers.js default: adds ~30% buffer
const estimate = await contract.transfer.estimateGas(to, amount);
// estimate might return 65,000
// But ethers sends with gasLimit ~85,000 (30% buffer)
// On Monad, you pay for 85,000

// Override explicitly:
const tx = await contract.transfer(to, amount, {
  gasLimit: estimate + estimate / 5n,  // your own 20% buffer
});
```

### 3. Contract Deploy Gas

Deploying contracts is the highest gas operation. On Monad, the difference between a tight and loose gas limit on deploy can be millions of gas.

```bash
# WRONG: Default Foundry behavior (may set very high limit)
forge create src/MyContract.sol:MyContract --rpc-url https://rpc.monad.xyz

# RIGHT: Estimate first, then deploy with tight limit
ESTIMATE=$(cast estimate --rpc-url https://rpc.monad.xyz --create $(cat out/MyContract.sol/MyContract.json | jq -r '.bytecode.object'))
forge create src/MyContract.sol:MyContract --rpc-url https://rpc.monad.xyz --gas-limit $((ESTIMATE * 12 / 10))
```

### 4. Batch Operations Without Gas Awareness

If you're batching 100 operations in a multicall, the gas limit must cover all 100 operations. Estimate the batch, not the individual call.

---

## Gas Optimization Techniques (Monad-Specific)

### 1. Minimize Storage Writes

Storage writes are the most expensive operation. On Monad, where you pay for the limit, reducing the worst-case gas path reduces your bill.

```solidity
// EXPENSIVE: Writing to multiple storage slots
function updateAll(uint256 a, uint256 b, uint256 c) external {
    slot1 = a;  // SSTORE ~20,000 gas each
    slot2 = b;
    slot3 = c;
}

// CHEAPER: Pack into one slot
function updatePacked(uint128 a, uint64 b, uint64 c) external {
    packedSlot = uint256(a) | (uint256(b) << 128) | (uint256(c) << 192);
}
```

### 2. Tight Gas Limits on Repeated Operations

If your agent does the same operation hundreds of times per day, measure the actual gas once and hardcode a tight limit.

```javascript
// Measure once
const actualGas = await contract.submitReading.estimateGas(sensorData);
console.log("Actual gas:", actualGas.toString());  // e.g., 78,432

// Use tight limit for all subsequent calls
const READING_GAS_LIMIT = 94_000n;  // 78,432 * 1.2
for (const data of sensorBatch) {
  await contract.submitReading(data, { gasLimit: READING_GAS_LIMIT });
}
```

### 3. Avoid Unnecessary Reverts

On Monad, a reverted transaction still costs the full gas limit. Simulate before sending.

```javascript
// Simulate first (free RPC call)
try {
  await contract.myFunction.staticCall(args);
} catch (e) {
  console.log("Would revert:", e.reason);
  return;  // Don't send --- save the gas
}

// Only send if simulation succeeds
const tx = await contract.myFunction(args, { gasLimit: tightLimit });
```

---

## Data Freshness

> **Last verified:** 2026-02-17 | Min base fee: 100 MON-gwei | Block gas limit: 200M | Tx gas limit: 30M

If this date is more than 30 days old, verify current gas parameters:
```bash
cast gas-price --rpc-url https://rpc.monad.xyz
cast base-fee --rpc-url https://rpc.monad.xyz
cast block latest --rpc-url https://rpc.monad.xyz -f gasUsed,gasLimit,baseFeePerGas
```

The durable insight: Monad charges on the full gas LIMIT, not consumed gas. This rule is protocol-level and will not change. Specific fee levels may drift, but the optimization strategy (tight limits, estimate first, 20% buffer) is permanent.

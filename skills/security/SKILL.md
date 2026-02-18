---
name: security
description: Smart contract security on Monad — same Solidity patterns plus Monad-specific considerations. Gas limit charging, MEV on a 10K TPS chain, oracle behavior with 500ms blocks, and the pre-deploy checklist adapted for Monad. Use before deploying any contract to Monad, when reviewing code, or when building anything that holds or moves value on Monad.
---

# Smart Contract Security on Monad

## What You Probably Got Wrong

**"Monad's parallel execution introduces new smart contract vulnerabilities."** No. Your contract executes in an environment that is semantically identical to sequential EVM. Reentrancy, overflow, access control — all the same risks, all the same mitigations. Parallel execution is a runtime optimization; it does not change the security model of your contract.

**"10K TPS means MEV isn't a problem."** Wrong. MEV dynamics are different on Monad, but MEV still exists. Faster blocks and higher throughput change the economics and timing of extraction, but arbitrage, frontrunning, and sandwich attacks are still possible. In some ways, the speed makes MEV more competitive.

**"Gas is so cheap I don't need to worry about it."** You need to worry about it MORE. Monad charges you for the full gas limit you set, not the gas consumed. Sloppy gas limits bleed money. And cheap gas means bots can spam attack vectors that would be uneconomical on Ethereum.

**"Same EVM means I can copy my Ethereum security audit and call it done."** Your Solidity-level audit still applies. But you need to re-evaluate gas assumptions, oracle staleness windows, and MEV protection strategies for Monad's different parameters.

---

## All Standard Vulnerabilities Apply

Monad is EVM-compatible. Every vulnerability that exists on Ethereum exists on Monad. No exceptions.

### 1. Reentrancy

Same attack, same defense. External calls can re-enter your contract before state updates complete.

```solidity
// Still vulnerable on Monad — identical to Ethereum
function withdraw() external {
    uint256 bal = balances[msg.sender];
    (bool success,) = msg.sender.call{value: bal}("");
    require(success);
    balances[msg.sender] = 0; // Too late
}

// Still the correct fix on Monad
import {ReentrancyGuard} from "@openzeppelin/contracts/utils/ReentrancyGuard.sol";

function withdraw() external nonReentrant {
    uint256 bal = balances[msg.sender];
    require(bal > 0, "Nothing to withdraw");
    balances[msg.sender] = 0;  // Effects BEFORE interactions
    (bool success,) = msg.sender.call{value: bal}("");
    require(success, "Transfer failed");
}
```

Checks-Effects-Interactions (CEI) plus `nonReentrant` — on Monad, on Ethereum, on any EVM chain. Always.

### 2. Token Decimal Handling

Same trap. USDC has 6 decimals on every chain it's deployed on. WBTC has 8. Most tokens have 18. Hardcoding `1e18` when interacting with an arbitrary token is a bug.

```solidity
// Wrong on Monad too
uint256 oneToken = 1e18; // What if the token has 6 decimals?

// Correct on Monad too
uint256 oneToken = 10 ** IERC20Metadata(token).decimals();
```

### 3. SafeERC20

Non-standard token implementations (no return value on `transfer`) exist on Monad just as they do on Ethereum. Always use SafeERC20.

```solidity
import {SafeERC20} from "@openzeppelin/contracts/token/ERC20/utils/SafeERC20.sol";
using SafeERC20 for IERC20;

token.safeTransfer(to, amount);
token.safeApprove(spender, amount);
```

### 4. Access Control

Every state-changing function needs explicit access control. This is chain-agnostic.

### 5. Input Validation

Zero addresses, zero amounts, bounds checks. Chain-agnostic.

### 6. Integer Math

Multiply before dividing. Use basis points (10,000 = 100%). Chain-agnostic.

---

## Monad-Specific Security Considerations

These are the areas where Monad's characteristics change the security calculus.

### Gas Limit Charging: A New Cost Vector

**On Ethereum:** Setting gas limit to 1M when you only need 200K costs nothing extra — you only pay for consumed gas.

**On Monad:** Setting gas limit to 1M when you only need 200K means you pay for 1M gas. This has security implications:

**Attack: Gas Limit Griefing**

If your contract calls an external contract and forwards a gas stipend, the called contract can waste gas to inflate your cost:

```solidity
// Risky on Monad — external call with large gas allowance
(bool success,) = externalContract.call{gas: 500000}(data);
// If externalContract burns all 500K gas doing nothing useful,
// on Monad you still pay for all 500K
```

**Mitigation:**
- Estimate gas precisely for external calls
- Use tight gas stipends (2300 for simple transfers, estimate for complex calls)
- Never forward unlimited gas to untrusted contracts
- Use `gasleft()` checks to bound gas consumption in your own loops

```solidity
// Better: explicit gas limit based on expected consumption
uint256 gasForCall = estimatedGas * 120 / 100; // 20% buffer
(bool success,) = externalContract.call{gas: gasForCall}(data);
```

**For deployers:**

```bash
# ALWAYS estimate before deploying on Monad
cast estimate --rpc-url https://rpc.monad.xyz \
  <CONTRACT> "functionName(args)" <values>

# Add 15-20% buffer, not 10x
ESTIMATED=200000
LIMIT=$((ESTIMATED * 120 / 100))  # 240000, not 2000000
```

### MEV on a 10K TPS Chain

MEV dynamics are fundamentally different on Monad:

**Faster blocks = tighter windows:**
- On Ethereum, a sandwich bot has ~12 seconds to see your transaction, calculate, and submit
- On Monad, the window is ~500ms
- This means MEV extraction requires more sophisticated infrastructure and lower-latency connections
- But it also means the bots that CAN operate are more competitive and faster

**Higher throughput = different economics:**
- More transactions per block means more MEV opportunities per block
- But also more competition among searchers
- Gas is cheaper, so the minimum profitable extraction is lower
- Small swaps that aren't worth sandwiching on Ethereum might be worth sandwiching on Monad

**Block builder dynamics:**
- Monad's block building process may differ from Ethereum's PBS (Proposer-Builder Separation)
- The specific MEV supply chain (searchers -> builders -> validators) is evolving on Monad
- Check current Monad docs for the latest MEV protection mechanisms

**Protection strategies (same as Ethereum, adjusted for Monad):**

```solidity
// Set explicit minimum output on every swap
ISwapRouter.ExactInputSingleParams memory params = ISwapRouter
    .ExactInputSingleParams({
        tokenIn: WMON,
        tokenOut: USDC,
        fee: 3000,
        recipient: msg.sender,
        amountIn: 1 ether,
        amountOutMinimum: calculatedMinimum, // NEVER set to 0
        sqrtPriceLimitX96: 0
    });
```

**For users/frontends on Monad:**
- Set tight slippage limits (0.3-0.5% for majors, 1-2% for small tokens)
- If Monad develops a private mempool service (like Flashbots on Ethereum), use it
- Use DEX aggregators that route through solvers when available
- Consider time-weighted orders for large trades

### Oracle Manipulation: Faster Updates, Tighter Windows

500ms blocks change oracle dynamics in two ways:

**Positive:** Oracle price feeds update more frequently. A Chainlink-style oracle can push updates every few blocks instead of every heartbeat cycle. Price data is fresher.

**Negative:** Flash loan attacks still work within a single transaction (they don't depend on block time). And faster blocks mean multi-block oracle manipulation requires dominating block production for a shorter wall-clock time — but more blocks.

**Staleness thresholds must be tighter:**

```solidity
// Ethereum: 1 hour staleness window is typical
require(block.timestamp - updatedAt < 3600, "Stale price");

// Monad: tighter windows are both possible and advisable
require(block.timestamp - updatedAt < 600, "Stale price"); // 10 minutes

// For high-frequency applications on Monad:
require(block.timestamp - updatedAt < 120, "Stale price"); // 2 minutes
```

**TWAP considerations:**
- Uniswap V3 TWAP on Monad accumulates price observations every 500ms instead of every 12s
- A 30-minute TWAP on Monad spans ~3,600 observations (vs ~150 on Ethereum)
- This makes TWAP more granular and harder to manipulate, but ensure the observation window is long enough

**Never use spot prices from a DEX pool as an oracle.** This is true on every chain. Flash loans can manipulate spot prices within a single transaction regardless of block time.

### Cheap Gas Enables New Attack Surfaces

When gas is nearly free, attacks that are uneconomical on Ethereum become viable:

**Spam/DoS concerns:**
- Griefing transactions that waste contract gas are cheaper to execute
- Loops that iterate over user-supplied data can be exploited more cheaply
- Denial-of-service via state bloating costs less

**Mitigations:**
```solidity
// Always bound loops
function processItems(uint256[] calldata items) external {
    require(items.length <= MAX_ITEMS, "Too many items");
    for (uint256 i = 0; i < items.length; i++) {
        // process...
    }
}

// Use pull over push patterns
// Instead of pushing rewards to N users (gas scales with N):
function claimReward() external {
    uint256 reward = pendingRewards[msg.sender];
    require(reward > 0, "No reward");
    pendingRewards[msg.sender] = 0;
    token.safeTransfer(msg.sender, reward);
}
```

### Parallel Execution Does NOT Introduce New Contract Vulnerabilities

This is worth restating clearly. Monad's parallel execution:
- Does NOT create race conditions in your contract
- Does NOT allow two calls to read stale state simultaneously (from the contract's perspective)
- Does NOT change the semantics of `msg.sender`, `block.timestamp`, or any other global
- Does NOT affect reentrancy behavior
- Does NOT change storage layout or access patterns

The runtime ensures that the final state is identical to what sequential execution would produce. If two transactions conflict (touch the same state), one is re-executed. Your contract's view of the world is always consistent.

---

## Pre-Deploy Security Checklist for Monad

Run through this for EVERY contract before deploying to Monad. The first section is chain-agnostic (identical to Ethereum). The second section is Monad-specific.

### Standard Checks (Same as Ethereum)

- [ ] **Access control** — every admin/privileged function has explicit restrictions
- [ ] **Reentrancy protection** — CEI pattern + `nonReentrant` on all external-calling functions
- [ ] **Token decimal handling** — no hardcoded `1e18` for arbitrary tokens
- [ ] **Integer math** — multiply before divide, no precision loss in critical calculations
- [ ] **SafeERC20** — using `safeTransfer`/`safeApprove` for all token operations
- [ ] **Input validation** — zero address, zero amount, bounds checks on all public functions
- [ ] **Events emitted** — every state change emits an event
- [ ] **No infinite approvals** — approve exact amounts or small bounded multiples
- [ ] **Fee-on-transfer safe** — measuring actual received amounts for arbitrary tokens

### Monad-Specific Checks

- [ ] **Gas limits tuned** — estimated precisely, not over-provisioned (Monad charges on limit, not consumed)
- [ ] **Oracle staleness windows** — tightened for 500ms block times (10 min max, not 1 hour)
- [ ] **No spot price oracles** — using Chainlink or long-window TWAP, never DEX spot prices
- [ ] **Loop bounds** — all loops bounded by constants (cheap gas enables spam attacks)
- [ ] **Slippage protection** — `amountOutMinimum` set on every swap (MEV exists on Monad)
- [ ] **Gas stipend limits** — external calls use tight gas limits, not unlimited forwarding
- [ ] **Contract addresses verified** — all external contract addresses verified on Monad Explorer (NOT copied from Ethereum)
- [ ] **WMON address correct** — using Monad WMON, not Ethereum WETH
- [ ] **Chain ID check** — if contract uses chain ID for signatures, hardcoded 143 (not 1)

---

## Proxy and Upgradeability (Same as Ethereum)

UUPS proxies work identically on Monad. Same deployment pattern, same storage layout rules, same risks.

**Use proxies when:** You need post-deployment bug fixes or feature additions.
**Don't use proxies when:** Immutability IS the value proposition.

The same rules apply:
- Use `initializer` instead of `constructor`
- Never change storage layout — only append
- Disable initializers in the implementation constructor
- Transfer upgrade authority to a multisig (Safe is deployed on Monad)

---

## Automated Security Tools

All standard EVM security tools work on Monad:

```bash
# Static analysis — works identically
slither .

# Symbolic execution
mythril analyze src/MyContract.sol

# Foundry fuzzing — fork Monad for realistic testing
forge test --fork-url https://rpc.monad.xyz --fuzz-runs 10000

# Gas report — critical on Monad due to gas limit charging
forge test --gas-report
```

**Slither findings to NEVER ignore:**
- Reentrancy vulnerabilities
- Unchecked return values
- Arbitrary `delegatecall` or `selfdestruct`
- Unprotected state-changing functions

---

## EIP-712 Signatures on Monad

EIP-712 domain separators include `chainId`. On Monad, this must be `143`:

```solidity
bytes32 public constant DOMAIN_TYPEHASH = keccak256(
    "EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"
);

// Chain ID 143 for Monad — NOT 1 (Ethereum)
// Best practice: use block.chainid dynamically
function DOMAIN_SEPARATOR() public view returns (bytes32) {
    return keccak256(abi.encode(
        DOMAIN_TYPEHASH,
        keccak256("MyProtocol"),
        keccak256("1"),
        block.chainid,  // 143 on Monad
        address(this)
    ));
}
```

Hardcoding `chainId = 1` in a contract deployed on Monad will cause all EIP-712 signatures to fail verification. Always use `block.chainid`.

---

## Commit Secrets (Universal)

**NEVER commit private keys, API keys, or RPC URLs with embedded keys to git.** This is chain-agnostic but worth restating because it's the most common security failure for AI-assisted development.

```bash
# Before every git commit, scan for leaked secrets
grep -rn "0x[a-fA-F0-9]\{64\}" src/ script/ --include="*.sol"
grep -rn "rpc.monad.xyz" src/ script/ --include="*.sol" --include="*.ts"

# .gitignore must include
.env
.env.*
broadcast/
cache/
```

---

## Resources

- **OpenZeppelin Contracts:** https://docs.openzeppelin.com/contracts
- **SWC Registry:** https://swcregistry.io
- **Rekt News (exploit post-mortems):** https://rekt.news
- **Monad Docs:** https://docs.monad.xyz/
- **Monad Explorer (verify contracts):** https://monad.explorer.caldera.xyz

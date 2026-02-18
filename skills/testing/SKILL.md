---
name: testing
description: Smart contract testing on Monad with Foundry — unit tests, fuzz testing, fork testing against Monad mainnet, and invariant testing. Adapted for Monad's 200M block gas limit, 500ms blocks, and gas limit charging. Use when writing or reviewing tests for Monad contracts.
---

# Smart Contract Testing on Monad

## What You Probably Got Wrong

**"Testing for Monad is different from Ethereum."** At the Solidity level, it's identical. Foundry, Hardhat, all the same tools. The differences are in fork testing configuration and gas assumptions. Your unit tests and fuzz tests are exactly the same code.

**"I can use Ethereum gas estimates in my Monad tests."** No. Monad's block gas limit is 200M (vs Ethereum's 30M), and Monad charges on the full gas limit, not consumed gas. If your tests assume Ethereum gas parameters, they'll miss Monad-specific edge cases.

**"I don't need fork testing — I'll just test locally."** If your contract interacts with Uniswap, lending protocols, or any external contract on Monad, you MUST fork-test against Monad mainnet. Local mocks hide integration bugs that only appear with real deployed contracts at real Monad addresses.

**"500ms blocks don't affect my tests."** They affect your timestamp-dependent tests. If your contract has time-based logic (lockups, vesting, auctions), the granularity of `block.timestamp` advances in 500ms increments on Monad instead of 12-second increments on Ethereum. Test accordingly.

---

## Unit Testing with Foundry

Identical to Ethereum testing. Same syntax, same patterns, same assertions.

### Test File Structure

```solidity
// test/MyContract.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Test, console} from "forge-std/Test.sol";
import {MyToken} from "../src/MyToken.sol";

contract MyTokenTest is Test {
    MyToken public token;
    address public alice = makeAddr("alice");
    address public bob = makeAddr("bob");

    function setUp() public {
        token = new MyToken("Test", "TST", 1_000_000e18);
        token.transfer(alice, 10_000e18);
    }

    function test_TransferUpdatesBalances() public {
        vm.prank(alice);
        token.transfer(bob, 1_000e18);

        assertEq(token.balanceOf(alice), 9_000e18);
        assertEq(token.balanceOf(bob), 1_000e18);
    }

    function test_RevertWhen_TransferExceedsBalance() public {
        vm.prank(alice);
        vm.expectRevert();
        token.transfer(bob, 999_999e18);
    }
}
```

This is byte-for-byte what you'd write for Ethereum. No Monad-specific changes needed for unit tests.

### What to Actually Test

```solidity
// TEST: Edge cases that lose money
function test_TransferZeroAmount() public { /* ... */ }
function test_TransferEntireBalance() public { /* ... */ }
function test_TransferToSelf() public { /* ... */ }
function test_ApproveOverwrite() public { /* ... */ }

// TEST: Access control
function test_RevertWhen_NonOwnerCallsAdmin() public { /* ... */ }

// TEST: Failure modes
function test_RevertWhen_DepositZero() public { /* ... */ }
function test_RevertWhen_ContractPaused() public { /* ... */ }

// DON'T TEST: OpenZeppelin internals (they already tested them)
```

---

## Fuzz Testing

Identical to Ethereum. Foundry automatically fuzzes test functions with parameters.

### Basic Fuzz Test

```solidity
function testFuzz_DepositWithdrawRoundtrip(uint256 amount) public {
    amount = bound(amount, 1, token.balanceOf(alice));

    uint256 balanceBefore = token.balanceOf(alice);

    vm.startPrank(alice);
    token.approve(address(vault), amount);
    vault.deposit(amount, alice);
    vault.withdraw(vault.balanceOf(alice), alice, alice);
    vm.stopPrank();

    // Property: user gets back what they deposited (minus rounding)
    assertGe(token.balanceOf(alice), balanceBefore - 1);
}
```

### Run with Appropriate Iterations

```bash
# Default: 256 runs
forge test

# Thorough: 10,000 runs
forge test --fuzz-runs 10000

# Configure in foundry.toml
# [fuzz]
# runs = 1000
```

---

## Fork Testing Against Monad Mainnet

This is where Monad testing diverges from Ethereum testing. Fork Monad mainnet, not Ethereum mainnet.

### Basic Fork Test

```solidity
contract MonadSwapTest is Test {
    // Monad-specific addresses — NOT Ethereum addresses
    address constant UNISWAP_ROUTER = 0xfe31f71c1b106eac32f1a19239c9a9a72ddfb900;
    address constant WMON = 0x760AfE86e5de5fa0Ee542fc7B7B713e1c5425701;

    function setUp() public {
        // Fork Monad mainnet
        vm.createSelectFork("monad");
    }

    function test_SwapMONForToken() public {
        address user = makeAddr("user");
        vm.deal(user, 10 ether); // Give user 10 MON

        vm.startPrank(user);

        // Wrap MON to WMON first
        IWMON(WMON).deposit{value: 1 ether}();
        assertEq(IERC20(WMON).balanceOf(user), 1 ether);

        // Approve router
        IERC20(WMON).approve(UNISWAP_ROUTER, 1 ether);

        // Execute swap via Uniswap on Monad
        // ... swap logic using Monad's Uniswap addresses

        vm.stopPrank();
    }
}
```

### foundry.toml Configuration for Monad

```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]
solc_version = "0.8.24"

[rpc_endpoints]
monad = "https://rpc.monad.xyz"

# Monad block gas limit is 200M — set realistic limits
gas_limit = 200_000_000

[fuzz]
runs = 1000

[invariant]
runs = 256
depth = 50
```

### Running Fork Tests

```bash
# Fork Monad mainnet
forge test --fork-url https://rpc.monad.xyz -vvv

# Fork at a specific block for reproducibility
forge test --fork-url https://rpc.monad.xyz --fork-block-number 5000000

# Using foundry.toml named endpoint
forge test --fork-url monad -vvv
```

### RPC Rate Limits

Monad's public RPC has a 25 requests per second rate limit. For heavy fork testing:

```bash
# If you hit rate limits, add a delay or use a dedicated node
# Or run fewer parallel test workers
forge test --fork-url https://rpc.monad.xyz -j 1  # Single thread
```

### When to Fork-Test Against Monad

- **Always:** Any contract that calls Uniswap V3 on Monad (addresses are different from Ethereum)
- **Always:** Any contract that reads oracle data on Monad
- **Always:** Any contract that interacts with WMON
- **Always:** Any contract that calls nad.fun or other Monad-native protocols
- **Never:** Pure logic contracts with no external calls — use unit tests

---

## Gas Testing: Critical on Monad

Because Monad charges on gas LIMIT (not consumed gas), testing your gas consumption is more important than on Ethereum. Over-estimating gas limits wastes real money.

### Gas Reports

```bash
# Generate gas report for all functions
forge test --gas-report

# Output shows min/avg/max gas per function
# Use this to set tight gas limits in production
```

### Testing Gas Limits Explicitly

```solidity
function test_GasConsumption_Deposit() public {
    uint256 gasBefore = gasleft();

    vm.prank(alice);
    token.approve(address(vault), 1000e18);
    vault.deposit(1000e18, alice);

    uint256 gasUsed = gasBefore - gasleft();

    // On Monad, set gas limit to gasUsed + 20% buffer
    // NOT 10x the consumed gas (you'd pay for all 10x)
    assertLt(gasUsed, 300_000, "Gas too high — optimize or adjust limits");

    // Log for reference
    console.log("Deposit gas used:", gasUsed);
    console.log("Recommended gas limit:", gasUsed * 120 / 100);
}
```

### Testing with Monad's Block Gas Limit

Monad's block gas limit is 200M. If your protocol involves multiple transactions per block (common at 10K TPS), test that multiple operations fit within the block limit:

```solidity
function test_MultipleDepositsInOneBlock() public {
    // Simulate many users depositing in the same block
    // (realistic on a 10K TPS chain)
    for (uint256 i = 0; i < 100; i++) {
        address user = makeAddr(string(abi.encodePacked("user", i)));
        deal(address(token), user, 1000e18);

        vm.startPrank(user);
        token.approve(address(vault), 1000e18);
        vault.deposit(1000e18, user);
        vm.stopPrank();
    }

    // Verify all deposits processed correctly
    assertEq(vault.totalSupply(), 100 * 1000e18);
}
```

---

## Timestamp Testing for 500ms Blocks

Monad's 500ms block time means `block.timestamp` advances in sub-second increments. If your contract has time-based logic, test with realistic Monad timing.

### Testing Time-Dependent Logic

```solidity
function test_VestingSchedule_MonadTiming() public {
    // Deploy with 1-hour vesting
    vesting.createVesting(alice, 1000e18, 3600); // 3600 seconds

    // On Monad: 3600 seconds = 7200 blocks (at 500ms each)
    // On Ethereum: 3600 seconds = 300 blocks (at 12s each)

    // Fast-forward 30 minutes
    vm.warp(block.timestamp + 1800);

    // Should have 50% vested
    uint256 claimable = vesting.claimable(alice);
    assertApproxEqAbs(claimable, 500e18, 1e18);

    // Fast-forward 30 more minutes
    vm.warp(block.timestamp + 1800);

    // Should be fully vested
    claimable = vesting.claimable(alice);
    assertEq(claimable, 1000e18);
}

function test_AuctionGranularity_MonadTiming() public {
    // Dutch auction that decreases price over 10 minutes
    // On Monad: 10 min = 1200 blocks
    // On Ethereum: 10 min = 50 blocks
    // Monad gives 24x finer price granularity

    uint256 startPrice = 10 ether;
    uint256 endPrice = 1 ether;
    uint256 duration = 600; // 10 minutes

    auction.start(startPrice, endPrice, duration);

    // After 1 second on Monad (2 blocks)
    vm.warp(block.timestamp + 1);
    uint256 price1 = auction.currentPrice();

    // After 2 seconds (4 blocks)
    vm.warp(block.timestamp + 1);
    uint256 price2 = auction.currentPrice();

    // Price should decrease smoothly
    assertLt(price2, price1);
    assertGt(price2, endPrice);
}
```

### Testing Staleness Checks

If your contract checks oracle staleness, test with Monad-appropriate thresholds:

```solidity
function test_OracleStaleness_MonadThreshold() public {
    // Set Monad-appropriate staleness window (10 minutes, not 1 hour)
    oracle.setStalenessThreshold(600);

    // Fresh price — should work
    oracle.updatePrice(2000e8);
    uint256 price = oracle.getPrice();
    assertEq(price, 2000e8);

    // 9 minutes later — still fresh
    vm.warp(block.timestamp + 540);
    price = oracle.getPrice(); // Should succeed

    // 11 minutes later — stale
    vm.warp(block.timestamp + 660);
    vm.expectRevert("Stale price");
    oracle.getPrice();
}
```

---

## Invariant Testing

Invariant tests verify that properties hold across thousands of random function call sequences. Essential for stateful protocols, identical pattern to Ethereum.

### Basic Invariant Test

```solidity
contract VaultInvariantTest is Test {
    MyVault public vault;
    IERC20 public token;
    VaultHandler public handler;

    function setUp() public {
        token = new MockERC20("Test", "TST", 18);
        vault = new MyVault(token);
        handler = new VaultHandler(vault, token);
        targetContract(address(handler));
    }

    function invariant_TotalAssetsMatchesBalance() public view {
        assertEq(
            vault.totalAssets(),
            token.balanceOf(address(vault)),
            "Total assets must equal actual balance"
        );
    }

    function invariant_SharePriceNeverZero() public view {
        if (vault.totalSupply() > 0) {
            assertGt(vault.convertToAssets(1e18), 0, "Share price must never be zero");
        }
    }
}

contract VaultHandler is Test {
    MyVault public vault;
    IERC20 public token;

    constructor(MyVault _vault, IERC20 _token) {
        vault = _vault;
        token = _token;
    }

    function deposit(uint256 amount) public {
        amount = bound(amount, 1, 1e24);
        deal(address(token), msg.sender, amount);

        vm.startPrank(msg.sender);
        token.approve(address(vault), amount);
        vault.deposit(amount, msg.sender);
        vm.stopPrank();
    }

    function withdraw(uint256 shares) public {
        uint256 maxShares = vault.balanceOf(msg.sender);
        if (maxShares == 0) return;
        shares = bound(shares, 1, maxShares);

        vm.prank(msg.sender);
        vault.redeem(shares, msg.sender, msg.sender);
    }
}
```

---

## Testing Parallel Execution Behavior

**Hint: it's transparent to contracts.** You cannot and do not need to test for parallel execution. The Monad runtime guarantees that execution results are identical to sequential execution. Your tests produce the same results whether running against a Monad fork or a local EVM.

The only practical consideration:

```solidity
// This test verifies behavior under high contention
// (many users interacting simultaneously)
// The contract logic is the same, but this validates
// correctness under realistic Monad load patterns
function test_ConcurrentDepositsAndWithdrawals() public {
    // Simulate 50 deposits and 50 withdrawals in same block
    // This is realistic on Monad (10K TPS) but unlikely on Ethereum

    // Deposit phase
    for (uint256 i = 0; i < 50; i++) {
        address user = makeAddr(string(abi.encodePacked("depositor", i)));
        deal(address(token), user, 100e18);
        vm.startPrank(user);
        token.approve(address(vault), 100e18);
        vault.deposit(100e18, user);
        vm.stopPrank();
    }

    // Withdrawal phase (interleaved with new deposits in practice)
    for (uint256 i = 0; i < 25; i++) {
        address user = makeAddr(string(abi.encodePacked("depositor", i)));
        vm.prank(user);
        vault.redeem(vault.balanceOf(user), user, user);
    }

    // Invariant: remaining deposits are intact
    for (uint256 i = 25; i < 50; i++) {
        address user = makeAddr(string(abi.encodePacked("depositor", i)));
        assertEq(vault.balanceOf(user), vault.previewDeposit(100e18));
    }
}
```

---

## What NOT to Test

- **OpenZeppelin internals.** They work. Test YOUR logic on top of them.
- **Solidity language features.** The compiler works on Monad too.
- **Parallel execution correctness.** You cannot observe or test this from contract code. The runtime guarantees it.
- **Every getter.** If `name()` returns the name, it returns the name.
- **Happy path only.** Test the unhappy paths: zero values, max uint, unauthorized callers, reentrancy attempts.

**Focus testing effort on:** Custom business logic, mathematical operations (fuzz these), integration points with Monad protocols (fork-test these), access control boundaries, economic edge cases, and gas consumption (critical on Monad).

---

## Pre-Deploy Test Checklist for Monad

### Standard Checks (Same as Ethereum)

- [ ] All custom logic has unit tests with edge cases
- [ ] Zero amounts, max uint, empty arrays, self-transfers tested
- [ ] Access control verified — unauthorized calls revert
- [ ] Fuzz tests on all mathematical operations (minimum 1000 runs)
- [ ] Events verified with `expectEmit`
- [ ] Static analysis with `slither .` — no high/medium findings
- [ ] All tests pass: `forge test -vvv`

### Monad-Specific Checks

- [ ] Fork tests against Monad mainnet: `forge test --fork-url https://rpc.monad.xyz`
- [ ] Gas reports generated: `forge test --gas-report`
- [ ] Gas limits documented per function (for production gas limit settings)
- [ ] All external contract addresses use Monad-specific addresses (NOT Ethereum)
- [ ] Timestamp-dependent logic tested with sub-second granularity
- [ ] Oracle staleness thresholds appropriate for 500ms blocks
- [ ] High-contention scenarios tested (50+ users per block)
- [ ] Invariant tests for stateful protocols (vaults, AMMs, lending)
- [ ] Gas snapshots taken: `forge snapshot` (to catch regressions)

---

## Resources

- **Foundry Book:** https://book.getfoundry.sh/
- **Foundry Monad Template:** https://github.com/monad-developers/foundry-monad
- **Monad RPC:** https://rpc.monad.xyz (25 rps limit)
- **Monad Docs (deployment):** https://docs.monad.xyz/getting-started/deploy-smart-contract/foundry
- **Monad Docs (verification):** https://docs.monad.xyz/guides/verify-smart-contract/foundry

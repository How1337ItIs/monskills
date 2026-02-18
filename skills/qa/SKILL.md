---
name: qa
description: Pre-ship audit checklist for Monad dApps. Give this to a separate reviewer agent (or fresh context) AFTER the build is complete. Covers the bugs AI agents actually ship on Monad — validated against real deployments.
---

# dApp QA — Pre-Ship Audit for Monad

This skill is for **review, not building.** Give it to a fresh agent after the dApp is built. The reviewer should:

1. Read the source code (contracts, frontend, deployment scripts)
2. Open the app in a browser and click through every flow
3. Check every item below — report PASS/FAIL, don't fix

---

## What You Probably Got Wrong

**You're auditing with Ethereum assumptions.** Monad has different gas mechanics (full gas limit charged), 500ms blocks (instant confirmations), and Monad-specific protocol addresses. This checklist catches Monad-specific bugs that generic audits miss.

---

## Critical: Chain Configuration

- [ ] Chain ID is **143** (not 1, not 10, not 8453)
- [ ] RPC URL is `https://rpc.monad.xyz` (not Ethereum/L2 RPCs)
- [ ] Block explorer links go to `https://monad.explorer.caldera.xyz` (not Etherscan)
- [ ] Native token symbol is **MON** (not ETH)
- [ ] WMON address is `0x760AfE86e5de5fa0Ee542fc7B7B713e1c5425701` (not WETH)

```bash
# Quick check for hardcoded wrong chain IDs
grep -rn "chainId.*:.*1[^0-9]\|0x1[^0-9]" src/ app/ --include="*.ts" --include="*.tsx" --include="*.js"
# Check for wrong RPC URLs
grep -rn "mainnet\|infura\|alchemy" src/ app/ --include="*.ts" --include="*.tsx"
```

---

## Critical: Gas Limit Settings

Monad charges the **full gas limit**, not actual gas consumed. Oversized gas limits waste real MON.

- [ ] Contract calls set explicit gas limits where possible
- [ ] No calls with `gas: 30000000` (the max) unless justified
- [ ] Wallet integration doesn't silently set absurd gas limits
- [ ] Gas estimation works correctly (test: does `eth_estimateGas` return reasonable values?)

```bash
# Check for hardcoded gas limits
grep -rn "gasLimit\|gas:" contracts/ src/ --include="*.sol" --include="*.ts"
```

---

## Critical: Wallet Flow — Button Not Text

Open the app with NO wallet connected.

- [ ] **PASS:** A big, obvious Connect Wallet **button** is the primary UI element
- [ ] **FAIL:** Text saying "Connect your wallet" / "Please connect to continue" — AI agents always do this

---

## Critical: Four-State Button Flow

The app must show exactly ONE primary button at a time:

```
1. Not connected  → Connect Wallet button
2. Wrong network  → Switch to Monad button
3. Needs approval → Approve button
4. Ready          → Action button
```

Check specifically:
- [ ] Wrong network shows "Switch to Monad" (chain ID 143), not "Switch to Ethereum"
- [ ] Approve and Action buttons NOT both visible simultaneously
- [ ] Approve button stays disabled with spinner until block confirms (500ms on Monad — should be near-instant)
- [ ] No "pending" state lasting more than 2 seconds (500ms blocks mean confirmations are fast)

---

## Critical: Transaction Confirmation UX

Monad confirms transactions in ~500ms. The UX must reflect this.

- [ ] **FAIL:** "Waiting for confirmation..." spinner visible for more than 2 seconds on a normal tx
- [ ] **FAIL:** Polling interval set to 30000ms (30s) — makes UI feel broken when blocks are 500ms
- [ ] **PASS:** Polling interval is 1000-3000ms
- [ ] **PASS:** Transaction feedback appears within 1-2 seconds of wallet signature
- [ ] **PASS:** UI updates optimistically or on next block (~500ms)

---

## Critical: Contract Addresses

AI agents hallucinate addresses. Every address used in the dApp must be verified.

- [ ] All contract addresses exist on Monad Explorer
- [ ] Uniswap V3 addresses are Monad-specific (NOT Ethereum addresses — they differ!)
- [ ] WMON is `0x760AfE86e5de5fa0Ee542fc7B7B713e1c5425701`
- [ ] No Ethereum mainnet addresses accidentally used
- [ ] Token addresses verified against Monad Explorer, not copied from Ethereum

```bash
# Check for known Ethereum addresses that shouldn't be on Monad
grep -rn "0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2" . # WETH on Ethereum
grep -rn "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48" . # USDC on Ethereum
```

---

## Important: Wallet Support

- [ ] MetaMask works with Monad custom network (chain ID 143)
- [ ] Phantom wallet is in the wallet list (large Monad user base uses Phantom)
- [ ] Backpack wallet supported
- [ ] Network auto-add works (wallet prompts to add Monad network if not configured)

---

## Important: USD Values

- [ ] Token amounts show USD conversion: "100 MON (~$X.XX)"
- [ ] MON price fetched from a reliable source (Kuru, Monorail, or CoinGecko)
- [ ] No stale price data (should refresh at least every 60s)

---

## Important: Explorer Links

- [ ] Transaction hashes link to `https://monad.explorer.caldera.xyz/tx/0x...`
- [ ] Contract addresses link to `https://monad.explorer.caldera.xyz/address/0x...`
- [ ] Token pages link to `https://monad.explorer.caldera.xyz/token/0x...`
- [ ] NOT linking to etherscan.io, basescan.org, or any other explorer

---

## Important: Error Handling

- [ ] "Insufficient MON for gas" error is caught and shown clearly
- [ ] Gas limit exceeded errors explain that Monad charges full gas limit
- [ ] RPC errors (429, 502) have retry logic
- [ ] Transaction reverts show the revert reason, not a generic error

---

## Important: Mobile Experience

- [ ] App works on mobile browsers
- [ ] Wallet connection works on mobile (Phantom app, MetaMask app)
- [ ] Transaction buttons deep link to wallet app (fire TX first, then deep link after 1-2s delay)
- [ ] No deep link when inside a wallet's in-app browser (`window.ethereum` exists)

---

## Should Check: Performance

Monad's 500ms blocks mean you can poll aggressively, but don't overdo it.

- [ ] WebSocket connection used for real-time updates (if available)
- [ ] No excessive RPC calls (batching where possible)
- [ ] Event listeners clean up on component unmount
- [ ] Block number polling is reasonable (every 1-3 seconds, not every 100ms)

---

## Should Check: Branding & Metadata

- [ ] Tab title is the app name (not "Scaffold-ETH 2" or template default)
- [ ] README describes THIS project, not a template
- [ ] OG image is an absolute production URL
- [ ] Favicon is custom (not framework default)

---

## Audit Summary

Report each as PASS or FAIL:

### Ship-Blocking (Must fix before deploy)
- [ ] Chain ID is 143 everywhere
- [ ] RPC is `https://rpc.monad.xyz`
- [ ] Explorer links go to Monad Explorer
- [ ] Gas limits are reasonable (not max)
- [ ] Wallet connection is a BUTTON
- [ ] One button at a time (Connect → Switch to Monad → Approve → Action)
- [ ] Transaction confirms in < 2 seconds visually
- [ ] All contract addresses verified on Monad Explorer
- [ ] WMON address is correct

### Should Fix (Important for quality)
- [ ] Phantom wallet in wallet list
- [ ] USD values next to MON/token amounts
- [ ] Polling interval is 1000-3000ms
- [ ] Explorer links are Monad Explorer
- [ ] Error messages are clear for gas limit issues
- [ ] Mobile wallet deep linking works
- [ ] Custom branding (not template defaults)
- [ ] OG image is absolute URL

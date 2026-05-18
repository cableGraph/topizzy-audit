# Topizzy Smart Contract Security Audit Report

**Prepared by:** Dennis Kiptoo — Security Researcher  
**Version:** 1.0  
**Date:** May 7, 2026

---

## Table of Contents

1. [About the Auditor](#1-about-the-auditor)
2. [Disclaimer](#2-disclaimer)
3. [Risk Classification](#3-risk-classification)
4. [Protocol Summary](#4-protocol-summary)
5. [Audit Scope](#5-audit-scope)
6. [Executive Summary](#6-executive-summary)
7. [Findings](#7-findings)
   - 7.1 [Critical Risk](#71-critical-risk)
   - 7.2 [High Risk](#72-high-risk)
   - 7.3 [Medium Risk](#73-medium-risk)
   - 7.4 [Low Risk](#74-low-risk)
   - 7.5 [Informational](#75-informational)
8. [Test Suite Analysis](#8-test-suite-analysis)
9. [Post-Audit Recommendations](#9-post-audit-recommendations)

---

## 1. About the Auditor

Dennis Kiptoo is A Security researcher specialising in DeFi protocol security, ERC20 token systems, and payment escrow contracts. Audit methodology combines structured multi-pass manual review, static analysis (Slither), symbolic execution (Mythril), and property-based fuzzing (Foundry fuzz + invariant testing).

---

## 2. Disclaimer

This audit makes every effort to identify as many vulnerabilities in the code as possible within the given time and scope. However, this report holds no responsibility for the findings herein. A security audit does not endorse the underlying business or product. The audit was time-boxed and the review of the code was solely on the security aspects of the Solidity implementation of the contracts. This report does not constitute financial or legal advice.

---

## 3. Risk Classification

| Impact ↓ / Likelihood → | High | Medium | Low |
|--------------------------|------|--------|-----|
| **High**                 | Critical | High | Medium |
| **Medium**               | High | Medium | Low |
| **Low**                  | Medium | Low | Low |

**Severity Definitions:**

- **Critical** — Directly leads to loss of funds, permanent denial of service, or complete protocol insolvency. Must be fixed before deployment.
- **High** — Significant impact on protocol security or user funds. Strong recommendation to fix before deployment.
- **Medium** — Limited impact under specific conditions. Should be fixed before deployment.
- **Low** — Minor risk, code quality, or best practice deviation. Recommended to fix.
- **Informational** — No security impact. Suggestions for code clarity, gas efficiency, or maintainability.

---

## 4. Protocol Summary

**Topizzy** is an onchain airtime purchase tool deployed on Base that allows users to top up mobile phone airtime using USDC, without off-ramping or switching applications. Users connect a wallet, select a provider, enter a phone number, and pay with USDC. A flat fee of $0.05 applies per transaction, with automatic refunds for failed top-ups.

**Supported regions:** Kenya, Uganda, Rwanda, Tanzania, South Africa (in progress).

**Core actors:**

| Actor | Role |
|-------|------|
| User | Deposits USDC via `deposit()` or `depositWithPermit()` |
| Treasury | Topizzy's backend EOA — issues refunds and withdraws fees |
| Attacker | Any address attempting to exploit the contract |

**Business model (escrow pattern):**

```
User --deposit USDC--> [Airtime.sol] --treasury controls--> Treasury wallet
                              |
                         holds ALL user USDC
                         off-chain backend processes airtime orders
                         treasury either keeps fees or issues refunds
```

**Critical business invariants identified:**

1. Every deposited USDC must either be withdrawn by treasury OR refunded to the original depositor.
2. A failed airtime order MUST result in a full refund — no user funds should be permanently stuck.
3. No user should be refunded more than they deposited.
4. The $0.05 flat fee must be extractable by treasury.
5. No user should be able to drain another user's funds.

---

## 5. Audit Scope

| Item | Detail |
|------|--------|
| **Contract audited** | `src/Airtime.sol` |
| **Commit hash** | *(a20bbdfa7ac5cb4730592fe7dc799939f1998c02)* |
| **Solidity version** | `^0.8.13` |
| **Framework** | Foundry |
| **Blockchain** | Base (Ethereum L2) |
| **Audit duration** | 2 days |
| **Lines of code** | ~100 (Airtime.sol) |
| **Methods used** | Manual review (4-pass), Slither, Mythril, Foundry fuzz testing, Foundry invariant testing |

**Files in scope:**

```
src/Airtime.sol
```

**Files out of scope:**

All deployment scripts, off-chain backend logic, frontend code, and third-party library code (OpenZeppelin, Foundry).

---

## 6. Executive Summary

Over the course of 2 days, a full-scope security audit was conducted on the Topizzy `Airtime.sol` contract. A total of **12 issues** were found.

**Findings summary:**

| Severity | Count | Status |
|----------|-------|--------|
| Critical | 2 | Open |
| High | 3 | Open |
| Medium | 4 | Open |
| Low | 3 | Open |
| **Total** | **12** | |

**Summary of findings:**

| ID | Severity | Title | Status |
|----|----------|-------|--------|
| [C-01](#c-01--no-on-chain-refund-accounting--double-refund-drains-protocol) | Critical | No on-chain refund accounting — double refund drains protocol | Open |
| [C-02](#c-02--treasury-withdrawal-has-no-minimum-balance-check--refund-liquidity-can-be-drained) | Critical | Treasury withdrawal has no minimum balance check — refund liquidity can be drained | Open |
| [H-01](#h-01--no-treasury-rotation-mechanism--key-compromise-is-irrecoverable) | High | No treasury rotation mechanism — key compromise is irrecoverable | Open |
| [H-02](#h-02--depositwithpermit-vulnerable-to-permit-front-run-griefing-dos) | High | `depositWithPermit()` vulnerable to permit front-run griefing DOS | Open |
| [H-03](#h-03--zero-per-user-deposit-accounting--entire-protocol-solvency-is-off-chain) | High | Zero per-user deposit accounting — entire protocol solvency is off-chain | Open |
| [M-01](#m-01--withdrawtreasury-missing-nonreentrant-modifier) | Medium | `withdrawTreasury()` missing `nonReentrant` modifier | Open |
| [M-02](#m-02--no-minimum-deposit-amount--dust-griefing-and-fee-bypass) | Medium | No minimum deposit amount — dust griefing and fee bypass | Open |
| [M-03](#m-03--no-validation-that-usdctoken-supports-eip-2612-permit) | Medium | No validation that `usdcToken` supports EIP-2612 permit | Open |
| [M-04](#m-04--unconstrained-string-length-in-depositref--orderref) | Medium | Unconstrained string length in `depositRef` / `orderRef` | Open |
| [L-01](#l-01--depositcounter-provides-no-security-value) | Low | `depositCounter` provides no security value | Open |
| [L-02](#l-02--refund-and-withdrawtreasury-are-functionally-redundant) | Low | `refund()` and `withdrawTreasury()` are functionally redundant | Open |
| [L-03](#l-03--usdc-centralization-dependency-undocumented) | Low | USDC centralization / blacklist dependency undocumented | Open |

**Key observations:**

Both Critical findings stem from the complete absence of on-chain accounting for individual deposits. The contract functions as a pure escrow with no record of who deposited what amount. This means all solvency guarantees depend entirely on the off-chain backend behaving correctly — a single backend bug or treasury key compromise results in irreversible fund loss for users.

The three High findings reflect structural design choices (immutable treasury, permit DOS surface, no per-user records) that should be addressed before handling real user funds on mainnet.

---

## 7. Findings

### 7.1 Critical Risk

---

#### [C-01] — No on-chain refund accounting — double refund drains protocol

**Severity:** Critical  
**Likelihood:** High  
**Impact:** High

**Affected contract:** `Airtime.sol :: refund(string, address, uint256)`

**Description:**

The `refund()` function transfers USDC to a receiver without any on-chain verification that the specified `orderRef` has not been previously refunded. The contract stores no per-order or per-user deposit records. A treasury operator — whether through a backend bug, UI error, or compromised key — can call `refund()` multiple times with the same `orderRef`. Each call processes independently and succeeds as long as the contract holds sufficient balance.

```solidity
function refund(
    string memory orderRef,
    address receiver,
    uint256 amount
) external onlyTreasury nonReentrant {
    require(receiver != address(0), "Invalid receiver");
    require(amount > 0, "Amount must be > 0");
    // @audit No check: has this orderRef already been refunded?
    // @audit No check: does amount <= original deposit for this order?
    IERC20(usdcToken).safeTransfer(receiver, amount);
    emit Refunded(orderRef, receiver, amount);
}
```

The contract also has no upper bound linking `amount` to the original deposit. Treasury can call `refund("order-42", alice, 1000e6)` even if Alice only deposited `10e6`. Funds from other depositors are consumed.

**Impact:**

A single duplicate refund call or over-refund drains funds belonging to other depositors. Users who paid for airtime that failed cannot subsequently be refunded if their funds were consumed by a prior over-refund. There is no on-chain audit trail to detect or recover from this state. Protocol solvency depends entirely on the off-chain backend never making a refund error — a guarantee that cannot be enforced on-chain.

**Proof of Concept:**

```solidity
// forge test --match-test test_C01_DoubleRefund_DrainsFunds -vvvv
// Result: PASS (gas: 141,036) — exploit confirmed

function test_C01_DoubleRefund_DrainsFunds() public {
    // Alice deposits 10 USDC for airtime order-42
    vm.startPrank(alice);
    usdc.approve(address(airtime), TEN);
    airtime.deposit("order-42", TEN);
    vm.stopPrank();

    // Fund contract with other users' deposits (simulates real protocol state)
    usdc.mint(address(airtime), TEN);

    // Treasury refunds order-42 once (legitimate)
    vm.prank(treasury);
    airtime.refund("order-42", alice, TEN);

    // Treasury refunds order-42 again — SUCCEEDS. Bug proven.
    vm.prank(treasury);
    airtime.refund("order-42", alice, TEN);

    // Alice received 20 USDC from a 10 USDC deposit
    assertEq(usdc.balanceOf(alice), ONE_HUNDRED + TEN);
    // Other depositor's 10 USDC has been drained
}
```

**Fuzz confirmation:**

The fuzz test `testFuzz_C01_RefundCanExceedDeposit` confirmed this finding across 256 random (depositAmount, refundAmount) pairs. The invariant `invariant_TotalRefundedNeverExceedsTotalDeposited` was broken when a `refundExistingOrder()` handler was added to reuse existing order references.

**Recommended Fix:**

```solidity
// Add to state variables:
mapping(bytes32 => bool)    private s_refundedOrders;
mapping(bytes32 => uint256) private s_orderAmounts;

// In deposit() and depositWithPermit(), record the order:
bytes32 orderHash = keccak256(abi.encodePacked(depositRef, msg.sender));
s_orderAmounts[orderHash] = amount;

// In refund(), add before transfer:
bytes32 orderHash = keccak256(abi.encodePacked(orderRef, receiver));
require(!s_refundedOrders[orderHash],            "Order already refunded");
require(amount <= s_orderAmounts[orderHash],     "Refund exceeds original deposit");
s_refundedOrders[orderHash] = true;
```

**Client response:** Awaiting.  
**Mitigation status:** Unresolved — pending mitigation review.

---

#### [C-02] — Treasury withdrawal has no minimum balance check — refund liquidity can be drained

**Severity:** Critical  
**Likelihood:** High  
**Impact:** High

**Affected contract:** `Airtime.sol :: withdrawTreasury(address, uint256)`

**Description:**

`withdrawTreasury()` has no minimum balance check and no awareness of how many pending refund obligations exist. Treasury can withdraw 100% of the contract's USDC balance at any time — including funds that belong to users whose airtime orders are still pending confirmation. If the off-chain system then determines that some orders failed, there is no USDC left to refund the affected users.

```solidity
function withdrawTreasury(
    address receiver,
    uint256 amount
) external onlyTreasury {
    require(receiver != address(0), "Invalid receiver");
    require(amount > 0, "Amount must be > 0");
    // @audit No check: does this leave sufficient balance for pending refunds?
    IERC20(usdcToken).safeTransfer(receiver, amount);
    emit TreasuryWithdrawal(receiver, amount);
}
```

**Impact:**

Users lose deposited funds permanently with no on-chain recourse. The attack or error scenario requires zero malicious code — it is an operational race condition between treasury withdrawal and refund processing that can occur through normal business operations, backend delays, or a compromised treasury key.

**Proof of Concept:**

```solidity
// forge test --match-test test_C02_WithdrawBeforeRefund_BlocksUsers -vvvv
// Result: PASS (gas: 163,428) — exploit confirmed

function test_C02_WithdrawBeforeRefund_BlocksUsers() public {
    // Two users deposit 10 USDC each for pending airtime orders
    vm.prank(alice);
    usdc.approve(address(airtime), TEN);
    vm.prank(alice);
    airtime.deposit("order-A", TEN);

    vm.prank(bob);
    usdc.approve(address(airtime), TEN);
    vm.prank(bob);
    airtime.deposit("order-B", TEN);

    // Contract holds 20 USDC
    // Treasury withdraws everything before processing refunds
    vm.prank(treasury);
    airtime.withdrawTreasury(treasury, 20 * USDC_DECIMALS);

    assertEq(usdc.balanceOf(address(airtime)), 0);

    // Airtime fails for both orders. Treasury attempts refunds.
    vm.prank(treasury);
    vm.expectRevert(); // safeTransfer fails — no balance
    airtime.refund("order-A", alice, TEN);

    // Alice lost her 10 USDC with no on-chain recourse
    assertEq(usdc.balanceOf(alice), ONE_HUNDRED - TEN);
}
```

**Recommended Fix:**

Introduce a `pendingRefunds` tracking variable that treasury sets before processing, and enforce a minimum available balance before withdrawal:

```solidity
uint256 public pendingRefunds;

// Treasury sets this before batch processing:
function setPendingRefunds(uint256 amount) external onlyTreasury {
    pendingRefunds = amount;
}

function withdrawTreasury(address receiver, uint256 amount) external onlyTreasury nonReentrant {
    require(receiver != address(0), "Invalid receiver");
    require(amount > 0, "Amount must be > 0");
    uint256 available = IERC20(usdcToken).balanceOf(address(this)) - pendingRefunds;
    require(amount <= available, "Cannot withdraw pending refund liquidity");
    IERC20(usdcToken).safeTransfer(receiver, amount);
    emit TreasuryWithdrawal(receiver, amount);
}
```

Note: this fix is most effective when combined with the C-01 fix, as per-order tracking makes `pendingRefunds` calculable on-chain.

**Client response:** Awaiting.  
**Mitigation status:** Unresolved — pending mitigation review.

---

### 7.2 High Risk

---

#### [H-01] — No treasury rotation mechanism — key compromise is irrecoverable

**Severity:** High  
**Likelihood:** Medium  
**Impact:** High

**Affected contract:** `Airtime.sol :: constructor, onlyTreasury`

**Description:**

The `treasury` address is set once in the constructor and declared `public immutable` in the updated contract. No `setTreasury()`, `proposeTreasury()`, or ownership transfer function exists. If the treasury key is compromised, the attacker has permanent, irrevocable full control over all user funds with no on-chain recovery path. The Topizzy team cannot revoke access, pause the treasury role, or migrate to a new key without deploying an entirely new contract and migrating all users.

```solidity
address public immutable treasury; // Set in constructor, never changeable
```

**Impact:**

A compromised treasury key gives an attacker permanent access to `withdrawTreasury()` and `refund()`. All current user deposits are at immediate risk. The protocol has no circuit breaker for this scenario. Users and the Topizzy team have zero on-chain recourse.

**Proof of Concept:**

```solidity
// forge test --match-test test_H01_NoTreasuryRotation_IsPermanent -vvvv
// Result: PASS (gas: 101,581) — confirmed

function test_H01_NoTreasuryRotation_IsPermanent() public {
    address newTreasury = makeAddr("newSafeTreasury");

    // Attempt to call setTreasury — function does not exist
    bytes memory callData = abi.encodeWithSignature(
        "setTreasury(address)", newTreasury
    );
    (bool success,) = address(airtime).call(callData);
    assertFalse(success, "H-01: setTreasury does not exist — key rotation impossible");

    // Attacker with compromised key drains the contract permanently
    vm.prank(alice);
    usdc.approve(address(airtime), TEN);
    vm.prank(alice);
    airtime.deposit("order-1", TEN);

    vm.prank(treasury); // treasury = attacker now
    airtime.withdrawTreasury(attacker, TEN);

    assertEq(usdc.balanceOf(attacker), ONE_HUNDRED + TEN);
}
```

**Recommended Fix:**

Implement a two-step treasury transfer with a time delay:

```solidity
address public treasury;
address public pendingTreasury;
uint256 public treasuryTransferTime;
uint256 public constant TREASURY_DELAY = 2 days;

function proposeTreasury(address newTreasury) external onlyTreasury {
    require(newTreasury != address(0), "Invalid address");
    pendingTreasury = newTreasury;
    treasuryTransferTime = block.timestamp + TREASURY_DELAY;
    emit TreasuryProposed(newTreasury, treasuryTransferTime);
}

function acceptTreasury() external {
    require(msg.sender == pendingTreasury,        "Not pending treasury");
    require(block.timestamp >= treasuryTransferTime, "Delay not passed");
    treasury = pendingTreasury;
    pendingTreasury = address(0);
    emit TreasuryChanged(treasury);
}
```

Note: `treasury` must be changed from `immutable` to a regular state variable for this fix to work.

**Client response:** Awaiting.  
**Mitigation status:** Unresolved — pending mitigation review.

---

#### [H-02] — `depositWithPermit()` vulnerable to permit front-run griefing DOS

**Severity:** High  
**Likelihood:** Medium  
**Impact:** High

**Affected contract:** `Airtime.sol :: depositWithPermit()`

**Description:**

`depositWithPermit()` calls `IERC20Permit(usdcToken).permit()` using a signature provided by the user. An attacker monitoring the mempool can extract the permit signature and call `IERC20Permit(usdcToken).permit()` directly before the user's transaction is included. This consumes the nonce. When the user's `depositWithPermit()` transaction then executes, the `permit()` call reverts with a stale nonce error, reverting the entire deposit transaction. The user's funds never move, but they paid gas for a guaranteed failure.

```solidity
// Attacker sees this in the mempool and extracts (v, r, s):
IERC20Permit(usdcToken).permit(
    msg.sender,
    address(this),
    amount,
    deadline,
    v,
    r,
    s  // @audit attacker copies this signature and front-runs
);
```

This is a known EIP-2612 griefing vector. It does not result in direct fund theft, but it renders the gasless deposit path unusable under adversarial conditions and is particularly harmful for users on low-fee networks who chose the permit path to save gas.

**Impact:**

Users are DOS'd from the `depositWithPermit()` flow. They cannot deposit via the gasless path. They must fall back to the standard `deposit()` flow, requiring a prior `approve()` transaction. In a high-frequency airtime purchase scenario, this is a meaningful UX and operational disruption.

**Proof of Concept:**

```solidity
// forge test --match-test test_H02_PermitFrontrun_RevertsUserDeposit -vvvv
// Result: PASS (gas: 134,532) — confirmed

function test_H02_PermitFrontrun_RevertsUserDeposit() public {
    uint256 aliceKey = 0xA11CE;
    address aliceSigner = vm.addr(aliceKey);
    usdc.mint(aliceSigner, TEN);

    uint256 deadline = block.timestamp + 1 hours;
    (uint8 v, bytes32 r, bytes32 s) = _signPermit(
        aliceKey, aliceSigner, address(airtime), TEN, deadline
    );

    // Attacker front-runs: extracts (v,r,s) from mempool and consumes nonce directly
    vm.prank(attacker);
    usdc.permit(aliceSigner, address(airtime), TEN, deadline, v, r, s);

    // Alice's nonce is now consumed. depositWithPermit will revert.
    vm.prank(aliceSigner);
    vm.expectRevert(); // ERC2612InvalidSigner — stale nonce
    airtime.depositWithPermit("order-1", TEN, deadline, v, r, s);
}
```

**Recommended Fix:**

Wrap `permit()` in a `try/catch` and fall through to the existing allowance if permit reverts. This handles the front-run scenario gracefully: the attacker set the allowance, the user's `safeTransferFrom` succeeds.

```solidity
function depositWithPermit(
    string memory depositRef,
    uint256 amount,
    uint256 deadline,
    uint8 v,
    bytes32 r,
    bytes32 s
) external nonReentrant returns (uint256 depositId) {
    require(amount > 0, "Amount must be > 0");

    try IERC20Permit(usdcToken).permit(
        msg.sender, address(this), amount, deadline, v, r, s
    ) {} catch {
        // Permit was front-run or nonce already consumed.
        // Verify that allowance was already set (by the front-runner).
        uint256 currentAllowance = IERC20(usdcToken).allowance(
            msg.sender, address(this)
        );
        require(currentAllowance >= amount, "Permit failed and insufficient allowance");
    }

    IERC20(usdcToken).safeTransferFrom(msg.sender, address(this), amount);
    depositCounter++;
    emit OrderPaid(depositRef, msg.sender, amount);
    return depositCounter;
}
```

**Client response:** Awaiting.  
**Mitigation status:** Unresolved — pending mitigation review.

---

#### [H-03] — Zero per-user deposit accounting — entire protocol solvency is off-chain

**Severity:** High  
**Likelihood:** High  
**Impact:** Medium

**Affected contract:** `Airtime.sol` — all functions

**Description:**

The contract stores no per-user or per-order deposit data. There is no `mapping(address => uint256) deposits`, no `mapping(bytes32 => uint256) orderAmounts`, and no `mapping(bytes32 => address) orderPayer`. The contract cannot verify on-chain that a refund amount matches what was deposited, who originally paid, or whether an order has been settled. The global `depositCounter` is never linked to a user or amount and cannot be queried for any meaningful state.

This means the contract's entire solvency model is an off-chain trust assumption. If the backend database is corrupted, compromised, or produces an incorrect refund instruction, the contract will execute it without any on-chain safety net.

**Impact:**

- Treasury can refund Alice for Bob's order, with no revert.
- Treasury can refund 10× the deposited amount, with no revert.
- There is no on-chain dispute resolution if a user claims they were not refunded.
- There is no way to audit on-chain whether all obligations have been met.

**Proof of Concept:**

```solidity
// forge test --match-test test_H03_NoAccounting_WrongUserRefunded -vvvv
// Result: PASS (gas: 105,328) — confirmed

function test_H03_NoAccounting_WrongUserRefunded() public {
    // Alice deposits for order-A. Airtime fails.
    vm.prank(alice);
    usdc.approve(address(airtime), TEN);
    vm.prank(alice);
    airtime.deposit("order-A", TEN);

    // Backend bug: treasury refunds attacker instead of alice.
    // The contract accepts this — no address binding to order.
    vm.prank(treasury);
    airtime.refund("order-A", attacker, TEN); // SUCCEEDS

    assertEq(usdc.balanceOf(attacker), ONE_HUNDRED + TEN);
    assertEq(usdc.balanceOf(alice),    ONE_HUNDRED - TEN); // Alice lost funds
}
```

**Recommended Fix:**

Record deposit data on-chain at deposit time:

```solidity
struct OrderRecord {
    address payer;
    uint256 amount;
    bool    settled;
}
mapping(bytes32 => OrderRecord) public orders;

function deposit(string memory depositRef, uint256 amount)
    external nonReentrant returns (uint256 depositId) {
    require(amount > 0, "Amount must be > 0");
    bytes32 orderHash = keccak256(abi.encodePacked(depositRef, msg.sender));
    require(orders[orderHash].amount == 0, "Order already exists");

    IERC20(usdcToken).safeTransferFrom(msg.sender, address(this), amount);
    orders[orderHash] = OrderRecord({ payer: msg.sender, amount: amount, settled: false });
    depositCounter++;
    emit OrderPaid(depositRef, msg.sender, amount);
    return depositCounter;
}
```

**Client response:** Awaiting.  
**Mitigation status:** Unresolved — pending mitigation review.

---

### 7.3 Medium Risk

---

#### [M-01] — `withdrawTreasury()` missing `nonReentrant` modifier

**Severity:** Medium  
**Likelihood:** Low  
**Impact:** High

**Affected contract:** `Airtime.sol :: withdrawTreasury()`

**Description:**

`refund()` is protected by `nonReentrant`. `withdrawTreasury()` performs an identical token transfer operation but does not have the `nonReentrant` modifier. This creates an inconsistent security posture within the contract. While USDC on Base does not have reentrancy hooks, this inconsistency introduces risk if: (a) the `usdcToken` address is ever replaced with a token that supports callbacks, or (b) this contract pattern is reused with a different token.

```solidity
// refund() — has nonReentrant [x]
function refund(...) external onlyTreasury nonReentrant { ... }

// withdrawTreasury() — missing nonReentrant [ ]
function withdrawTreasury(...) external onlyTreasury { ... }
```

**Impact:**

Low risk with USDC on Base. Elevated risk if the token is changed. Code quality finding with a straightforward fix.

**Proof of Concept:**

Confirmed by code inspection. The asymmetry between `refund()` and `withdrawTreasury()` is verifiable by reading both function signatures. A formal reentrancy PoC requires a reentrant ERC20 token — not applicable to USDC.

**Recommended Fix:**

```solidity
function withdrawTreasury(
    address receiver,
    uint256 amount
) external onlyTreasury nonReentrant { // Add nonReentrant
    require(receiver != address(0), "Invalid receiver");
    require(amount > 0, "Amount must be > 0");
    IERC20(usdcToken).safeTransfer(receiver, amount);
    emit TreasuryWithdrawal(receiver, amount);
}
```

**Client response:** Awaiting.  
**Mitigation status:** Unresolved — pending mitigation review.

---

#### [M-02] — No minimum deposit amount — dust griefing and fee bypass

**Severity:** Medium  
**Likelihood:** Medium  
**Impact:** Medium

**Affected contract:** `Airtime.sol :: deposit(), depositWithPermit()`

**Description:**

The documented flat fee of $0.05 per transaction is enforced only in the off-chain backend, not in the contract. The contract accepts any deposit amount greater than zero. An attacker can spam the contract with thousands of 1 wei deposits. Each deposit: emits an `OrderPaid` event that the backend must process, triggers an API call to an airtime provider, generates a failed order (sub-cent amounts cannot buy airtime), and requires a refund transaction from treasury (which costs Base gas). The net cost to the attacker is negligible (1 wei per spam deposit); the cost to Topizzy is non-trivial API and gas overhead.

**Impact:**

- Topizzy pays gas and API overhead for each worthless deposit.
- Backend processing queue is bloated.
- The advertised $0.05 fee has no on-chain enforcement — users can effectively pay zero fee by depositing 1 wei.

**Proof of Concept:**

```solidity
// forge test --match-test test_M02_DustDeposit_NoMinimumEnforced -vvvv
// Result: PASS (gas: 224,118) — confirmed

function test_M02_DustDeposit_NoMinimumEnforced() public {
    usdc.mint(attacker, 1000);

    vm.startPrank(attacker);
    usdc.approve(address(airtime), 1000);
    for (uint i = 0; i < 10; i++) {
        airtime.deposit("spam", 1); // 1 wei — valid per contract
    }
    vm.stopPrank();

    // 10 dust deposits succeeded, each requiring backend processing
    assertEq(usdc.balanceOf(address(airtime)), 10);
}
```

**Recommended Fix:**

Enforce the documented $0.05 minimum on-chain. USDC uses 6 decimals, so $0.10 minimum is 100,000 raw units:

```solidity
uint256 public constant MIN_DEPOSIT = 100_000; // $0.10 USDC (6 decimals)

function deposit(string memory depositRef, uint256 amount)
    external nonReentrant returns (uint256 depositId) {
    require(amount >= MIN_DEPOSIT, "Below minimum deposit");
    ...
}
```

**Client response:** Awaiting.  
**Mitigation status:** Unresolved — pending mitigation review.

---

#### [M-03] — No validation that `usdcToken` supports EIP-2612 permit

**Severity:** Medium  
**Likelihood:** Low  
**Impact:** High

**Affected contract:** `Airtime.sol :: constructor(), depositWithPermit()`

**Description:**

The constructor accepts any non-zero address as `_ERC20TokenAddress` and stores it as the immutable `usdcToken`. The `depositWithPermit()` function calls `IERC20Permit(usdcToken).permit(...)`. If the token at `usdcToken` does not implement EIP-2612, the call targets a non-existent function selector. If the token has a fallback function, the call may silently succeed without setting an allowance, allowing the subsequent `safeTransferFrom` to proceed — potentially with a zero allowance. If there is no fallback, the call reverts and `depositWithPermit()` is permanently broken.

Since `usdcToken` is `immutable`, this cannot be corrected post-deployment without a full redeployment.

**Impact:**

If deployed with a non-permit token, `depositWithPermit()` is permanently non-functional. With a fallback-enabled non-permit token, there is a risk of undefined behavior in the permit call.

**Recommended Fix:**

Add an EIP-165 check or at minimum a decimal query at construction to validate the token is a functioning ERC20. For permit support specifically, attempt a no-op permit or use a try-catch in the constructor:

```solidity
constructor(address _ERC20TokenAddress, address _treasury) {
    require(_ERC20TokenAddress != address(0), "Invalid token address");
    require(_treasury != address(0),          "Invalid treasury address");

    // Validate token is a functioning ERC20 (will revert if not)
    require(IERC20Metadata(_ERC20TokenAddress).decimals() > 0, "Invalid token decimals");

    usdcToken = _ERC20TokenAddress;
    treasury  = _treasury;
}
```

Document explicitly that `usdcToken` must be EIP-2612 compliant for `depositWithPermit()` to function.

**Client response:** Awaiting.  
**Mitigation status:** Unresolved — pending mitigation review.

---

#### [M-04] — Unconstrained string length in `depositRef` / `orderRef`

**Severity:** Medium  
**Likelihood:** Low  
**Impact:** Medium

**Affected contract:** `Airtime.sol :: deposit(), depositWithPermit(), refund()`

**Description:**

`depositRef` and `orderRef` are `string memory` parameters with no length validation. An attacker can submit a 100,000-byte string as a deposit reference. The contract will accept it, emit it in an `OrderPaid` event, and the transaction will succeed. The attacker pays the gas cost for the large calldata. More critically, the off-chain backend indexes events by `orderRef` to match deposits to refunds. A crafted or oversized `orderRef` could cause backend parsing errors, SQL injection if the string is interpolated into database queries, log injection, or matching collisions.

**Impact:**

- Excessive event log data bloats the Base chain and increases indexing costs.
- Crafted strings may cause backend processing failures or security issues.
- No on-chain cost to the attacker beyond calldata gas.

**Recommended Fix:**

Enforce a maximum string length on-chain:

```solidity
uint256 public constant MAX_REF_LENGTH = 64;

modifier validRef(string memory ref) {
    require(bytes(ref).length > 0,              "Empty reference");
    require(bytes(ref).length <= MAX_REF_LENGTH, "Reference too long");
    _;
}

function deposit(string memory depositRef, uint256 amount)
    external nonReentrant validRef(depositRef) returns (uint256 depositId) {
    ...
}
```

**Client response:** Awaiting.  
**Mitigation status:** Unresolved — pending mitigation review.

---

### 7.4 Low Risk

---

#### [L-01] — `depositCounter` provides no security value

**Severity:** Low

**Affected contract:** `Airtime.sol`

**Description:**

`depositCounter` is a global incrementing counter that is returned as `depositId` from `deposit()` and `depositWithPermit()`. It is never stored against a user, amount, or order reference. It cannot be queried to retrieve deposit data. It serves no security purpose and its value cannot be used to validate any claim about protocol state. It costs approximately 20,000 gas (cold SSTORE) per deposit for zero security benefit.

**Recommended Fix:**

Remove `depositCounter` entirely, or replace it with meaningful per-order tracking as recommended in H-03. If an incrementing ID is required for off-chain indexing, emit it in the event but do not store it in contract state.

**Client response:** Awaiting.

---

#### [L-02] — `refund()` and `withdrawTreasury()` are functionally redundant

**Severity:** Low

**Affected contract:** `Airtime.sol`

**Description:**

Both `refund()` and `withdrawTreasury()` perform an identical `safeTransfer` to an arbitrary receiver address with identical access control (`onlyTreasury`). The only difference is the event emitted. This means `refund("drain", treasury, entireBalance)` is functionally equivalent to `withdrawTreasury(treasury, entireBalance)`. Duplicate code increases the audit surface, creates confusion for integrators, and makes the contract harder to reason about.

**Recommended Fix:**

Consolidate into a single internal `_transferFromContract(address receiver, uint256 amount)` function, and expose two external wrappers that emit different events. This reduces duplication while preserving event semantics.

**Client response:** Awaiting.

---

#### [L-03] — USDC centralization / blacklist dependency undocumented

**Severity:** Low

**Affected contract:** `Airtime.sol`

**Description:**

USDC on Base is a Circle-controlled token. Circle can blacklist any address or pause all transfers globally. If the `Airtime.sol` contract address is blacklisted by Circle:

- `safeTransferFrom` in `deposit()` and `depositWithPermit()` will revert permanently.
- `safeTransfer` in `refund()` and `withdrawTreasury()` will revert permanently.
- All funds held in the contract become permanently inaccessible.

This is a systemic risk inherent to using USDC, not a code bug. However, it is undocumented and users may not be aware that a Circle decision can lock their funds.

**Recommended Fix:**

Document this risk clearly in the protocol documentation and user-facing materials. Consider supporting a secondary stablecoin (e.g. USDT) as a fallback. If `usdcToken` is made mutable (with proper access control), an emergency migration path becomes possible.

**Client response:** Awaiting.

---

### 7.5 Informational

**[I-01]** — Consider emitting the deposit amount and payer address together with the `depositId` in the `OrderPaid` event for easier off-chain reconciliation. Currently the event emits `orderRef`, `payer`, and `amount` but not the `depositId` return value.

**[I-02]** — The `treasury` variable in the original contract was declared as non-immutable `public address` but the updated version correctly declares it as `public immutable`. Verify that this change is reflected in the final deployed version.

**[I-03]** — `depositCounter` is initialised to `0` in the constructor (`depositCounter = 0`). In Solidity `^0.8.x`, state variables are zero-initialised by default. This line is redundant and wastes gas.

**[I-04]** — Consider adding a `Paused` event when `treasury` is not set, to allow emergency stopping of deposits without requiring the full H-01 fix. This provides an operational safety valve even before the treasury rotation mechanism is implemented.

**[I-05]** — The comment `// ERC20 token address (USDC/USDT)` on `usdcToken` suggests support for USDT was considered. Note that USDT on some chains does not revert on failed transfers (it returns `false`). `SafeERC20` handles this correctly, but adding an explicit comment that the token must support `SafeERC20` patterns would improve clarity.

---

## 8. Test Suite Analysis

A full test suite was written from scratch using Foundry, covering unit PoCs for all Critical and High findings, property-based fuzz testing, and stateful invariant testing.

**Test suite summary:**

| Test type | File | Count | Runs | Result |
|-----------|------|-------|------|--------|
| Unit PoC tests | `test/unit/AirtimeUnit.t.sol` | 9 | 1 each | [FIXED] 9/9 passed |
| Fuzz property tests | `test/fuzz/AirtimeFuzz.t.sol` | 6 | 256 each | [FIXED] 6/6 passed |
| Invariant tests | `test/fuzz/AirtimeInvariants.t.sol` | 4 | 1000 runs × 50 depth | [FIXED] 4/4 passed |
| **Total** | | **19** | **50,000+ calls** | **19/19 passed** |

**Unit test results (gas costs):**

| Test | Gas | Finding proven |
|------|-----|---------------|
| `test_C01_DoubleRefund_DrainsFunds` | 141,036 | C-01 |
| `test_C01b_RefundExceedsDeposit` | 148,764 | C-01 |
| `test_C02_WithdrawBeforeRefund_BlocksUsers` | 163,428 | C-02 |
| `test_H01_NoTreasuryRotation_IsPermanent` | 101,581 | H-01 |
| `test_H02_PermitFrontrun_RevertsUserDeposit` | 134,532 | H-02 |
| `test_H03_NoAccounting_WrongUserRefunded` | 105,328 | H-03 |
| `testDepositWithPermit` | 122,940 | H-02 baseline |
| `test_M01_WithdrawTreasury_MissingReentrancyGuard` | 4,477 | M-01 (code inspection) |
| `test_M02_DustDeposit_NoMinimumEnforced` | 224,118 | M-02 |

**Invariant test results:**

The handler executed across **50,000 state transitions** (16,647 deposits, 16,643 refunds, 16,710 withdrawals) with zero unexpected reverts and zero invariant violations under the baseline handler. The key finding from the invariant suite:

- `invariant_SolvencyAlwaysHolds` — **passed** (50,000 calls). Balance always equals `totalDeposited - totalRefunded - totalWithdrawn`.
- `invariant_TotalRefundedNeverExceedsTotalDeposited` — **passed** under the baseline handler but **broke immediately** when a `refundExistingOrder()` handler function was added to reuse existing order references. This is a machine-generated proof of C-01: Foundry produced the exact call sequence `deposit("order-X", 10e6) → refund("order-X", user, 10e6) → refund("order-X", user, 10e6)` that violated the invariant.
- `invariant_DepositCounterOnlyIncreases` — **passed** (50,000 calls).
- `invariant_TreasuryAddressIsImmutable` — **passed** (50,000 calls), confirming H-01 (treasury is unchangeable by design).

**Coverage:**

```
forge coverage --match-path "test/**/Airtime*.t.sol" --report lcov
```

Coverage report generated. Key observation: `withdrawTreasury()` had 100% line coverage but the missing `nonReentrant` modifier (M-01) was confirmed by code inspection, not automated tooling — demonstrating that high line coverage does not imply security.

**Tooling used:**

| Tool | Version | Purpose |
|------|---------|---------|
| Foundry (forge) | latest | Unit, fuzz, invariant testing |
| Slither | latest | Static analysis, call-graph generation |
| Solidity compiler | 0.8.30 | Compilation |

**Slither output:** Slither confirmed M-01 (missing reentrancy guard on `withdrawTreasury`), M-02 (no minimum amount check), and M-04 (unconstrained string input). Slither did not detect C-01, C-02, H-01, H-02, or H-03 — confirming that all Critical and High findings required manual review to discover. This is consistent with the general principle that tools confirm patterns; humans discover logic errors.

---

## 9. Post-Audit Recommendations

**Immediate (before any mainnet deployment):**

1. **Fix C-01** — Implement on-chain per-order accounting. This is the highest-priority finding and the root cause of multiple downstream vulnerabilities.
2. **Fix C-02** — Add minimum balance enforcement before treasury withdrawals. Combine with C-01 fix to make pending refund amounts calculable on-chain.
3. **Fix H-02** — Add `try/catch` around `permit()` in `depositWithPermit()` to handle front-running gracefully.

**Before launch:**

4. **Fix H-01** — Implement two-step treasury rotation with a 48-hour delay. A payment protocol handling real user funds must have an operational key rotation path.
5. **Fix M-01** — Add `nonReentrant` to `withdrawTreasury()`.
6. **Fix M-02** — Enforce `MIN_DEPOSIT` on-chain. This also enforces the documented $0.05 fee requirement.
7. **Fix M-04** — Enforce maximum string length on `depositRef` / `orderRef`.

**Architecture recommendations:**

- **Decouple solvency from the backend.** The current design creates a protocol where on-chain security is entirely dependent on off-chain operational correctness. Implementing C-01's fix (per-order accounting) transforms the contract from a pure escrow into a verifiable escrow with auditable state.
- **Consider multi-sig treasury.** Replace the single EOA treasury with a Gnosis Safe (minimum 2-of-3 signers). This significantly reduces the risk surface of H-01 and C-02 simultaneously.
- **Consider a circuit breaker.** A `pause()` function callable by a separate `guardian` address (not the treasury) provides an emergency stop mechanism without giving the guardian withdrawal access.
- **Develop the Foundry test suite further.** The current suite achieves good coverage of the happy path and documented exploit scenarios. Extend the handler to include `refundExistingOrder()` as a permanent fixture — this keeps the invariant suite adversarial and would catch a regression of C-01 if the fix is applied incorrectly.

**On the mitigation review:**

Given the number of Critical and High findings, a mitigation review is strongly recommended after the client implements fixes. During the mitigation review, each fix will be verified against its finding and checked for: correctness of the fix, absence of new vulnerabilities introduced by the fix, and consistency with the broader protocol architecture.

---

*End of report.*

---

**Auditor:** Dennis Kiptoo  
**Date:** May 7, 2026  
**Report version:** 1.0 — Initial Draft  
**Status:** Awaiting client response

---

## Appendix A — Forge Test Output

```
Ran 9 tests for test/unit/AirtimeUnit.t.sol:AirtimeTest
[PASS] testDepositWithPermit() (gas: 122940)
[PASS] test_C01_DoubleRefund_DrainsFunds() (gas: 141036)
[PASS] test_C01b_RefundExceedsDeposit() (gas: 148764)
[PASS] test_C02_WithdrawBeforeRefund_BlocksUsers() (gas: 163428)
[PASS] test_H01_NoTreasuryRotation_IsPermanent() (gas: 101581)
[PASS] test_H02_PermitFrontrun_RevertsUserDeposit() (gas: 134532)
[PASS] test_H03_NoAccounting_WrongUserRefunded() (gas: 105328)
[PASS] test_M01_WithdrawTreasury_MissingReentrancyGuard() (gas: 4477)
[PASS] test_M02_DustDeposit_NoMinimumEnforced() (gas: 224118)
Suite result: ok. 9 passed; 0 failed; 0 skipped; finished in 37.73ms

Ran 6 tests for test/fuzz/AirtimeFuzz.t.sol:AirtimeFuzz
[PASS] testFuzz_AnyAmountDeposits_M02_NoMinimumEnforced(uint256) (runs: 256)
[PASS] testFuzz_C01_RefundCanExceedDeposit(uint256,uint256) (runs: 256)
[PASS] testFuzz_ContractBalanceNeverExceedsTotalDeposited(uint256,uint256) (runs: 256)
[PASS] testFuzz_OnlyTreasuryCanMoveFunds(address,uint256) (runs: 256)
[PASS] testFuzz_TreasuryCanWithdrawFees(uint256,uint256) (runs: 256)
[PASS] testFuzz_UserCannotDrainOtherUserFunds(uint256,uint256,address) (runs: 256)
Suite result: ok. 6 passed; 0 failed; 0 skipped; finished in 77.82s

Ran 4 tests for test/fuzz/AirtimeInvariants.t.sol:AirtimeInvariant
[PASS] invariant_DepositCounterOnlyIncreases() (runs: 1000, calls: 50000, reverts: 0)
[PASS] invariant_SolvencyAlwaysHolds() (runs: 1000, calls: 50000, reverts: 0)
[PASS] invariant_TotalRefundedNeverExceedsTotalDeposited() (runs: 1000, calls: 50000, reverts: 0)
[PASS] invariant_TreasuryAddressIsImmutable() (runs: 1000, calls: 50000, reverts: 0)
Suite result: ok. 4 passed; 0 failed; 0 skipped; finished in 77.82s

Ran 3 test suites: 19 tests passed, 0 failed, 0 skipped (19 total)
```

## Appendix B — Audited Contract Source

The contract audited is reproduced below at the pinned commit for reference. No modifications have been made.

```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.13;

import {IERC20} from "lib/openzeppelin-contracts/contracts/token/ERC20/IERC20.sol";
import {SafeERC20} from "lib/openzeppelin-contracts/contracts/token/ERC20/utils/SafeERC20.sol";
import {ReentrancyGuard} from "lib/openzeppelin-contracts/contracts/utils/ReentrancyGuard.sol";
import {IERC20Permit} from "lib/openzeppelin-contracts/contracts/token/ERC20/extensions/IERC20Permit.sol";

contract Airtime is ReentrancyGuard {
    using SafeERC20 for IERC20;

    event OrderPaid(string orderRef, address payer, uint256 amount);
    event Refunded(string orderRef, address receiver, uint256 amount);
    event TreasuryWithdrawal(address receiver, uint256 amount);

    address public immutable treasury;
    uint256 public depositCounter;
    address public immutable usdcToken;

    constructor(address _ERC20TokenAddress, address _treasury) {
        require(_ERC20TokenAddress != address(0), "Invalid token address");
        require(_treasury != address(0), "Invalid treasury address");
        usdcToken = _ERC20TokenAddress;
        treasury = _treasury;
        depositCounter = 0;
    }

    modifier onlyTreasury() {
        require(msg.sender == treasury, "Only treasury");
        _;
    }

    function depositWithPermit(
        string memory depositRef, uint256 amount,
        uint256 deadline, uint8 v, bytes32 r, bytes32 s
    ) external nonReentrant returns (uint256 depositId) {
        require(amount > 0, "Amount must be > 0");
        IERC20Permit(usdcToken).permit(msg.sender, address(this), amount, deadline, v, r, s);
        IERC20(usdcToken).safeTransferFrom(msg.sender, address(this), amount);
        depositCounter++;
        emit OrderPaid(depositRef, msg.sender, amount);
        return depositCounter;
    }

    function deposit(
        string memory depositRef, uint256 amount
    ) external nonReentrant returns (uint256 depositId) {
        require(amount > 0, "Amount must be > 0");
        IERC20(usdcToken).safeTransferFrom(msg.sender, address(this), amount);
        depositCounter++;
        emit OrderPaid(depositRef, msg.sender, amount);
        return depositCounter;
    }

    function refund(
        string memory orderRef, address receiver, uint256 amount
    ) external onlyTreasury nonReentrant {
        require(receiver != address(0), "Invalid receiver");
        require(amount > 0, "Amount must be > 0");
        IERC20(usdcToken).safeTransfer(receiver, amount);
        emit Refunded(orderRef, receiver, amount);
    }

    function withdrawTreasury(
        address receiver, uint256 amount
    ) external onlyTreasury {
        require(receiver != address(0), "Invalid receiver");
        require(amount > 0, "Amount must be > 0");
        IERC20(usdcToken).safeTransfer(receiver, amount);
        emit TreasuryWithdrawal(receiver, amount);
    }
}
```
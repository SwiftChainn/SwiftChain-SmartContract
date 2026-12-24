# Dispute Resolution Lifecycle Unit Tests

## 1. Overview

The dispute resolution contract contains unit tests covering dispute initialization, administrator authorization, dispute creation, evidence submission, and dispute resolution.

The tests are implemented using the Soroban SDK test utilities.

**Contract under test:**

`contracts/dispute_resolution_contract/lib.rs`

**Test implementation:**

`contracts/dispute_resolution_contract/test.rs`

The current test file contains 13 test functions marked with `#[test]`.

Although the related documentation issue specifies 14 unit tests, only 13 test functions were identified in the current source file.

This reference documents the existing tests without inventing an additional test or claiming that an unimplemented scenario has passed.

## 2. Test Environment

The test suite uses:

```rust
let env = Env::default();
env.mock_all_auths();
```

This creates a Soroban test environment and enables mocked authorization for the test operations.

### Mock Contracts

The test file defines:

- `MockDeliveryContract`
- `MockEscrowContract`

These contracts allow dispute operations to be tested without registering the complete production delivery and escrow implementations for every test.

### Test Setup

The shared helper is:

```rust
fn setup_test() -> (
    Env,
    Address,
    Address,
    Address,
    Address,
    Address,
    Address,
    DisputeResolutionContractClient<'static>,
)
```

It:

1. Creates the test environment.
2. Generates administrator, sender, recipient, and driver addresses.
3. Registers the mock delivery contract.
4. Registers the mock escrow contract.
5. Registers the dispute resolution contract.
6. Initializes the dispute contract with the mock contract addresses.
7. Configures a dispute time limit of 3,600 seconds.
8. Returns the environment, addresses, contract IDs, and dispute client.

## 3. Existing Unit Test Inventory

The following 13 test functions are present in `contracts/dispute_resolution_contract/test.rs`.

| No. | Test function | Scenario |
|---:|---|---|
| 1 | `test_init_and_setup` | Verifies dispute contract initialization and configuration. |
| 2 | `test_admin_whitelist_management` | Verifies adding and removing administrators. |
| 3 | `test_unauthorized_add_admin_fails` | Verifies unauthorized administrator additions fail. |
| 4 | `test_raise_dispute_active_delivery` | Verifies dispute creation for an active delivery. |
| 5 | `test_raise_dispute_delivered_within_time_limit` | Verifies dispute creation within the permitted time window. |
| 6 | `test_raise_dispute_delivered_exceeds_time_limit` | Verifies disputes outside the permitted time window are rejected. |
| 7 | `test_resolve_dispute_refund_sender_by_admin` | Verifies administrator-driven sender refund resolution. |
| 8 | `test_unauthorized_resolve_dispute_fails` | Verifies unauthorized refund resolution fails. |
| 9 | `test_add_evidence_hash_success` | Verifies sender and recipient can submit evidence hashes. |
| 10 | `test_add_evidence_unauthorized_fails` | Verifies unauthorized evidence submission fails. |
| 11 | `test_integration_resolve_dispute_split_funds` | Verifies real-contract split settlement and token distribution. |
| 12 | `test_resolve_dispute_pay_driver_by_admin` | Verifies administrator-driven driver payout resolution. |
| 13 | `test_unauthorized_resolve_pay_driver_fails` | Verifies unauthorized driver payout resolution fails. |

## 4. Individual Test Scenarios

### 4.1 test_init_and_setup

**Purpose:** Verify the dispute contract's initial configuration.

The test checks:

- Delivery contract address.
- Escrow contract address.
- Dispute time limit.
- Administrator authorization.

Expected time limit:

```rust
3600
```

The test also confirms that the configured administrator is recognized.

### 4.2 test_admin_whitelist_management

**Purpose:** Verify administrator management.

The test performs:

1. Generate a new administrator address.
2. Verify the address is not initially an administrator.
3. Add the address through `add_admin`.
4. Verify the new administrator is authorized.
5. Remove the original administrator through `remove_admin`.
6. Verify the original administrator is no longer authorized.

### 4.3 test_unauthorized_add_admin_fails

**Purpose:** Verify access control on administrator management.

An unauthorized address attempts to invoke:

```rust
add_admin
```

The operation is expected to fail with:

```rust
SwiftChainError::Unauthorized
```

### 4.4 test_raise_dispute_active_delivery

**Purpose:** Verify dispute creation for an active delivery.

The test:

1. Creates an active delivery.
2. Creates a locked escrow.
3. Initiates a dispute as the sender.
4. Verifies that the delivery status becomes `Disputed`.
5. Verifies that escrow status becomes `Paused`.
6. Retrieves the dispute record.
7. Confirms the initial dispute status is `Open`.
8. Confirms the sender is recorded as the initiator.
9. Confirms the evidence collection is initially empty.

### 4.5 test_raise_dispute_delivered_within_time_limit

**Purpose:** Verify the dispute time-window restriction.

The test creates a delivered record and advances the ledger timestamp by 1,800 seconds.

Since the configured dispute time limit is 3,600 seconds, the dispute is accepted.

The test confirms:

```rust
DisputeStatus::Open
```

It also verifies that the recipient is recorded as the dispute initiator.

### 4.6 test_raise_dispute_delivered_exceeds_time_limit

**Purpose:** Verify that disputes cannot be raised after the configured time window.

The test advances the ledger timestamp by 3,601 seconds.

The dispute operation is expected to fail with:

```rust
SwiftChainError::InvalidState
```

### 4.7 test_resolve_dispute_refund_sender_by_admin

**Purpose:** Verify sender refund resolution.

The test:

1. Creates a delivery with an assigned driver.
2. Creates a paused escrow.
3. Raises a dispute.
4. Resolves the dispute using the administrator.
5. Retrieves the dispute record.
6. Verifies that the dispute status is `ResolvedRefund`.
7. Verifies that the mock escrow status is `Refunded`.

The test exercises the refund resolution path through mock contracts.

### 4.8 test_unauthorized_resolve_dispute_fails

**Purpose:** Verify that only an administrator can execute sender refund resolution.

An unauthorized sender attempts:

```rust
resolve_dispute_refund_sender
```

The operation is expected to fail with:

```rust
SwiftChainError::Unauthorized
```

### 4.9 test_add_evidence_hash_success

**Purpose:** Verify evidence submission by authorized delivery participants.

The test:

1. Creates an active delivery.
2. Raises a dispute.
3. Generates two 32-byte evidence hashes.
4. Submits the first hash as the sender.
5. Submits the second hash as the recipient.
6. Retrieves the dispute record.
7. Verifies that both hashes are stored in the correct order.

The test checks:

```rust
assert_eq!(case.evidence_hashes.len(), 2);
```

It also verifies both stored hash values.

### 4.10 test_add_evidence_unauthorized_fails

**Purpose:** Verify evidence submission authorization.

An unrelated address attempts to submit an evidence hash.

The contract should reject the operation with:

```rust
SwiftChainError::Unauthorized
```

### 4.11 test_integration_resolve_dispute_split_funds

**Purpose:** Verify cross-contract dispute resolution and actual token distribution.

Unlike the mock-based unit tests, this test registers real delivery, escrow, and dispute contract implementations.

The test:

1. Initializes the contracts.
2. Registers a Stellar asset contract.
3. Funds the sender.
4. Creates a delivery.
5. Creates an escrow.
6. Assigns the driver.
7. Raises a dispute.
8. Verifies that escrow is paused.
9. Resolves the dispute with a 60% sender share.
10. Verifies the dispute status is `Split`.
11. Checks the sender and driver token balances.

Expected balances:

| Account | Expected balance |
|---|---:|
| Sender | 600 |
| Driver | 400 |

The test validates the integration between the delivery, dispute, and escrow contracts.

### 4.12 test_resolve_dispute_pay_driver_by_admin

**Purpose:** Verify administrator-driven driver payout resolution.

The test:

1. Creates a delivery.
2. Creates a paused escrow.
3. Raises a dispute.
4. Resolves the dispute through `resolve_dispute_pay_driver`.
5. Retrieves the dispute record.
6. Verifies the status is `ResolvedPayout`.
7. Verifies the mock escrow status is `Released`.

### 4.13 test_unauthorized_resolve_pay_driver_fails

**Purpose:** Verify access control for driver payout resolution.

An unauthorized sender attempts to resolve the dispute in favor of the driver.

The operation should fail with:

```rust
SwiftChainError::Unauthorized
```

## 5. Dispute Lifecycle Coverage Matrix

The following matrix summarizes the scenarios covered by the existing tests.

| Lifecycle stage | Scenario | Existing test coverage |
|---|---|---|
| Initialization | Contract configuration | Test 1 |
| Administration | Add and remove administrators | Test 2 |
| Administration | Unauthorized administrator management | Test 3 |
| Dispute creation | Active delivery | Test 4 |
| Dispute creation | Delivered within time limit | Test 5 |
| Dispute creation | Delivered outside time limit | Test 6 |
| Refund resolution | Authorized administrator | Test 7 |
| Refund resolution | Unauthorized caller | Test 8 |
| Evidence submission | Sender and recipient | Test 9 |
| Evidence submission | Unauthorized caller | Test 10 |
| Split settlement | Cross-contract token distribution | Test 11 |
| Driver payout | Authorized administrator | Test 12 |
| Driver payout | Unauthorized caller | Test 13 |

## 6. Evidence Submission Coverage

Evidence submission is only permitted while a dispute remains open.

The contract checks:

```rust
if dispute.status != DisputeStatus::Open {
    panic_with_error!(
        &env,
        SwiftChainError::InvalidState
    );
}
```

It also verifies that the caller is the sender or recipient of the delivery.

Evidence hashes are appended to:

```rust
dispute.evidence_hashes
```

The test suite currently covers:

- Successful sender evidence submission.
- Successful recipient evidence submission.
- Multiple evidence hashes.
- Unauthorized evidence submission.

### Additional Recommended Evidence Test

A further useful test would verify that evidence cannot be submitted after a dispute has been resolved.

This scenario is not represented by a dedicated test function in the current test file.

## 7. Escrow Freeze Coverage

The dispute creation process interacts with the escrow contract through:

```rust
freeze_funds
```

The dispute contract invokes the escrow function after validating the delivery and caller.

The existing active-delivery test verifies that the mock escrow transitions from:

```rust
EscrowStatus::Locked
```

to:

```rust
EscrowStatus::Paused
```

The split integration test additionally verifies that the real escrow contract enters the paused state before settlement.

## 8. Resolution and Settlement Coverage

The dispute contract supports three resolution outcomes:

| Resolution function | Dispute outcome | Escrow outcome |
|---|---|---|
| `resolve_dispute_refund_sender` | `ResolvedRefund` | `Refunded` |
| `resolve_dispute_pay_driver` | `ResolvedPayout` | `Released` |
| `resolve_dispute_split_funds` | `Split` | Settlement transfers funds to both parties; escrow record becomes `Refunded`. |

The existing tests cover all three resolution paths.

However, only the split scenario currently uses real delivery and escrow contract implementations in the dispute test file.

## 9. Recommended Missing Test Coverage

The following cases are useful additions to strengthen the existing test suite.

They are recommendations and are not included in the current count of 13 existing tests.

| Recommended test | Expected behavior |
|---|---|
| Evidence submission after resolution | Reject with `SwiftChainError::InvalidState`. |
| Duplicate dispute creation | Reject an existing dispute for the same delivery. |
| Missing dispute lookup | Return the expected `DeliveryNotFound` contract error. |
| Split settlement with invalid basis points | Reject invalid split percentages through the escrow contract. |
| Missing driver during refund resolution | Reject with `SwiftChainError::ProviderNotFound`. |
| Reputation contract failure | Abort the resolution transaction without partial committed state changes. |

The issue's requested count of 14 should be reconciled with the current source before claiming that 14 unit tests exist.

## 10. Running the Test Suite

The repository's documented local command is:

```bash
cargo test -p dispute_resolution_contract
```

To execute a specific test:

```bash
cargo test -p dispute_resolution_contract test_init_and_setup -- --nocapture
```

To run the real-contract split integration test:

```bash
cargo test -p dispute_resolution_contract test_integration_resolve_dispute_split_funds -- --nocapture
```

To run the complete workspace test suite:

```bash
cargo test
```

## 11. CI Considerations

The repository uses:

```text
.github/workflows/ci.yml
```

The workflow currently builds the contracts for the:

```text
wasm32-unknown-unknown
```

target.

The formatting, Clippy, and Rust test steps are currently commented out in the workflow.

The repository's `TESTING.md` documents an upstream Soroban dependency incompatibility affecting test compilation.

Consequently:

- Documentation changes do not require Rust dependency modifications.
- No test implementation should be changed merely to satisfy a documentation issue.
- A successful WASM build should not be reported as a successful test-suite execution.
- Existing CI configuration should remain unchanged by this documentation contribution.

## 12. Source References

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/dispute_resolution_contract/test.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/identity_reputation_contract/lib.rs`
- `docs/architecture/smart-contract-architecture.md`
- `TESTING.md`
- `.github/workflows/ci.yml`


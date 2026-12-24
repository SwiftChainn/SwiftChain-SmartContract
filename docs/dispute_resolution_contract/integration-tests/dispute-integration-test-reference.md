# Dispute Resolution Cross-Contract Integration Tests

## 1. Overview

The dispute resolution contract interacts with other SwiftChain smart contracts to manage delivery disputes and escrow settlement.

These interactions involve:

- `dispute_resolution_contract`
- `delivery_contract`
- `escrow_contract`
- `identity_reputation_contract`

The integration tests verify that dispute operations interact correctly with delivery and escrow state, and that the selected resolution path produces the expected settlement outcome.

**Primary test implementation:**

`contracts/dispute_resolution_contract/test.rs`

**Related contract implementations:**

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/identity_reputation_contract/lib.rs`

## 2. Cross-Contract Architecture

The dispute contract coordinates delivery and escrow operations.

### Contract Interaction Flow

```text
                Delivery Contract
                       |
                       |
                       v
              Dispute Resolution
                       |
              +--------+--------+
              |        |        |
              v        v        v
           Refund   Payout    Split
              |        |        |
              +--------+--------+
                       |
                       v
                 Escrow Contract
                       |
              +--------+--------+
              |        |        |
              v        v        v
            Sender   Driver   Both Parties
```

The identity and reputation contract provides an additional integration point for driver reputation penalties during sender refund resolution.

## 3. Existing Integration Test Coverage

The dispute contract test file contains a real-contract integration test:

```rust
test_integration_resolve_dispute_split_funds
```

This test registers actual delivery, escrow, and dispute contract implementations in the same Soroban test environment.

It validates the complete dispute-to-split-settlement flow.

### Existing Real-Contract Integration Test

| Test | Contracts involved | Scenario |
|---|---|---|
| `test_integration_resolve_dispute_split_funds` | Delivery, Dispute Resolution, Escrow | Raises a dispute, freezes escrow funds, resolves the dispute through split settlement, and verifies token balances. |

### Important Coverage Distinction

The following tests also exercise dispute resolution, but use mock delivery and escrow contracts:

- `test_resolve_dispute_refund_sender_by_admin`
- `test_resolve_dispute_pay_driver_by_admin`

These tests validate the dispute contract's interaction with mocked escrow behavior.

They should not be described as real-contract refund or payout integration tests.

The existing real-contract integration test also does not register the identity and reputation contract.

## 4. Multi-Contract Test Environment Setup

The existing split integration test follows this setup pattern.

### Step 1: Initialize the Soroban Environment

```rust
let env = Env::default();
env.mock_all_auths();
```

The test environment provides isolated contract execution and mocked authorization.

### Step 2: Generate Test Addresses

```rust
let admin = Address::generate(&env);
let sender = Address::generate(&env);
let recipient = Address::generate(&env);
let driver = Address::generate(&env);
```

These addresses represent the administrator and the participants in the delivery transaction.

### Step 3: Register Contract Instances

```rust
let delivery_contract_id =
    env.register(delivery_contract::DeliveryContract, ());

let escrow_contract_id =
    env.register(escrow_contract::EscrowContract, ());

let dispute_resolution_id =
    env.register(DisputeResolutionContract, ());
```

Each contract is registered in the same test environment.

### Step 4: Create Contract Clients

```rust
let delivery_client =
    delivery_contract::DeliveryContractClient::new(
        &env,
        &delivery_contract_id
    );

let escrow_client =
    escrow_contract::EscrowContractClient::new(
        &env,
        &escrow_contract_id
    );

let dispute_client =
    DisputeResolutionContractClient::new(
        &env,
        &dispute_resolution_id
    );
```

The clients provide access to the public contract functions during the test.

### Step 5: Register a Test Token

```rust
let token = env
    .register_stellar_asset_contract_v2(admin.clone())
    .address();
```

The Stellar asset contract provides the token used for escrow funding and settlement.

### Step 6: Initialize the Contracts

```rust
escrow_client.init(
    &admin,
    &token,
    &0
);

delivery_client.init(
    &admin,
    &escrow_contract_id
);

dispute_client.init(
    &admin,
    &delivery_contract_id,
    &escrow_contract_id,
    &3600
);
```

The initialization establishes the relationships required for cross-contract operations.

### Step 7: Fund the Sender

```rust
StellarAssetClient::new(&env, &token)
    .mint(&sender, &1000);
```

The sender receives the test token balance required to create the escrow.

## 5. Existing Split Settlement Scenario

The current real-contract integration test validates a 60/40 settlement.

### Scenario

1. Initialize the contracts.
2. Mint tokens to the sender.
3. Create a delivery.
4. Create an escrow for the delivery.
5. Assign a driver.
6. Raise a dispute.
7. Confirm that the escrow enters the `Paused` state.
8. Resolve the dispute using a 60% sender share.
9. Confirm the dispute status is `Split`.
10. Verify the sender and driver token balances.

### Dispute Execution

The test initiates the dispute:

```rust
dispute_client.raise_dispute(
    &sender,
    &delivery_id_val
);
```

The escrow is then retrieved:

```rust
let escrow = escrow_client.get_escrow(
    &u64::from(delivery_id_val)
);

assert_eq!(
    escrow.status,
    shared_types::EscrowStatus::Paused
);
```

### Split Resolution

The administrator resolves the dispute:

```rust
dispute_client.resolve_dispute_split_funds(
    &admin,
    &delivery_id_val,
    &6000
);
```

The `6000` value represents 6,000 basis points, equivalent to 60%.

The escrow contract calculates:

```rust
let sender_amount =
    record.amount.saturating_mul(sender_share_bps as i128)
        / 10000;

let driver_amount =
    record.amount.saturating_sub(sender_amount);
```

For an escrow amount of 1,000 tokens:

| Recipient | Share | Amount |
|---|---:|---:|
| Sender | 60% | 600 |
| Driver | 40% | 400 |
| Total | 100% | 1,000 |

### Expected Assertions

```rust
let case = dispute_client.get_dispute(
    &delivery_id_val
);

assert_eq!(
    case.status,
    DisputeStatus::Split
);

let sender_balance =
    TokenClient::new(&env, &token).balance(&sender);

let driver_balance =
    TokenClient::new(&env, &token).balance(&driver);

assert_eq!(sender_balance, 600);
assert_eq!(driver_balance, 400);
```

These assertions verify both the dispute outcome and the actual token distribution.

## 6. Refund Resolution Reference

The refund resolution function is:

```rust
resolve_dispute_refund_sender
```

Its implementation coordinates the dispute contract, delivery contract, identity and reputation contract when configured, and escrow contract.

### Expected Resolution Flow

```text
Administrator
      |
      v
Resolve Sender Refund
      |
      v
Validate Open Dispute
      |
      v
Retrieve Delivery and Driver
      |
      v
Apply Reputation Penalty
      |
      v
Call Escrow resolve_dispute
      |
      v
Refund Sender
      |
      v
ResolvedRefund
```

The escrow contract implements:

```rust
pub fn resolve_dispute(
    env: Env,
    caller: Address,
    delivery_id: u64,
    release_to_driver: bool,
)
```

For the refund path, the dispute contract supplies:

```rust
release_to_driver = false
```

The escrow contract transfers the escrowed amount back to the sender and updates the escrow status to `Refunded`.

### Current Test Coverage

The existing mock-based test is:

```rust
test_resolve_dispute_refund_sender_by_admin
```

It checks:

- Dispute creation.
- Administrator resolution.
- Dispute status transition to `ResolvedRefund`.
- Mock escrow status transition to `Refunded`.

It does not verify actual token transfers through the real escrow contract.

## 7. Driver Payout Resolution Reference

The payout resolution function is:

```rust
resolve_dispute_pay_driver
```

The function allows an authorized administrator to resolve an open dispute in favor of the driver.

### Expected Resolution Flow

```text
Administrator
      |
      v
Resolve Driver Payout
      |
      v
Validate Open Dispute
      |
      v
Update Dispute Status
      |
      v
Call Escrow resolve_dispute
      |
      v
Release Funds to Driver
      |
      v
ResolvedPayout
```

The dispute contract invokes:

```rust
resolve_dispute(
    caller,
    delivery_id,
    true
)
```

The escrow contract transfers the driver's payout and applies the configured platform fee where applicable.

### Current Test Coverage

The existing mock-based test is:

```rust
test_resolve_dispute_pay_driver_by_admin
```

It verifies:

- Dispute creation.
- Administrator authorization.
- Dispute status transition to `ResolvedPayout`.
- Mock escrow status transition to `Released`.

It does not verify actual token transfers through the real escrow contract.

## 8. Split Settlement Validation

The escrow contract accepts:

```rust
sender_share_bps: u32
```

The valid range is:

```text
0 to 10000
```

Values greater than 10,000 are rejected with:

```rust
EscrowError::InvalidFee
```

The escrow contract also verifies that:

- The escrow exists.
- The escrow is currently paused.
- The contract holds sufficient funds.
- The administrator is authorized.

The actual token transfers are performed by the escrow contract.

## 9. Recommended Additional Integration Coverage

The existing integration test provides a real-contract split settlement reference.

The following scenarios are useful additions to the test suite, but should not be treated as existing passing tests.

| Recommended scenario | Expected verification |
|---|---|
| Real-contract sender refund | Sender receives the escrowed tokens and escrow becomes `Refunded`. |
| Real-contract driver payout | Driver receives the payout and escrow becomes `Released`. |
| Split with zero sender share | Driver receives the entire escrow amount. |
| Split with full sender share | Sender receives the entire escrow amount. |
| Invalid split percentage | Escrow rejects a value greater than 10,000 basis points. |
| Insufficient escrow balance | Settlement fails without committing partial state changes. |
| Reputation integration | Driver reputation decreases when a configured identity contract is invoked during refund resolution. |

These are coverage recommendations, not claims about the current test implementation.

## 10. Running the Integration Test

The test is located in:

```text
contracts/dispute_resolution_contract/test.rs
```

The repository's documented local test command is:

```bash
cargo test -p dispute_resolution_contract
```

To run the specific integration test:

```bash
cargo test -p dispute_resolution_contract test_integration_resolve_dispute_split_funds -- --nocapture
```

Note that the repository's `TESTING.md` documents an upstream Soroban dependency incompatibility affecting test compilation.

The current CI workflow builds WASM contracts but has the test step commented out.

A successful WASM build should not be interpreted as proof that the integration tests have executed successfully.

## 11. Source References

- `contracts/dispute_resolution_contract/test.rs`
- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/identity_reputation_contract/lib.rs`
- `docs/architecture/smart-contract-architecture.md`
- `TESTING.md`
- `.github/workflows/ci.yml`



# Dispute Creation and Caller Eligibility

## Overview

The `raise_dispute` function in the dispute resolution contract creates a persistent dispute case for an eligible delivery.

It verifies the caller, checks the delivery state and applicable dispute time limit, coordinates the delivery and escrow contracts, and stores a new `DisputeCase` with an initial `Open` status.

The function is implemented in:

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/shared_types/lib.rs`

## 1. Function signature

```rust
pub fn raise_dispute(
    env: Env,
    caller: Address,
    delivery_id: DeliveryId,
)
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban contract execution environment. |
| `caller` | `Address` | Account initiating the dispute. |
| `delivery_id` | `DeliveryId` | Identifier of the delivery being disputed. |

The function does not accept a reason-code parameter.

## 2. Caller authorization

The first authorization requirement is:

```rust
caller.require_auth();
```

This ensures that the caller authorizes the transaction.

The dispute contract retrieves the delivery record from the configured delivery contract:

```rust
let delivery: shared_types::DeliveryRecord = env.invoke_contract(
    &delivery_contract_addr,
    &Symbol::new(&env, "get_delivery"),
    soroban_sdk::vec![&env, delivery_id.into_val(&env)],
);
```

The caller must match one of the two addresses stored in the delivery record:

```rust
if caller != delivery.sender && caller != delivery.recipient {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}
```

### Authorized callers

- The original delivery sender.
- The intended delivery recipient.

### Unauthorized callers

- The assigned driver, unless also the sender or recipient.
- An unrelated external account.
- Any address that does not match the delivery's sender or recipient.

The dispute administrator role does not provide an additional caller bypass for this function.

## 3. Delivery state validation

The contract evaluates the current delivery status.

### 3.1 Active and InTransit deliveries

For these states:

```rust
DeliveryStatus::Active | DeliveryStatus::InTransit
```

The dispute contract invokes the delivery contract's `raise_dispute` function:

```rust
let _: () = env.invoke_contract(
    &delivery_contract_addr,
    &Symbol::new(&env, "raise_dispute"),
    soroban_sdk::vec![
        &env,
        caller.into_val(&env),
        delivery_id.into_val(&env),
    ],
);
```

The delivery contract validates the transition, coordinates the escrow dispute operation, and records the disputed delivery state.

### 3.2 Delivered deliveries

A delivered delivery can be disputed only within the configured dispute time limit.

The contract reads:

- `delivery.delivered_at`
- `env.ledger().timestamp()`
- `DisputeTimeLimit`

The relevant condition is:

```rust
if current_time > delivered_at + dispute_limit {
    panic_with_error!(&env, SwiftChainError::InvalidState);
}
```

Therefore, a dispute is rejected when the current ledger timestamp exceeds the permitted dispute window.

If `delivered_at` is absent, the implementation uses `0` as its fallback value.

### 3.3 Other delivery states

Delivery states outside the supported cases are rejected with:

```rust
SwiftChainError::InvalidState
```

## 4. Escrow integration

After the delivery-state checks, the dispute contract invokes:

```rust
freeze_funds(delivery_id)
```

on the configured escrow contract.

The call is performed through Soroban cross-contract invocation:

```rust
let _: () = env.invoke_contract(
    &escrow_addr,
    &Symbol::new(&env, "freeze_funds"),
    soroban_sdk::vec![
        &env,
        u64::from(delivery_id).into_val(&env),
    ],
);
```

The escrow contract's `freeze_funds` implementation changes an escrow from `Locked` to `Paused`.

The exact behavior and the distinction between `raise_dispute` and `freeze_funds` are documented in:

`docs/dispute_resolution_contract/escrow-freeze/dispute-escrow-freeze-integration.md`

## 5. DisputeCase creation defaults

Once the preceding operations succeed, the dispute contract checks whether a dispute record already exists:

```rust
let dispute_key = DataKey::Dispute(delivery_id);

if env.storage().persistent().has(&dispute_key) {
    panic_with_error!(&env, SwiftChainError::DuplicateDelivery);
}
```

A new dispute is initialized as follows:

```rust
let dispute = DisputeCase {
    delivery_id,
    status: DisputeStatus::Open,
    raised_at: env.ledger().timestamp(),
    raised_by: caller.clone(),
    evidence_hashes: Vec::new(&env),
};
```

### DisputeCase fields

| Field | Default or value | Description |
|---|---|---|
| `delivery_id` | Supplied delivery ID | Identifies the disputed delivery. |
| `status` | `DisputeStatus::Open` | Marks the dispute as awaiting resolution. |
| `raised_at` | Current ledger timestamp | Records when the dispute was raised. |
| `raised_by` | Authenticated caller | Identifies the sender or recipient who initiated the dispute. |
| `evidence_hashes` | Empty `Vec<BytesN<32>>` | Holds evidence hashes submitted after creation. |

The contract does not initially store evidence files or evidence hashes.

## 6. Persistent storage and TTL

The dispute is stored using:

```rust
env.storage().persistent().set(&dispute_key, &dispute);
```

The contract then extends the storage TTL:

```rust
env.storage().persistent().extend_ttl(
    &dispute_key,
    518400,
    518400,
);
```

This keeps the dispute record available in persistent contract storage while maintaining its configured ledger-based TTL extension behavior.

## 7. Reason-code handling

The current implementation of `raise_dispute` does not contain:

- A reason-code argument.
- A dispute-reason enum.
- A reason-code validation function.
- A reason-code field in `DisputeCase`.
- A separate reason-code storage key.

Consequently, the current on-chain dispute creation process does not classify disputes by reason.

If an application requires a reason such as damaged goods, missing delivery, or incorrect delivery, that information must be handled separately by the application layer until an explicit contract-level reason-code feature is introduced.

Clients must not assume that a reason code is persisted or validated by this function.

## 8. Dispute creation event

After successfully storing the dispute, the contract publishes:

```rust
env.events().publish(
    (Symbol::new(&env, "dispute_raised"), delivery_id),
    (caller, delivery_id),
);
```

The event provides:

| Component | Value |
|---|---|
| Event topic | `dispute_raised` |
| Delivery identifier | `delivery_id` |
| Event data | `(caller, delivery_id)` |

Off-chain applications and indexers can use this event to identify newly created disputes.

## 9. Failure conditions

| Condition | Expected error or behavior |
|---|---|
| Caller does not authorize the transaction | Authorization failure |
| Caller is neither sender nor recipient | `SwiftChainError::Unauthorized` |
| Delivery cannot be retrieved | Propagated delivery contract failure |
| Delivered dispute exceeds the time limit | `SwiftChainError::InvalidState` |
| Delivery has an unsupported status | `SwiftChainError::InvalidState` |
| Dispute already exists | `SwiftChainError::DuplicateDelivery` |
| Configured contract invocation fails | Propagated contract failure and transaction rollback |

Because Soroban contract invocations execute within the transaction, a propagated failure prevents the transaction's state changes from being committed.

## 10. Source references

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/shared_types/lib.rs`
- `contracts/dispute_resolution_contract/test.rs`
- `docs/architecture/smart-contract-architecture.md`

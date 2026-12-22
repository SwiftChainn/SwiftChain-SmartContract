
# Dispute Time Limits and Enforcement

## Overview

The SwiftChain dispute resolution contract implements a configurable time limit for raising disputes against completed deliveries.

The time limit determines how long a sender or recipient can initiate a dispute after a delivery has been marked as delivered.

The configuration is supplied during contract initialization and stored in Soroban instance storage.

The primary implementation is located in:

`contracts/dispute_resolution_contract/lib.rs`

The delivery lifecycle and state-transition rules are implemented in:

`contracts/delivery_contract/lib.rs`

## 1. Dispute Time-Limit Configuration

The dispute resolution contract defines a storage key for its time-limit configuration:

```rust
#[contracttype]
#[derive(Clone)]
pub enum DataKey {
    Admin(Address),
    DeliveryContract,
    EscrowContract,
    IdentityReputationContract,
    DisputeTimeLimit,
    Dispute(DeliveryId),
}
```

The `DisputeTimeLimit` key stores the configured dispute duration.

### Initialization

The contract receives the dispute time limit through its initialization function:

```rust
pub fn init(
    env: Env,
    admin: Address,
    delivery_contract: Address,
    escrow_contract: Address,
    dispute_time_limit: u64,
)
```

The value is stored as follows:

```rust
env.storage()
    .instance()
    .set(
        &DataKey::DisputeTimeLimit,
        &dispute_time_limit,
    );
```

### Configuration characteristics

| Property | Implementation |
|---|---|
| Storage key | `DataKey::DisputeTimeLimit` |
| Data type | `u64` |
| Storage location | Instance storage |
| Configuration source | Contract initialization argument |
| Time unit | Seconds |
| Runtime update function | Not currently implemented |

The current implementation does not define a hardcoded dispute-duration constant.

Instead, the deployment or initialization process supplies the configured duration.

The time limit is therefore configurable at initialization rather than being fixed in the contract source code.

## 2. Retrieving the Dispute Time Limit

The dispute contract exposes a read-only getter:

```rust
pub fn get_dispute_time_limit(env: Env) -> u64 {
    env.storage()
        .instance()
        .get(&DataKey::DisputeTimeLimit)
        .unwrap_or(0)
}
```

The function retrieves the configured value from instance storage.

### Return behavior

| Storage condition | Return value |
|---|---|
| Time limit is configured | Stored `u64` value |
| Time limit is not present | `0` |

The getter does not require administrator authorization because it only reads contract configuration.

### Example

If the contract is initialized with:

```rust
dispute_time_limit = 3600
```

The getter returns:

```text
3600 seconds
```

This represents a one-hour dispute window for delivered deliveries.

A zero value means that the delivered-dispute time window has no additional waiting period under the current comparison logic.

## 3. Time Source

The dispute resolution contract obtains its current time from the Soroban ledger:

```rust
let current_time = env.ledger().timestamp();
```

The delivery record provides the delivery completion timestamp:

```rust
let delivered_at = delivery.delivered_at.unwrap_or(0);
```

Both values are represented in seconds.

The comparison is performed using the ledger timestamp rather than an application server's local clock.

This ensures that the time-limit decision is evaluated using the blockchain execution environment.

## 4. Enforcement When Raising a Dispute

The `raise_dispute` function is responsible for validating whether a sender or recipient can initiate a dispute.

### Function signature

```rust
pub fn raise_dispute(
    env: Env,
    caller: Address,
    delivery_id: DeliveryId,
)
```

The function first requires caller authorization:

```rust
caller.require_auth();
```

It retrieves the delivery record through the configured delivery contract:

```rust
let delivery_contract_addr =
    Self::get_delivery_contract(env.clone());

let delivery: shared_types::DeliveryRecord = env.invoke_contract(
    &delivery_contract_addr,
    &Symbol::new(&env, "get_delivery"),
    soroban_sdk::vec![
        &env,
        delivery_id.into_val(&env),
    ],
);
```

The caller must be the original sender or intended recipient:

```rust
if caller != delivery.sender && caller != delivery.recipient {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}
```

The contract then validates the delivery status.

## 5. Enforcement for Delivered Deliveries

For deliveries with:

```rust
DeliveryStatus::Delivered
```

the dispute contract retrieves the delivery completion timestamp:

```rust
let delivered_at = delivery.delivered_at.unwrap_or(0);
```

It retrieves the current ledger timestamp:

```rust
let current_time = env.ledger().timestamp();
```

It then obtains the configured dispute time limit:

```rust
let dispute_limit =
    Self::get_dispute_time_limit(env.clone());
```

The enforcement condition is:

```rust
if current_time > delivered_at + dispute_limit {
    panic_with_error!(&env, SwiftChainError::InvalidState);
}
```

### Time-limit formula

```text
Dispute Deadline = Delivery Completion Time + Dispute Time Limit
```

A dispute is rejected when:

```text
Current Ledger Time > Dispute Deadline
```

A dispute is permitted by this time comparison when the current ledger timestamp is equal to or earlier than the deadline, subject to the other authorization and state requirements.

### Example

Assume:

```text
Delivery Completion Time:  1,000,000
Dispute Time Limit:            3,600
```

The calculated deadline is:

```text
1,000,000 + 3,600 = 1,003,600
```

The resulting behavior is:

| Current timestamp | Result |
|---|---|
| 1,003,000 | Within dispute window |
| 1,003,599 | Within dispute window |
| 1,003,600 | Within dispute window |
| 1,003,601 | Rejected |

The comparison uses `>` rather than `>=`.

Consequently, a dispute submitted at the exact deadline is not rejected by the time-limit condition.

## 6. Enforcement for Active and In-Transit Deliveries

The implementation also supports disputes raised while deliveries are still in progress.

The relevant states are:

```rust
DeliveryStatus::Active
DeliveryStatus::InTransit
```

The implementation handles these states separately:

```rust
DeliveryStatus::Active | DeliveryStatus::InTransit => {
    let _: () = env.invoke_contract(
        &delivery_contract_addr,
        &Symbol::new(&env, "raise_dispute"),
        soroban_sdk::vec![
            &env,
            caller.into_val(&env),
            delivery_id.into_val(&env),
        ],
    );
}
```

For these states, the delivered-dispute time comparison is not applied.

Instead, the dispute contract invokes the delivery contract's `raise_dispute` function.

The delivery contract validates the permitted transition to `Disputed`, invokes the escrow dispute operation, and updates the delivery status.

The dispute resolution contract subsequently invokes `freeze_funds` on the escrow contract.

The escrow freeze operation is conditional: it only changes an escrow that is still `Locked`. If the delivery contract's earlier dispute invocation has already paused the escrow, the subsequent freeze call does not change it again.

## 7. Unsupported Delivery States

The dispute contract rejects delivery statuses that are not explicitly handled by its `raise_dispute` match statement.

These include:

- `Pending`
- `Disputed`
- `Cancelled`

The rejection is performed through:

```rust
_ => {
    panic_with_error!(&env, SwiftChainError::InvalidState);
}
```

The delivered-dispute time limit does not override the delivery state machine.

A delivery must first satisfy the relevant state and authorization requirements.

## 8. Delivery State-Transition Rules

The delivery contract defines the following transitions:

| Current state | Permitted transition to Disputed |
|---|---|
| `Pending` | Not permitted |
| `Active` | Permitted |
| `InTransit` | Permitted |
| `Delivered` | Not permitted through the delivery contract's transition function |
| `Disputed` | Not permitted |
| `Cancelled` | Not permitted |

An important distinction exists between disputes raised during delivery and disputes raised after delivery.

For Active and InTransit deliveries, the dispute resolution contract invokes the delivery contract's `raise_dispute` operation.

For Delivered deliveries, the dispute resolution contract performs the time check and proceeds with escrow freezing without invoking the delivery contract's dispute transition.

Therefore, the current implementation does not automatically change a delivered delivery's status to `Disputed` through this post-delivery dispute path.

## 9. Escrow Freezing After a Valid Dispute

Once the dispute checks succeed, the dispute contract retrieves the configured escrow contract:

```rust
let escrow_addr =
    Self::get_escrow_contract(env.clone());
```

It invokes:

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

The escrow contract's `freeze_funds` implementation loads the escrow record.

When the escrow is still `Locked`, it updates the status:

```rust
if record.status == EscrowStatus::Locked {
    record.status = EscrowStatus::Paused;
    record.disputed_at = Some(env.ledger().timestamp());
    save_escrow(&env, delivery_id, &record);
}
```

The paused state prevents the normal release path, which requires a `Locked` escrow, from proceeding.

This ensures that disputed funds remain subject to the appropriate administrative resolution path.

## 10. Dispute Record Creation

After the relevant authorization, state, and time checks succeed, the dispute contract checks whether a dispute already exists.

```rust
let dispute_key = DataKey::Dispute(delivery_id);

if env.storage().persistent().has(&dispute_key) {
    panic_with_error!(&env, SwiftChainError::DuplicateDelivery);
}
```

It then creates the dispute record:

```rust
let dispute = DisputeCase {
    delivery_id,
    status: DisputeStatus::Open,
    raised_at: env.ledger().timestamp(),
    raised_by: caller.clone(),
    evidence_hashes: Vec::new(&env),
};
```

The record is stored in persistent storage:

```rust
env.storage()
    .persistent()
    .set(&dispute_key, &dispute);

env.storage()
    .persistent()
    .extend_ttl(&dispute_key, 518400, 518400);
```

The contract publishes a `dispute_raised` event after successfully recording the dispute.

## 11. Dispute Time-Limit Flow

```text
Sender or Recipient
        |
        v
raise_dispute()
        |
        v
Require caller authorization
        |
        v
Load delivery record
        |
        v
Verify sender or recipient
        |
        v
Check delivery status
        |
        +--------------------------+
        |                          |
        v                          v
    Delivered                 Active / InTransit
        |                          |
        v                          v
Read delivered_at          Invoke delivery.raise_dispute
        |                          |
        v                          v
Read configured limit      Validate delivery transition
        |                          |
        v                          v
Read ledger timestamp      Pause escrow through delivery
        |                          |
        v                          |
Check dispute deadline            |
        |                          |
        +------------+-------------+
                     |
                     v
             Freeze escrow if
               still Locked
                     |
                     v
             Check duplicate dispute
                     |
                     v
             Store Open dispute
                     |
                     v
              Publish event
```

## 12. Failure Conditions

| Condition | Expected result |
|---|---|
| Caller does not authorize transaction | Authorization failure |
| Caller is neither sender nor recipient | `Unauthorized` |
| Delivery record does not exist | Delivery lookup failure |
| Delivered dispute is past deadline | `InvalidState` |
| Delivery is Pending | `InvalidState` |
| Delivery is already Disputed | `InvalidState` |
| Delivery is Cancelled | `InvalidState` |
| Delivery transition fails | Transaction failure |
| Escrow contract is not configured | `NotInitialized` |
| Escrow record does not exist | Escrow lookup failure |
| Duplicate dispute exists | `DuplicateDelivery` |

## 13. Important Implementation Considerations

The following characteristics describe the current implementation and should be considered when integrating with external services or indexers.

### Configured duration

The dispute duration is supplied during initialization and stored in instance storage.

There is no separate runtime update function for changing the configured time limit.

### Time comparison

The deadline comparison uses:

```rust
current_time > delivered_at + dispute_limit
```

It does not use `>=`.

### Delivered status

The post-delivery dispute path validates the deadline but does not invoke the delivery contract's `raise_dispute` transition.

### Active and In-Transit status

The dispute time-limit comparison is not applied to these states. They are processed through the delivery state-transition mechanism.

### Zero duration

A configured duration of zero means that a delivered dispute is accepted only when the current ledger timestamp is not later than the recorded delivery timestamp.

### Missing delivery timestamp

The implementation uses:

```rust
delivery.delivered_at.unwrap_or(0)
```

If a Delivered record unexpectedly has no completion timestamp, the calculation uses zero. The current implementation does not separately reject this missing timestamp.

## 14. Related Implementation References

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/shared_types/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

## Summary

The dispute time-limit mechanism controls when disputes can be raised against completed deliveries.

The contract receives the configured duration during initialization, stores it in instance storage, and exposes `get_dispute_time_limit` to retrieve the value.

When a dispute is raised against a Delivered delivery, the contract compares the current Soroban ledger timestamp with the delivery completion timestamp plus the configured dispute duration.

Active and InTransit deliveries follow their respective delivery state-transition paths instead.

After the applicable checks succeed, the escrow contract is instructed to freeze the funds so that an authorized administrator can resolve the dispute.


# Dispute and Escrow Freeze Integration

## Overview

The dispute resolution contract integrates with the delivery and escrow contracts to coordinate dispute creation and escrow protection.

When a dispute is raised, the dispute contract validates the delivery, coordinates the delivery state transition when applicable, and invokes the escrow contract's `freeze_funds` function.

The purpose of the integration is to prevent the normal escrow release flow from proceeding when the escrow is successfully placed in the `Paused` state.

The implementation is located in:

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`

## 1. Contracts involved

| Contract | Responsibility |
|---|---|
| `dispute_resolution_contract` | Coordinates dispute creation and records the dispute case. |
| `delivery_contract` | Validates and updates the delivery state. |
| `escrow_contract` | Manages the escrow record and pauses eligible escrow funds. |

The dispute contract obtains the configured delivery and escrow contract addresses during initialization.

## 2. Escrow freeze function

The escrow contract exposes:

```rust
pub fn freeze_funds(
    env: Env,
    delivery_id: u64,
)
```

The function loads the corresponding escrow record:

```rust
let mut record = load_escrow(&env, delivery_id);
```

It then checks whether the escrow is currently locked:

```rust
if record.status == EscrowStatus::Locked {
    record.status = EscrowStatus::Paused;
    record.disputed_at = Some(env.ledger().timestamp());
    save_escrow(&env, delivery_id, &record);
}
```

### Freeze behavior

| Existing status | Result |
|---|---|
| `Locked` | Changes to `Paused` and records the dispute timestamp. |
| `Paused` | No state change. |
| `Released` | No state change. |
| `Refunded` | No state change. |

The current `freeze_funds` implementation does not transfer tokens.

It also does not set `disputed_by`, publish a dispute event, or independently require caller authorization.

## 3. Cross-contract invocation path

The dispute resolution contract obtains the escrow contract address and invokes `freeze_funds`:

```rust
let escrow_addr = Self::get_escrow_contract(env.clone());

let _: () = env.invoke_contract(
    &escrow_addr,
    &Symbol::new(&env, "freeze_funds"),
    soroban_sdk::vec![
        &env,
        u64::from(delivery_id).into_val(&env),
    ],
);
```

The call is made within the `raise_dispute` execution flow.

### 3.1 Active and InTransit deliveries

For deliveries in either state, the dispute resolution contract first invokes:

```rust
DeliveryContract::raise_dispute(...)
```

The delivery contract then:

1. Requires caller authorization.
2. Retrieves the delivery record.
3. Verifies that the caller is the sender or recipient.
4. Validates the transition to `DeliveryStatus::Disputed`.
5. Invokes the escrow contract's `raise_dispute` function.
6. Updates the delivery status to `Disputed`.
7. Persists the delivery record.

The escrow contract's `raise_dispute` function changes a `Locked` escrow to `Paused`, records `disputed_by` and `disputed_at`, and publishes its dispute event.

After this nested call completes, the dispute resolution contract invokes `freeze_funds`.

Because the escrow is already paused, the subsequent `freeze_funds` call does not change its state again.

### 3.2 Delivered deliveries

For deliveries in the `Delivered` state, the dispute resolution contract checks the configured dispute time limit.

It does not invoke the delivery contract's `raise_dispute` function in this branch.

Instead, it proceeds directly to the escrow contract's `freeze_funds` call.

An important implementation detail is that `freeze_funds` only changes an escrow from `Locked` to `Paused`.

Therefore, if the escrow is already `Released`, this call does not reverse the release or recover transferred funds.

The dispute case may still be created after the invocation succeeds, but the escrow will remain in its existing state.

## 4. Call ordering

The following sequence describes the current implementation:

```text
raise_dispute()
       |
       v
Require caller authorization
       |
       v
Retrieve delivery record
       |
       v
Verify sender or recipient
       |
       v
Validate delivery state
       |
       +---------------------------+
       |                           |
       v                           v
 Active / InTransit             Delivered
       |                           |
       v                           v
Invoke delivery               Check dispute
raise_dispute()               time limit
       |                           |
       v                           |
Delivery contract                  |
validates caller                   |
and state transition               |
       |                           |
       v                           |
Escrow raise_dispute()             |
       |                           |
       v                           |
Escrow becomes Paused              |
       |                           |
       +-------------+-------------+
                     |
                     v
             Invoke freeze_funds()
                     |
                     v
             Check escrow status
                     |
                     v
              Check duplicate case
                     |
                     v
             Create DisputeCase
                     |
                     v
             Persist dispute record
                     |
                     v
              Extend storage TTL
                     |
                     v
             Publish dispute_raised
```

The diagram represents the order of contract calls and state operations. The delivered branch does not guarantee that the escrow enters `Paused`.

## 5. Transaction atomicity

Soroban executes the nested contract invocations within the transaction.

A propagated contract failure prevents the transaction's state changes from being committed.

For example, if the delivery contract's nested escrow `raise_dispute` invocation fails, the delivery contract does not proceed to persist the `Disputed` state.

Similarly, if the later `freeze_funds` invocation fails, the outer dispute-creation transaction fails rather than committing the dispute record independently.

The intended atomicity is:

- Delivery state changes are not committed independently of a failed nested escrow call.
- Escrow state changes are not committed independently of a failed outer dispute transaction.
- The dispute case is not committed if the transaction fails before its successful creation and persistence.

This behavior depends on the error propagating through the contract invocation rather than being caught and ignored.

## 6. Failure behavior

The following failures can prevent dispute creation:

| Failure condition | Behavior |
|---|---|
| Caller is not authenticated | Transaction fails. |
| Caller is neither sender nor recipient | Authorization error. |
| Delivery does not exist | Delivery lookup failure. |
| Delivery state transition is invalid | Dispute creation fails. |
| Delivered dispute exceeds the time limit | `SwiftChainError::InvalidState`. |
| Delivery contract invocation fails | Error propagates to the dispute contract. |
| Escrow record cannot be loaded | Escrow invocation fails. |
| Escrow `freeze_funds` invocation fails | Outer dispute transaction fails. |
| Dispute already exists | `SwiftChainError::DuplicateDelivery`. |

The current `freeze_funds` function does not explicitly reject an escrow merely because its status is not `Locked`. For an existing non-locked escrow, it returns successfully without changing the record.

This distinction is important when documenting successful invocation versus successful freezing.

## 7. Escrow freeze and normal release

The escrow contract's `release_escrow` function requires:

```rust
if record.status != EscrowStatus::Locked {
    panic_with_error!(&env, EscrowError::InvalidState);
}
```

When an escrow is successfully frozen, its status becomes `Paused`.

Consequently, the regular release function cannot proceed against that paused escrow.

The escrow tokens remain in the escrow contract until an applicable refund or dispute-resolution operation transfers them.

## 8. Security and implementation considerations

The current integration has several important characteristics:

1. `freeze_funds` does not independently verify the identity of the invoking contract or caller.
2. The dispute contract uses its configured escrow contract address.
3. The delivery contract has its own configured escrow contract address.
4. The `raise_dispute` path can invoke escrow dispute handling before invoking `freeze_funds`.
5. A freeze operation does not reverse an already completed escrow payout.
6. A successful `freeze_funds` call does not necessarily mean that the escrow changed to `Paused`.

Applications and indexers should inspect the actual escrow status instead of assuming that every successful dispute creation results in a new escrow freeze.

## 9. Source references

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/escrow_contract/test.rs`
- `docs/architecture/smart-contract-architecture.md`
- `docs/delivery_contract/dispute-trigger/delivery-dispute-trigger.md`
- `docs/escrow_contract/dispute-freeze/escrow-dispute-trigger-and-fund-freeze.md`

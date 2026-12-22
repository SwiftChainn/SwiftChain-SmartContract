
# Administrator Sender Refund Resolution

## Overview

The `resolve_dispute_refund_sender` function provides an administrator-controlled resolution path for returning disputed escrow funds to the original delivery sender.

The function is implemented in:

`contracts/dispute_resolution_contract/lib.rs`

It coordinates the dispute resolution contract, delivery contract, escrow contract, and optionally the identity reputation contract.

The resolution process:

1. Authenticates the administrator.
2. Retrieves the existing dispute.
3. Verifies that the dispute is still open.
4. Updates the dispute status to `ResolvedRefund`.
5. Retrieves the associated delivery and assigned driver.
6. Applies the configured reputation penalty when the reputation contract is configured.
7. Invokes the escrow resolution function to refund the original sender.
8. Publishes the dispute-resolution event.

## 1. Function signature

```rust
pub fn resolve_dispute_refund_sender(
    env: Env,
    caller: Address,
    delivery_id: DeliveryId,
)
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban contract execution environment. |
| `caller` | `Address` | Administrator authorizing the refund resolution. |
| `delivery_id` | `DeliveryId` | Identifier of the dispute being resolved. |

The function does not accept an arbitrary refund destination.

The refund is directed to the original sender recorded in the escrow record.

## 2. Administrator authorization

The first authorization check is:

```rust
caller.require_auth();
```

The function then verifies that the caller is registered as an administrator:

```rust
if !Self::is_admin(env.clone(), caller.clone()) {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}
```

The administrator list is maintained in the dispute contract's instance storage using:

```rust
DataKey::Admin(Address)
```

An administrator can be registered through the contract's `init` or `add_admin` functionality.

The function therefore requires both:

- A valid transaction authorization from the caller.
- Membership in the dispute contract's administrator list.

A sender, recipient, or driver cannot independently resolve the dispute through this administrator-only function unless that address is also a registered administrator.

## 3. Retrieve the dispute record

The contract constructs the dispute storage key:

```rust
let dispute_key = DataKey::Dispute(delivery_id);
```

It then retrieves the existing dispute:

```rust
let mut dispute: DisputeCase = env
    .storage()
    .persistent()
    .get(&dispute_key)
    .unwrap_or_else(|| {
        panic_with_error!(&env, SwiftChainError::DeliveryNotFound)
    });
```

If the dispute does not exist, the operation fails.

## 4. Verify the dispute status

The refund-resolution function only accepts a dispute whose status is:

```rust
DisputeStatus::Open
```

The contract checks:

```rust
if dispute.status != DisputeStatus::Open {
    panic_with_error!(&env, SwiftChainError::InvalidState);
}
```

This prevents an already finalized dispute from being resolved again through the same function.

## 5. Update the dispute status

After the checks succeed, the dispute status is changed:

```rust
dispute.status = DisputeStatus::ResolvedRefund;
```

The updated record is persisted:

```rust
env.storage()
    .persistent()
    .set(&dispute_key, &dispute);
```

The contract also extends its storage TTL:

```rust
env.storage().persistent().extend_ttl(
    &dispute_key,
    518400,
    518400,
);
```

The dispute now records the sender-refund resolution outcome.

This update occurs before the later reputation and escrow contract invocations.

However, if a subsequent invocation fails and the error propagates, Soroban transaction rollback prevents the earlier state update from being committed.

## 6. Retrieve delivery and driver information

The contract retrieves the delivery record:

```rust
let delivery: shared_types::DeliveryRecord = env.invoke_contract(
    &delivery_contract_addr,
    &Symbol::new(&env, "get_delivery"),
    soroban_sdk::vec![
        &env,
        delivery_id.into_val(&env),
    ],
);
```

It then retrieves the assigned driver:

```rust
let driver = delivery
    .driver
    .unwrap_or_else(|| {
        panic_with_error!(&env, SwiftChainError::ProviderNotFound)
    });
```

An assigned driver is therefore required for this particular resolution function.

If no driver has been assigned, the operation fails with:

```rust
SwiftChainError::ProviderNotFound
```

## 7. Optional driver reputation penalty

If an identity reputation contract has been configured, the dispute contract invokes its `decrease_reputation` function.

The penalty is defined by:

```rust
const DISPUTE_REPUTATION_PENALTY: u32 = 10;
```

The cross-contract call is:

```rust
let _: () = env.invoke_contract(
    &reputation_addr,
    &Symbol::new(&env, "decrease_reputation"),
    soroban_sdk::vec![
        &env,
        env.current_contract_address().into_val(&env),
        driver.clone().into_val(&env),
        DISPUTE_REPUTATION_PENALTY.into_val(&env),
    ],
);
```

### Reputation behavior

| Condition | Result |
|---|---|
| Reputation contract is configured | Calls `decrease_reputation` with a penalty of 10. |
| Reputation contract is not configured | Skips the reputation operation. |
| Reputation contract invocation fails | The failure propagates and prevents transaction completion. |

The reputation adjustment is optional because the identity reputation contract address is stored as an optional configuration value.

## 8. Escrow refund integration

After the preceding operations, the dispute contract retrieves its configured escrow contract address.

It then invokes:

```rust
resolve_dispute(
    caller,
    delivery_id,
    false,
)
```

The actual cross-contract invocation is:

```rust
let _: () = env.invoke_contract(
    &escrow_addr,
    &Symbol::new(&env, "resolve_dispute"),
    soroban_sdk::vec![
        &env,
        caller.into_val(&env),
        u64::from(delivery_id).into_val(&env),
        false.into_val(&env),
    ],
);
```

The final boolean parameter is `false`.

In the escrow contract, this selects the sender-refund branch.

### 8.1 Escrow administrator authorization

The escrow contract's `resolve_dispute` function requires:

```rust
caller.require_auth();
require_admin(&env, &caller);
```

The supplied caller must therefore also match the administrator address stored in the escrow contract.

The dispute contract and escrow contract must have compatible administrator configuration for this cross-contract resolution to succeed.

A dispute administrator who is not authorized by the escrow contract cannot complete the refund through this invocation.

### 8.2 Escrow state requirement

The escrow contract retrieves the escrow record and verifies:

```rust
if record.status != EscrowStatus::Paused {
    panic_with_error!(&env, EscrowError::InvalidState);
}
```

The sender-refund resolution requires a paused escrow.

### 8.3 Refund execution

When `release_to_driver` is `false`, the escrow contract transfers the full escrow amount to the original sender:

```rust
token::Client::new(&env, &record.token).transfer(
    &env.current_contract_address(),
    &record.sender,
    &record.amount,
);
```

The escrow status is subsequently updated:

```rust
record.status = EscrowStatus::Refunded;
```

The updated escrow record is persisted through:

```rust
save_escrow(&env, delivery_id, &record);
```

The sender receives the full escrow amount.

No platform fee is deducted in this refund branch.

## 9. Final dispute event

After the escrow resolution succeeds, the dispute contract publishes:

```rust
env.events().publish(
    (Symbol::new(&env, "dispute_resolved_refund"), delivery_id),
    (
        caller,
        delivery_id,
        driver,
        DISPUTE_REPUTATION_PENALTY,
    ),
);
```

### Event structure

| Component | Value |
|---|---|
| Event topic | `dispute_resolved_refund` |
| Delivery identifier | `delivery_id` |
| Event data | `(caller, delivery_id, driver, DISPUTE_REPUTATION_PENALTY)` |

The event identifies the administrator, disputed delivery, assigned driver, and configured reputation penalty.

The event payload contains the penalty constant even when the optional reputation contract is not configured.

## 10. Resolution sequence

```text
Administrator initiates resolution
              |
              v
       Require caller auth
              |
              v
       Verify admin membership
              |
              v
        Load dispute case
              |
              v
        Verify Open status
              |
              v
    Set status to ResolvedRefund
              |
              v
       Persist dispute record
              |
              v
        Load delivery record
              |
              v
       Retrieve assigned driver
              |
              v
   Check reputation configuration
              |
              v
    Apply optional penalty of 10
              |
              v
       Invoke escrow resolve_dispute
              |
              v
      release_to_driver = false
              |
              v
     Verify escrow admin and Paused
              |
              v
      Transfer funds to sender
              |
              v
       Set escrow to Refunded
              |
              v
      Persist updated escrow
              |
              v
    Publish dispute_resolved_refund
```

## 11. Failure conditions

| Condition | Expected error or behavior |
|---|---|
| Caller authorization fails | Authorization failure |
| Caller is not a dispute administrator | `SwiftChainError::Unauthorized` |
| Dispute record does not exist | `SwiftChainError::DeliveryNotFound` |
| Dispute is not Open | `SwiftChainError::InvalidState` |
| Delivery record cannot be retrieved | Propagated delivery contract failure |
| No assigned driver exists | `SwiftChainError::ProviderNotFound` |
| Configured reputation contract fails | Propagated reputation contract failure |
| Caller is not an escrow administrator | `SwiftChainError::Unauthorized` |
| Escrow is not Paused | `EscrowError::InvalidState` |
| Sender refund transfer fails | Propagated token contract failure |

Because the function executes its state updates and nested contract calls in a Soroban transaction, a propagated failure prevents partial state changes from being committed.

## 12. Final outcome

When the resolution succeeds:

| Component | Final outcome |
|---|---|
| Dispute status | `DisputeStatus::ResolvedRefund` |
| Escrow status | `EscrowStatus::Refunded` |
| Refund recipient | Original sender |
| Refund amount | Full escrow amount |
| Platform fee | Not deducted |
| Driver reputation | Penalty of 10 when reputation integration is configured |
| Resolution event | `dispute_resolved_refund` |

The dispute record remains available in persistent storage with its updated resolution status.

The escrow record also remains stored with its final refund status.

## 13. Source references

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/identity_reputation_contract/lib.rs`
- `contracts/dispute_resolution_contract/test.rs`
- `docs/architecture/smart-contract-architecture.md`
- `docs/escrow_contract/dispute-resolution/admin-dispute-resolution-and-escrow-settlement.md`

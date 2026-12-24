
# Dispute Split Funds Resolution

## Overview

The `resolve_dispute_split_funds` function provides an administrator-controlled resolution path for distributing disputed escrow funds proportionally between the original sender and the assigned driver.

Instead of releasing the entire escrow amount to one party or refunding it entirely to the sender, an authorized administrator can determine the sender's share. The driver receives the remaining amount.

The implementation spans:

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/shared_types/lib.rs`

The dispute resolution contract coordinates the decision, while the escrow contract performs the actual token transfers and updates the escrow record.

## 1. Function Signature

The dispute resolution contract exposes:

```rust
pub fn resolve_dispute_split_funds(
    env: Env,
    caller: Address,
    delivery_id: DeliveryId,
    sender_share_bps: u32,
)
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban execution environment. |
| `caller` | `Address` | Administrator authorizing the resolution. |
| `delivery_id` | `DeliveryId` | Identifier of the disputed delivery. |
| `sender_share_bps` | `u32` | Sender's allocation expressed in basis points. |

The corresponding escrow contract function is:

```rust
pub fn resolve_dispute_split(
    env: Env,
    caller: Address,
    delivery_id: u64,
    sender_share_bps: u32,
)
```

## 2. Administrator Authorization

Split resolution is restricted to authorized administrators.

Before performing any resolution operation, the dispute contract executes:

```rust
caller.require_auth();

if !Self::is_admin(env.clone(), caller.clone()) {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}
```

These checks provide two authorization layers:

1. `caller.require_auth()` requires the caller's Soroban authorization.
2. `Self::is_admin()` verifies that the caller belongs to the dispute contract's administrator whitelist.

An ordinary sender, recipient, or driver cannot independently execute this resolution function unless the address is also registered as an administrator.

The escrow contract performs its own administrator authorization when the cross-contract split operation is invoked.

Consequently, the forwarded administrator must also be authorized by the escrow contract.

## 3. Dispute State Validation

The dispute contract retrieves the dispute record using its delivery identifier:

```rust
let dispute_key = DataKey::Dispute(delivery_id);

let mut dispute: DisputeCase = env
    .storage()
    .persistent()
    .get(&dispute_key)
    .unwrap_or_else(|| {
        panic_with_error!(&env, SwiftChainError::DeliveryNotFound)
    });
```

Only disputes with an `Open` status can be resolved.

```rust
if dispute.status != DisputeStatus::Open {
    panic_with_error!(&env, SwiftChainError::InvalidState);
}
```

After this validation, the dispute status is changed to `Split` and persisted.

```rust
dispute.status = DisputeStatus::Split;

env.storage()
    .persistent()
    .set(&dispute_key, &dispute);

env.storage()
    .persistent()
    .extend_ttl(&dispute_key, 518400, 518400);
```

This prevents the same dispute from being resolved repeatedly through the normal resolution path.

## 4. Proportional Split Mechanics

The split percentage is represented using basis points (BPS).

A total of 10,000 basis points represents 100%.

| Basis points | Percentage |
|---|---:|
| 0 | 0% |
| 2,500 | 25% |
| 5,000 | 50% |
| 7,500 | 75% |
| 10,000 | 100% |

The administrator supplies `sender_share_bps`.

The sender receives the specified proportion, while the driver receives the remaining amount.

### Allocation formula

The escrow contract calculates the sender's share using:

```rust
let sender_amount =
    record.amount.saturating_mul(sender_share_bps as i128) / 10000;
```

The driver's allocation is calculated as:

```rust
let driver_amount =
    record.amount.saturating_sub(sender_amount);
```

The resulting allocation is:

```text
Sender Amount = Escrow Amount × Sender Share / 10,000

Driver Amount = Escrow Amount - Sender Amount
```

### Allocation example

Assume the original escrow amount is 10,000 token units.

The administrator chooses 3,000 basis points for the sender.

```text
Total Escrow Amount:  10,000

Sender Allocation:   30%
Driver Allocation:  70%

Sender Receives:      3,000
Driver Receives:      7,000
```

The calculations use integer arithmetic. Any fractional token unit is truncated according to the token's integer representation.

### Valid allocation range

The escrow contract rejects sender allocations greater than 10,000 basis points:

```rust
if sender_share_bps > 10000 {
    panic_with_error!(&env, EscrowError::InvalidFee);
}
```

The valid range is therefore:

```text
0 <= sender_share_bps <= 10,000
```

A zero allocation gives the entire escrow amount to the driver, while 10,000 basis points gives the entire amount to the sender.

## 5. Escrow Cross-Contract Invocation

The dispute contract does not directly transfer tokens.

Instead, it retrieves the configured escrow contract address:

```rust
let escrow_addr = Self::get_escrow_contract(env.clone());
```

It then retrieves the escrow record:

```rust
let escrow: EscrowRecord = env.invoke_contract(
    &escrow_addr,
    &Symbol::new(&env, "get_escrow"),
    soroban_sdk::vec![
        &env,
        u64::from(delivery_id).into_val(&env),
    ],
);
```

The split payout is only invoked when the escrow status is `Paused`:

```rust
if escrow.status == EscrowStatus::Paused {
    let _: () = env.invoke_contract(
        &escrow_addr,
        &Symbol::new(&env, "resolve_dispute_split"),
        soroban_sdk::vec![
            &env,
            caller.into_val(&env),
            u64::from(delivery_id).into_val(&env),
            sender_share_bps.into_val(&env),
        ],
    );
}
```

This cross-contract call delegates financial settlement to the escrow contract.

### Why escrow must be paused

A paused escrow represents funds that have been frozen for dispute resolution.

The escrow contract independently checks:

```rust
if record.status != EscrowStatus::Paused {
    panic_with_error!(&env, EscrowError::InvalidState);
}
```

It also verifies that the contract holds enough tokens to cover the escrow amount before performing the split.

```rust
let contract_balance =
    token::Client::new(&env, &record.token)
        .balance(&env.current_contract_address());

if contract_balance < record.amount {
    panic_with_error!(&env, EscrowError::InsufficientFunds);
}
```

## 6. Token Distribution

After validation, the escrow contract transfers the sender's allocation:

```rust
if sender_amount > 0 {
    token::Client::new(&env, &record.token).transfer(
        &env.current_contract_address(),
        &record.sender,
        &sender_amount,
    );
}
```

It subsequently transfers the driver's allocation:

```rust
if driver_amount > 0 {
    token::Client::new(&env, &record.token).transfer(
        &env.current_contract_address(),
        &record.driver,
        &driver_amount,
    );
}
```

Transfers are skipped when an allocation is zero.

### Platform fee behavior

The current split-resolution implementation does not deduct a platform fee.

The original escrow amount is divided directly between the sender and driver.

This differs from the normal driver payout resolution, where the configured platform fee may be deducted before the driver receives payment.

## 7. Escrow Finalization

After both transfers succeed, the escrow contract updates its record:

```rust
record.status = EscrowStatus::Refunded;

save_escrow(&env, delivery_id, &record);
```

The escrow contract then publishes the dispute resolution event:

```rust
env.events().publish(
    (events::dispute_resolved(&env), delivery_id),
    (caller.clone(), caller),
);
```

The dispute contract separately publishes:

```rust
env.events().publish(
    (Symbol::new(&env, "dispute_resolved_split"), delivery_id),
    (caller, delivery_id),
);
```

### Important status distinction

The current implementation marks the escrow as `Refunded` after every successful split, including cases where the driver receives some or all of the funds.

Therefore, indexers and off-chain consumers should not interpret `Refunded` as proof that the sender received the entire escrow amount.

The dispute status and actual token transfers should also be considered when determining the outcome.

## 8. Resolution Flow

```text
Administrator
     |
     v
resolve_dispute_split_funds()
     |
     v
Require caller authorization
     |
     v
Verify administrator whitelist
     |
     v
Load dispute record
     |
     v
Verify dispute is Open
     |
     v
Mark dispute as Split
     |
     v
Retrieve escrow record
     |
     v
Check escrow status
     |
     v
Escrow status is Paused?
     |
     v
Invoke resolve_dispute_split()
     |
     v
Verify escrow administrator
     |
     v
Validate sender_share_bps
     |
     v
Verify escrow token balance
     |
     +----------------------+
     |                      |
     v                      v
Transfer sender share   Transfer driver share
     |                      |
     +----------+-----------+
                |
                v
        Save escrow record
                |
                v
        Publish resolution event
```

The diagram describes the successful split settlement path. The current dispute wrapper conditionally invokes the escrow payout only when the retrieved escrow status is `Paused`.

If the escrow is not paused, the wrapper does not execute the split transfer, even though it has already marked the dispute as `Split`. This is an implementation behavior worth preserving in future maintenance and monitoring.

Soroban transaction rollback semantics apply when a cross-contract invocation or token transfer fails and the failure propagates. Earlier state changes within the failed transaction are rolled back.

## 9. Failure Conditions

| Condition | Expected result |
|---|---|
| Caller is not authorized | Authorization failure |
| Caller is not a registered dispute administrator | `Unauthorized` |
| Dispute does not exist | `DeliveryNotFound` |
| Dispute is not Open | `InvalidState` |
| Escrow does not exist | `DeliveryNotFound` from escrow |
| Escrow is not Paused during split invocation | `InvalidState` |
| Sender allocation exceeds 10,000 BPS | `InvalidFee` |
| Escrow balance is insufficient | `InsufficientFunds` |
| Token transfer fails | Transaction failure and rollback |

## 10. Related Implementation References

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/shared_types/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

## Summary

`resolve_dispute_split_funds` enables an authorized administrator to distribute disputed escrow funds proportionally between the sender and driver.

The dispute contract validates the administrator and dispute state, while the escrow contract independently validates authorization, escrow state, allocation limits, and token balance before performing the transfers.

This separation keeps dispute decision-making within the dispute resolution contract and financial settlement within the escrow contract.

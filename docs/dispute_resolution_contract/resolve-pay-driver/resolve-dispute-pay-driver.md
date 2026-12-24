
# Dispute Resolution: Pay Driver

## Overview

The `resolve_dispute_pay_driver` function allows an authorized administrator to resolve an open dispute in favor of the assigned driver.

When this resolution is selected, the dispute resolution contract delegates the financial payout to the escrow contract.

The escrow contract releases the funds to the driver, applies the configured platform fee, and updates the escrow record.

The implementation spans:

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/shared_types/lib.rs`

## 1. Function Signature

The dispute resolution contract exposes:

```rust
pub fn resolve_dispute_pay_driver(
    env: Env,
    caller: Address,
    delivery_id: DeliveryId,
)
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban execution environment. |
| `caller` | `Address` | Administrator authorizing the resolution. |
| `delivery_id` | `DeliveryId` | Identifier of the disputed delivery. |

The function does not accept a payout amount or recipient address.

The escrow contract retrieves the original escrow record and uses its stored driver address, token, and amount to perform settlement.

## 2. Administrator Authorization

The function requires administrator authorization before resolving a dispute.

```rust
caller.require_auth();

if !Self::is_admin(env.clone(), caller.clone()) {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}
```

Two conditions must be satisfied:

1. The caller must authorize the Soroban transaction.
2. The caller must be registered as an administrator in the dispute resolution contract.

The sender, recipient, or driver cannot execute this resolution solely because they are involved in the delivery.

### Escrow administrator requirement

The dispute contract forwards the original administrator address to the escrow contract.

The escrow contract independently executes:

```rust
caller.require_auth();
require_admin(&env, &caller);
```

Therefore, the administrator must also be recognized as the configured escrow administrator.

The administrator configuration across both contracts must be coordinated for the cross-contract payout to succeed.

## 3. Dispute Record Validation

The function retrieves the dispute record from persistent storage:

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

Only an open dispute can be resolved:

```rust
if dispute.status != DisputeStatus::Open {
    panic_with_error!(&env, SwiftChainError::InvalidState);
}
```

This prevents the normal resolution path from being executed repeatedly against an already-resolved dispute.

## 4. Dispute Finalization

Once validation succeeds, the dispute contract changes the dispute status:

```rust
dispute.status = DisputeStatus::ResolvedPayout;

env.storage()
    .persistent()
    .set(&dispute_key, &dispute);

env.storage()
    .persistent()
    .extend_ttl(&dispute_key, 518400, 518400);
```

The new status is:

```rust
DisputeStatus::ResolvedPayout
```

This records that the administrative decision favors the driver.

The contract then proceeds to escrow settlement.

## 5. Escrow Cross-Contract Invocation

The dispute contract retrieves the configured escrow contract address:

```rust
let escrow_addr = Self::get_escrow_contract(env.clone());
```

It invokes the escrow contract's `resolve_dispute` function:

```rust
let _: () = env.invoke_contract(
    &escrow_addr,
    &Symbol::new(&env, "resolve_dispute"),
    soroban_sdk::vec![
        &env,
        caller.into_val(&env),
        u64::from(delivery_id).into_val(&env),
        true.into_val(&env),
    ],
);
```

The final argument is:

```rust
true
```

This tells the escrow contract to release the funds to the assigned driver rather than refunding the original sender.

### Escrow function signature

```rust
pub fn resolve_dispute(
    env: Env,
    caller: Address,
    delivery_id: u64,
    release_to_driver: bool,
)
```

The escrow contract independently verifies:

- Administrator authorization.
- Existence of the escrow record.
- Escrow status is `Paused`.

If the escrow is not paused, resolution fails with `EscrowError::InvalidState`.

## 6. Driver Payout Routing

After the escrow administrator and state checks succeed, the escrow contract loads the original escrow record.

The record contains:

- Original sender address.
- Recipient address.
- Assigned driver address.
- Token contract address.
- Original escrow amount.
- Current escrow status.

When `release_to_driver` is true, the escrow contract calculates the platform fee:

```rust
let platform_fee_bps: u32 = env
    .storage()
    .instance()
    .get::<_, ProtocolConfig>(&StorageKey::ProtocolConfig)
    .map(|config| config.platform_fee_bps)
    .unwrap_or(0);

let platform_fee = calculate_fee(
    record.amount,
    platform_fee_bps,
);

let driver_amount =
    record.amount.saturating_sub(platform_fee);
```

The fee calculation is:

```rust
amount * platform_fee_bps / 10_000
```

The calculation uses integer arithmetic.

### 6.1 Direct driver payout

The escrow contract calls:

```rust
payout_driver(
    &env,
    &record.token,
    &record.driver,
    driver_amount,
);
```

If no applicable settlement swap is configured, the payout is transferred directly:

```rust
token::Client::new(env, token).transfer(
    &env.current_contract_address(),
    driver,
    &amount,
);
```

### 6.2 Settlement contract routing

If a settlement contract is configured, the escrow contract checks whether the driver has a preferred asset.

It calls:

```rust
get_driver_preference
```

If the preferred asset differs from the escrow token, the escrow contract invokes:

```rust
execute_settlement_swap
```

The settlement contract can then route the payout through its configured asset-conversion mechanism.

If no different preferred asset is available, the driver receives the original escrow token directly.

### Payout routing summary

```text
Escrow Contract
      |
      v
Calculate platform fee
      |
      v
Calculate driver amount
      |
      v
Check settlement configuration
      |
      v
Retrieve driver asset preference
      |
      +-------------------------+
      |                         |
      v                         v
Preferred asset differs?    No applicable swap
      |                         |
      v                         v
Settlement contract        Direct token transfer
executes swap              to driver
      |                         |
      +------------+------------+
                   |
                   v
             Driver receives
              payout asset
```

## 7. Platform Fee Handling

The platform fee is transferred to the administrator address stored in the escrow contract when the calculated fee is greater than zero.

```rust
if platform_fee > 0 {
    let admin: Address = env
        .storage()
        .instance()
        .get(&StorageKey::Admin)
        .expect("Not initialized");

    token::Client::new(&env, &record.token).transfer(
        &env.current_contract_address(),
        &admin,
        &platform_fee,
    );
}
```

The driver's payout is therefore the original escrow amount minus the platform fee.

For example:

```text
Original Escrow Amount: 10,000 token units

Platform Fee:              200 token units
Driver Payout:            9,800 token units
```

The example assumes a platform fee of 200 basis points (2%).

The actual fee is determined by the escrow contract's stored protocol configuration.

## 8. Escrow Finalization

After the payout and applicable fee transfer succeed, the escrow record is updated:

```rust
record.status = EscrowStatus::Released;

save_escrow(&env, delivery_id, &record);
```

The final escrow status becomes:

```rust
EscrowStatus::Released
```

The escrow contract also publishes a `dispute_resolved` event.

The dispute contract publishes its own event:

```rust
env.events().publish(
    (Symbol::new(&env, "dispute_resolved_payout"), delivery_id),
    (caller, delivery_id),
);
```

This event identifies the driver-payout resolution path.

### Important distinction

The dispute record and escrow record are stored by separate contracts.

The dispute contract marks its record as `ResolvedPayout`, while the escrow contract marks its record as `Released`.

The current resolution implementation does not explicitly update the delivery record from `Disputed` to another delivery status.

Off-chain consumers should therefore distinguish dispute finalization from delivery lifecycle finalization.

## 9. Complete Resolution Flow

```text
Administrator
      |
      v
resolve_dispute_pay_driver()
      |
      v
Require caller authorization
      |
      v
Verify dispute administrator
      |
      v
Load dispute record
      |
      v
Verify status is Open
      |
      v
Set dispute status to ResolvedPayout
      |
      v
Retrieve escrow contract address
      |
      v
Invoke escrow.resolve_dispute()
      |
      v
Require escrow administrator authorization
      |
      v
Load escrow record
      |
      v
Verify escrow status is Paused
      |
      v
Calculate platform fee
      |
      v
Calculate driver payout
      |
      v
Route payout through settlement
or direct token transfer
      |
      v
Transfer platform fee if applicable
      |
      v
Set escrow status to Released
      |
      v
Save escrow record
      |
      v
Publish resolution events
```

Soroban transaction execution is atomic. If the escrow cross-contract invocation or a payout operation fails and the failure propagates, the transaction does not leave the dispute marked as successfully resolved while the payout remains incomplete.

## 10. Failure Conditions

| Condition | Expected result |
|---|---|
| Caller does not authorize the transaction | Authorization failure |
| Caller is not a dispute administrator | `Unauthorized` |
| Caller is not the escrow administrator | `Unauthorized` |
| Dispute record does not exist | `DeliveryNotFound` |
| Dispute is not Open | `InvalidState` |
| Escrow record does not exist | `DeliveryNotFound` |
| Escrow is not Paused | `InvalidState` |
| Settlement invocation fails | Transaction failure and rollback |
| Token transfer fails | Transaction failure and rollback |

## 11. Related Implementation References

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/settlement_contract/lib.rs`
- `contracts/shared_types/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

## Summary

`resolve_dispute_pay_driver` is the administrator-controlled resolution path for paying the assigned driver after a dispute.

The dispute contract verifies authorization and dispute state, then delegates settlement to the escrow contract.

The escrow contract verifies its own administrator and paused-state requirements, calculates the platform fee, routes the driver payout through either direct token transfer or the settlement contract, and marks the escrow as Released.

This separation ensures that dispute decisions and financial settlement remain within their respective contract responsibilities.

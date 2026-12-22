# Dispute Resolution and Reputation Penalty Integration

## 1. Overview

The SwiftChain dispute resolution contract integrates with the identity and reputation contract to apply reputation deductions when a driver is associated with a sender refund resolution.

The integration allows dispute outcomes to influence the reputation score maintained by the identity and reputation contract.

The cross-contract operation uses:

```rust
decrease_reputation
```

**Dispute contract:**

`contracts/dispute_resolution_contract/lib.rs`

**Identity and reputation contract:**

`contracts/identity_reputation_contract/lib.rs`

## 2. Integration Architecture

The dispute resolution contract is responsible for determining the dispute outcome.

The identity and reputation contract is responsible for maintaining and updating the driver's reputation profile.

The dispute contract invokes the identity contract when the sender refund resolution path is executed and an identity/reputation contract address has been configured.

### Integration Flow

```text
Administrator
     |
     v
DisputeResolutionContract
     |
     v
resolve_dispute_refund_sender
     |
     v
Retrieve Delivery Record
     |
     v
Retrieve Assigned Driver
     |
     v
Check Identity Contract Configuration
     |
     v
decrease_reputation
     |
     v
IdentityReputationContract
     |
     v
Update Driver Reputation
     |
     v
Continue Escrow Refund Resolution
```

## 3. Reputation Penalty Configuration

The dispute contract stores the identity and reputation contract address using:

```rust
DataKey::IdentityReputationContract
```

The address is configured through:

```rust
pub fn set_identity_reputation_contract(
    env: Env,
    caller: Address,
    reputation_contract: Address,
)
```

Only an authorized dispute administrator can configure this address.

The caller must authenticate:

```rust
caller.require_auth();
```

The contract verifies administrator privileges through:

```rust
Self::is_admin(env.clone(), caller.clone())
```

The configured address is stored in instance storage.

### Reading the Configured Address

The contract exposes:

```rust
pub fn get_identity_reputation_contract(env: Env) -> Address
```

If the address has not been configured, the getter fails with:

```rust
SwiftChainError::NotInitialized
```

The refund resolution implementation uses an optional storage lookup instead, allowing the reputation call to be skipped when the address is not configured.

## 4. Reputation Penalty Constant

The dispute contract defines:

```rust
const DISPUTE_REPUTATION_PENALTY: u32 = 10;
```

The current configured penalty is 10 reputation points.

This value is passed to the identity contract when the reputation deduction is triggered.

## 5. When Does the Penalty Trigger?

The reputation penalty is integrated into:

```rust
resolve_dispute_refund_sender
```

The operation requires:

1. An authenticated administrator.
2. An existing dispute.
3. An open dispute status.
4. An existing delivery record.
5. An assigned driver on the delivery.
6. A configured identity and reputation contract address for the cross-contract call.

The penalty is applied only through this refund resolution path.

The current implementation does not invoke `decrease_reputation` from:

- `resolve_dispute_pay_driver`
- `resolve_dispute_split_funds`

Therefore, the documentation should not imply that every dispute resolution automatically deducts reputation.

## 6. Driver Retrieval

Before invoking the identity contract, the dispute contract retrieves the delivery record:

```rust
let delivery: shared_types::DeliveryRecord = env.invoke_contract(
    &delivery_contract_addr,
    &Symbol::new(&env, "get_delivery"),
    soroban_sdk::vec![
        &env,
        delivery_id.into_val(&env)
    ],
);
```

It then retrieves the assigned driver:

```rust
let driver = delivery
    .driver
    .unwrap_or_else(|| {
        panic_with_error!(
            &env,
            SwiftChainError::ProviderNotFound
        )
    });
```

If the delivery does not have an assigned driver, the resolution operation fails rather than applying a penalty to an unidentified driver.

## 7. Cross-Contract decrease_reputation Call

### Function Signature

The identity and reputation contract exposes:

```rust
pub fn decrease_reputation(
    env: Env,
    caller: Address,
    driver: Address,
    points: u32,
)
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban execution environment. |
| `caller` | `Address` | Contract address authorized to perform the reputation deduction. |
| `driver` | `Address` | Driver whose reputation will be reduced. |
| `points` | `u32` | Requested number of reputation points to deduct. |

### Invocation from the Dispute Contract

The dispute contract invokes the identity contract using:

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

The arguments represent:

| Argument | Value |
|---|---|
| Contract destination | Configured identity and reputation contract address. |
| `caller` | Current dispute contract address. |
| `driver` | Assigned driver retrieved from the delivery record. |
| `points` | `DISPUTE_REPUTATION_PENALTY`, currently 10. |

The dispute contract address must also be configured as the identity contract's authorized dispute contract during identity contract initialization.

The identity contract checks that the supplied caller matches either its configured delivery contract or dispute contract:

```rust
if caller != delivery_contract && caller != dispute_contract {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}
```

It then requires caller authorization:

```rust
caller.require_auth();
```

This prevents arbitrary external accounts from using the dispute integration to modify driver reputation.

## 8. Reputation Calculation

The identity contract retrieves the driver's existing profile:

```rust
let key = DataKey::DriverProfile(driver.clone());

let mut profile: DriverProfile = env
    .storage()
    .persistent()
    .get(&key)
    .unwrap_or_else(|| {
        panic_with_error!(
            &env,
            SwiftChainError::ProviderNotFound
        )
    });
```

It applies the requested deduction through saturating subtraction:

```rust
profile.reputation_score =
    profile.reputation_score.saturating_sub(points);
```

Saturating subtraction prevents the reputation score from falling below zero.

### Examples

| Previous reputation | Penalty | Result |
|---:|---:|---:|
| 50 | 10 | 40 |
| 10 | 10 | 0 |
| 5 | 10 | 0 |
| 80 | 10 | 70 |

The contract persists the updated profile:

```rust
env.storage().persistent().set(&key, &profile);

env.storage()
    .persistent()
    .extend_ttl(&key, 518400, 518400);
```

It subsequently publishes:

```rust
env.events().publish(
    (Symbol::new(&env, "reputation_decreased"),),
    (driver, points),
);
```

## 9. Failure Handling

The reputation integration uses direct Soroban cross-contract invocation.

The current implementation does not contain a local `Result` handler, retry mechanism, or fallback reputation update.

The following conditions can prevent the operation from completing.

| Failure condition | Expected behavior |
|---|---|
| Identity contract address is not configured | Reputation call is skipped. |
| Delivery has no assigned driver | Resolution fails with `SwiftChainError::ProviderNotFound`. |
| Driver profile does not exist | Identity contract fails with `SwiftChainError::ProviderNotFound`. |
| Supplied caller is not an authorized contract | Identity contract fails with `SwiftChainError::Unauthorized`. |
| Required authorization is missing | Cross-contract invocation fails. |
| Identity contract invocation fails | The calling resolution operation fails. |

### Atomic Transaction Behavior

The dispute resolution function updates its local dispute record before invoking the identity contract.

However, Soroban contract invocation is transactional.

If a cross-contract invocation fails and the transaction aborts, the state changes made within that transaction are rolled back.

Therefore, the contract does not leave a successfully committed dispute resolution status with an independently failed reputation deduction from the same aborted invocation.

Applications should treat a failed resolution transaction as unsuccessful and should not assume that the refund or reputation update has completed.

### Configuration Considerations

Before enabling this integration in a deployed environment:

1. Deploy the identity and reputation contract.
2. Initialize it with the correct delivery and dispute contract addresses.
3. Initialize the dispute contract.
4. Configure the identity and reputation contract address through `set_identity_reputation_contract`.
5. Verify the configured address.
6. Confirm that the contract addresses match the authorization configuration.

## 10. Resolution Event

After the refund resolution and reputation integration complete successfully, the dispute contract publishes:

```rust
env.events().publish(
    (
        Symbol::new(&env, "dispute_resolved_refund"),
        delivery_id
    ),
    (
        caller,
        delivery_id,
        driver,
        DISPUTE_REPUTATION_PENALTY
    ),
);
```

The event includes:

- Administrator address.
- Delivery identifier.
- Assigned driver address.
- Reputation penalty value.

Off-chain indexers can monitor this event to identify completed sender refund resolutions and their associated reputation penalties.

The identity contract also publishes its own `reputation_decreased` event.

## 11. Security Considerations

The integration relies on the following security controls:

- Administrator authorization on dispute resolution.
- Explicit configuration of the identity contract address.
- Authorization checks in `decrease_reputation`.
- Driver retrieval from the delivery contract.
- Persistent storage of reputation changes.
- Saturating subtraction to prevent reputation underflow.
- Soroban transaction atomicity for cross-contract operations.

The dispute contract must not be configured with an untrusted identity contract address.

## 12. Source References

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/identity_reputation_contract/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/dispute_resolution_contract/test.rs`
- `docs/identity_reputation_contract/reputation/reputation.md`
- `docs/architecture/smart-contract-architecture.md`


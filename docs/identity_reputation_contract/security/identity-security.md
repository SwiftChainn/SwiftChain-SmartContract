# Identity and Reputation Contract Security

## Overview

The `identity_reputation_contract` protects driver reputation data through reputation score bounds, administrator-controlled configuration, and authorization checks on reputation updates.

The contract maintains driver profiles and exposes functions for increasing and decreasing reputation scores. Reputation updates are restricted to the configured delivery and dispute resolution contracts.

**Source:** [`contracts/identity_reputation_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/identity_reputation_contract/lib.rs)

## 1. Reputation Score Bounds

The contract defines the following reputation constants:

```rust
const MAX_REPUTATION: u32 = 100;
const ENTERPRISE_THRESHOLD: u32 = 75;
```

A newly registered driver starts with a reputation score of `50`.

The reputation score is maintained within the range of `0–100`.

### Increasing Reputation

The `increase_reputation` function calculates reputation points based on delivery characteristics.

| Condition | Reputation points |
|---|---:|
| Base delivery points | +5 |
| Delivery weight above 5,000 grams | +3 |
| Fragile delivery | +2 |

The conditions are cumulative.

The contract applies the upper bound using:

```rust
profile.reputation_score =
    (profile.reputation_score + points).min(MAX_REPUTATION);
```

This prevents a driver's reputation score from exceeding 100 under the normal initialized scoring flow.

### Decreasing Reputation

The `decrease_reputation` function deducts the supplied number of points.

It uses saturating subtraction:

```rust
profile.reputation_score =
    profile.reputation_score.saturating_sub(points);
```

This ensures that reputation cannot become negative or underflow when a deduction exceeds the driver's current score.

For example:

- Current score: 50
- Deduction: 10
- Updated score: 40

If the current score is 5 and the deduction is 20, the resulting score is 0.

### Reputation Bounds Summary

| Operation | Enforcement |
|---|---|
| Reputation increase | Maximum score of 100 |
| Reputation decrease | Minimum score of 0 |
| Initial registration | Score of 50 |

## 2. Authorized Contract Restriction

Reputation updates must originate from trusted contract addresses.

The identity contract stores the configured delivery and dispute contract addresses using:

```rust
pub enum DataKey {
    Admin,
    UserProfile(Address),
    DriverProfile(Address),
    AuthorizedContract(Address),
    DeliveryContract,
    DisputeContract,
}
```

During initialization, the administrator configures the two contract addresses:

```rust
pub fn initialize(
    env: Env,
    admin: Address,
    delivery_contract: Address,
    dispute_contract: Address,
)
```

The administrator must authorize the initialization transaction.

### Reputation Mutation Authorization

Both `increase_reputation` and `decrease_reputation` retrieve the configured delivery and dispute contract addresses.

The caller must match one of these addresses:

```rust
if caller != delivery_contract && caller != dispute_contract {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}

caller.require_auth();
```

This ensures that:

1. An arbitrary external account cannot update driver reputation.
2. Only the configured delivery contract can perform delivery-related reputation updates.
3. Only the configured dispute contract can perform dispute-related reputation deductions.
4. The calling contract must also satisfy Soroban authorization requirements.

### The `is_authorized_contract` Mechanism

The contract also provides two additional functions:

- `set_authorized_contract`
- `is_authorized_contract`

The administrator can manage entries in persistent storage through `set_authorized_contract`.

```rust
pub fn set_authorized_contract(
    env: Env,
    admin: Address,
    contract_addr: Address,
    authorized: bool,
)
```

The administrator must authenticate the transaction and match the stored administrator address.

When authorization is enabled, the contract stores the authorized address:

```rust
env.storage().persistent().set(&key, &true);
```

When authorization is disabled, the stored entry is removed:

```rust
env.storage().persistent().remove(&key);
```

The authorization status can be queried using:

```rust
pub fn is_authorized_contract(
    env: Env,
    contract_addr: Address,
) -> bool
```

The function returns `false` when no authorization entry exists.

**Important implementation distinction:** The current `increase_reputation` and `decrease_reputation` functions do not call `is_authorized_contract`. They currently enforce their own address checks against `DeliveryContract` and `DisputeContract`. The separately maintained authorized-contract registry should not be described as the active enforcement mechanism for those two functions.

## 3. Contracts Allowed to Mutate Reputation

The current implementation recognizes two configured contract addresses:

| Contract | Responsibility |
|---|---|
| `delivery_contract` | Increases reputation following successful delivery-related operations. |
| `dispute_resolution_contract` | Decreases reputation following dispute-related penalties. |

The delivery contract address is stored under `DataKey::DeliveryContract`.

The dispute contract address is stored under `DataKey::DisputeContract`.

Other callers are rejected with `SwiftChainError::Unauthorized`.

The contract also requires the caller to authorize the reputation mutation.

## 4. Initialization Requirements

The identity contract provides two initialization functions:

- `init`: Sets the administrator.
- `initialize`: Sets the administrator and configures the delivery and dispute contract addresses.

The reputation mutation functions require both contract addresses to be configured.

Therefore, deployments that intend to use reputation updates should initialize the contract with `initialize`, rather than relying on `init` alone.

## 5. Reputation Update Events

The contract publishes the following events:

| Event | Purpose |
|---|---|
| `driver_registered` | Indicates driver registration. |
| `reputation_increased` | Indicates a reputation increase. |
| `reputation_decreased` | Indicates a reputation deduction. |
| `kyc_status_updated` | Indicates a driver KYC status update. |

These events allow external applications and indexers to monitor reputation-related activity.

## 6. Security Considerations

The identity contract implements several security controls:

- Administrator authentication for administrative operations.
- Contract-address verification for reputation mutations.
- Soroban authorization checks on reputation update callers.
- Upper reputation bounds to prevent scores from exceeding 100 in the normal scoring flow.
- Saturating subtraction to prevent negative reputation scores.
- Persistent storage for driver profiles and authorization entries.

Contract integrations should use the configured delivery and dispute addresses consistently.

## 7. Related Source Files

- [`identity_reputation_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/identity_reputation_contract/lib.rs)
- [`identity_reputation_contract/test.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/identity_reputation_contract/test.rs)
- [`dispute_resolution_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/dispute_resolution_contract/lib.rs)
- [`delivery_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/delivery_contract/lib.rs)
- [Smart Contract Architecture](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/docs/architecture/smart-contract-architecture.md)

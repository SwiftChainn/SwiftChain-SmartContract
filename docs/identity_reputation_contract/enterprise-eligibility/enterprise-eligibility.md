# Enterprise Driver Eligibility

## Overview

The `identity_reputation_contract` provides an enterprise eligibility check that allows integrating contracts and external applications to determine whether a driver meets the current reputation threshold for enterprise-related operations.

The primary function is:

```rust
pub fn is_eligible_for_enterprise(
    env: Env,
    driver: Address,
) -> bool
```

The function reads the driver's stored profile and evaluates the reputation score against the enterprise threshold.

**Source:** [`contracts/identity_reputation_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/identity_reputation_contract/lib.rs)

## 1. Enterprise Eligibility Threshold

The contract defines:

```rust
const ENTERPRISE_THRESHOLD: u32 = 75;
```

A driver is considered eligible when their reputation score is at least 75.

The implementation is:

```rust
pub fn is_eligible_for_enterprise(env: Env, driver: Address) -> bool {
    let profile = Self::get_driver_profile(env, driver);
    profile.reputation_score >= ENTERPRISE_THRESHOLD
}
```

### Eligibility Rules

| Reputation score | Enterprise eligibility |
|---|---|
| 0–74 | Not eligible |
| 75–100 | Eligible |

The comparison uses `>=`, meaning a driver with exactly 75 reputation points qualifies.

The function returns a Boolean and does not modify the driver's profile.

## 2. Driver Tier Classification

The identity contract exposes `get_driver_tier` to classify drivers according to their reputation score.

The available tiers are:

```rust
pub enum DriverTier {
    Bronze,
    Silver,
    Gold,
}
```

The current tier thresholds are:

| Driver tier | Reputation score |
|---|---|
| Bronze | Below 50 |
| Silver | 50–74 |
| Gold | 75–100 |

The contract implements the classification as follows:

```rust
pub fn get_driver_tier(env: Env, driver: Address) -> DriverTier {
    let profile = Self::get_driver_profile(env, driver);
    let score = profile.reputation_score;

    if score >= 75 {
        DriverTier::Gold
    } else if score >= 50 {
        DriverTier::Silver
    } else {
        DriverTier::Bronze
    }
}
```

Under the current implementation, enterprise eligibility corresponds to the Gold reputation threshold.

## 3. KYC Integration

The `DriverProfile` structure includes a KYC verification field:

```rust
pub struct DriverProfile {
    pub address: Address,
    pub deliveries_completed: u32,
    pub reputation_score: u32,
    pub registered_at: u64,
    pub kyc_verified: bool,
}
```

The contract also exposes:

```rust
pub fn update_driver_kyc_status(
    env: Env,
    admin: Address,
    driver: Address,
    kyc_verified: bool,
)
```

Only the configured administrator can update a driver's KYC status.

The status is persisted in the driver's profile.

**Important implementation distinction:** Although the profile stores KYC information, the current `is_eligible_for_enterprise` implementation does not inspect `kyc_verified`. Its only eligibility condition is `reputation_score >= 75`.

Consequently, the current contract does not enforce a combined tier-and-KYC eligibility rule. A KYC verification requirement would need an additional implementation change and corresponding tests before it could be documented as an enforced condition.

## 4. Reading Enterprise Eligibility

The enterprise eligibility function is a read operation.

It:

1. Receives a driver's Stellar address.
2. Retrieves the driver's stored `DriverProfile`.
3. Reads the reputation score.
4. Compares the score with the enterprise threshold.
5. Returns `true` or `false`.

The function does not update reputation, change KYC status, or modify fleet membership.

If the driver profile does not exist, the underlying `get_driver_profile` function fails with `SwiftChainError::ProviderNotFound`.

## 5. Fleet Integration

The `fleet_management_contract` maintains fleet ownership, treasury information, and driver membership.

Its `register_fleet` function can integrate with the identity contract when an identity contract address has been configured.

The integration is configured using:

```rust
pub fn set_identity_contract(
    env: Env,
    admin: Address,
    identity_contract: Address,
)
```

The administrator must authenticate the operation.

When a fleet is registered, the fleet contract checks whether an identity contract address is configured.

If configured, it invokes:

```rust
env.invoke_contract(
    &identity_addr,
    &Symbol::new(&env, "register_driver"),
    soroban_sdk::vec![&env, owner.clone().into_val(&env)],
);
```

This creates an identity driver profile for the fleet owner through the identity contract.

The identity contract's `register_driver` function requires authorization from the driver address and initializes the reputation score to 50.

### Fleet and Eligibility Relationship

The two contracts have separate responsibilities:

| Contract | Responsibility |
|---|---|
| `identity_reputation_contract` | Maintains driver profiles, reputation, KYC status, and enterprise eligibility. |
| `fleet_management_contract` | Maintains fleet profiles, ownership, treasury, and roster membership. |

The fleet contract also provides `get_fleet` and `get_driver_fleet_status` for reading fleet information.

**Integration limitation:** The current fleet and delivery contract implementations do not directly invoke `is_eligible_for_enterprise`. The eligibility function is available for integrations, but an automatic enterprise eligibility gate is not established by the current source.

## 6. Delivery and Fleet Read Integration

The following read functions provide information needed by integrating applications:

### Identity Contract

```rust
get_driver_profile(driver)
get_driver_tier(driver)
is_eligible_for_enterprise(driver)
```

These functions provide access to driver identity and reputation information.

### Fleet Management Contract

```rust
get_fleet(fleet_id)
get_driver_fleet_status(fleet_id, driver)
get_payout_address(driver, fleet_id)
```

These functions provide access to fleet information, membership state, and payout routing.

Applications can combine these read operations to evaluate driver eligibility and fleet membership without modifying the underlying profiles.

However, a combined eligibility policy must be implemented explicitly by the consuming application or a future contract integration.

## 7. Related Source Files

- [`identity_reputation_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/identity_reputation_contract/lib.rs)
- [`identity_reputation_contract/test.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/identity_reputation_contract/test.rs)
- [`fleet_management_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/fleet_management_contract/lib.rs)
- [`delivery_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/delivery_contract/lib.rs)
- [Smart Contract Architecture](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/docs/architecture/smart-contract-architecture.md)

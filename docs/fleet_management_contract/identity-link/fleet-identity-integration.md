
# Fleet and Identity Contract Integration

## Overview

The fleet management contract integrates with the identity reputation contract to support driver identity registration and reputation-related information.

The integration allows the fleet management contract to communicate with the identity reputation contract through Soroban cross-contract invocations.

Relevant implementations:

- `contracts/fleet_management_contract/lib.rs`
- `contracts/identity_reputation_contract/lib.rs`

## Identity Contract Configuration

The fleet management contract stores the address of the identity reputation contract using the `IdentityContract` storage key.

The configuration is performed through:

```rust
pub fn set_identity_contract(
    env: Env,
    admin: Address,
    identity_contract: Address,
)
```

### Authorization

The administrator must authorize the configuration transaction:

```rust
admin.require_auth();
```

The supplied administrator address is then compared with the administrator address stored during initialization.

```rust
let stored_admin: Address = env
    .storage()
    .instance()
    .get(&DataKey::Admin)
    .unwrap_or_else(|| {
        panic_with_error!(&env, FleetError::NotInitialized)
    });

if admin != stored_admin {
    panic_with_error!(&env, FleetError::Unauthorized);
}
```

If the authorization and administrator checks succeed, the identity contract address is saved:

```rust
env.storage()
    .instance()
    .set(&DataKey::IdentityContract, &identity_contract);
```

This configuration establishes the destination used for subsequent identity-related cross-contract calls.

## Fleet Registration and Identity Registration

When a fleet is registered, the fleet management contract checks whether an identity contract has been configured.

If configured, it invokes the identity contract's `register_driver` function for the fleet owner.

The relevant implementation is:

```rust
if let Some(identity_addr) = env
    .storage()
    .instance()
    .get::<DataKey, Address>(&DataKey::IdentityContract)
{
    let _: () = env.invoke_contract(
        &identity_addr,
        &Symbol::new(&env, "register_driver"),
        soroban_sdk::vec![&env, owner.clone().into_val(&env)],
    );
}
```

The call forwards the owner address to the identity contract.

The identity contract then executes its driver registration logic.

## Identity Contract Driver Registration

The target function is:

```rust
pub fn register_driver(
    env: Env,
    driver: Address,
)
```

The identity contract requires driver authorization:

```rust
driver.require_auth();
```

It checks whether a driver profile already exists and rejects duplicate registration.

A new `DriverProfile` is initialized with:

- Driver address.
- Zero completed deliveries.
- Initial reputation score of 50.
- Registration timestamp.
- KYC verification status set to false.

The profile is stored under:

```rust
DataKey::DriverProfile(driver)
```

The identity contract also emits the `driver_registered` event.

## Driver Profile and Reputation

The identity reputation contract exposes:

```rust
pub fn get_driver_profile(
    env: Env,
    driver: Address,
) -> DriverProfile
```

The returned profile contains:

| Field | Description |
|---|---|
| `address` | Driver's address. |
| `deliveries_completed` | Number of completed deliveries. |
| `reputation_score` | Current reputation score. |
| `registered_at` | Registration timestamp. |
| `kyc_verified` | KYC verification status. |

The contract also exposes:

```rust
pub fn get_driver_tier(
    env: Env,
    driver: Address,
) -> DriverTier
```

The driver tier is determined by reputation score:

| Reputation score | Tier |
|---|---|
| 75–100 | Gold |
| 50–74 | Silver |
| 0–49 | Bronze |

The contract provides an enterprise eligibility query:

```rust
pub fn is_eligible_for_enterprise(
    env: Env,
    driver: Address,
) -> bool
```

The eligibility check uses the enterprise reputation threshold of 75.

```rust
profile.reputation_score >= ENTERPRISE_THRESHOLD
```

These functions allow authorized ecosystem components and clients to retrieve driver reputation information.

## Cross-Contract Call Path

The implemented registration integration follows this sequence:

```text
Fleet Management Contract
          |
          v
set_identity_contract()
          |
          v
Store Identity Contract Address
          |
          v
register_fleet()
          |
          v
Read IdentityContract Storage
          |
          v
invoke_contract()
          |
          v
Identity Reputation Contract
          |
          v
register_driver()
          |
          v
Create DriverProfile
          |
          v
Emit driver_registered Event
```

The identity contract must be initialized and its address correctly configured before the fleet registration integration can successfully execute.

## Reputation-Based Driver Eligibility

The identity reputation contract provides two relevant read functions:

- `get_driver_tier`
- `is_eligible_for_enterprise`

These functions expose reputation-based driver classification and enterprise eligibility.

However, the current fleet management implementation does not invoke either function from `add_driver_to_fleet` or `accept_fleet_invite`.

Therefore, reputation-based eligibility is available through the identity contract but is not currently enforced as a prerequisite for fleet membership.

An additional integration would be required to enforce this rule directly during fleet driver onboarding.

This distinction is important: an active fleet membership status does not, by itself, prove that a driver satisfies the enterprise reputation threshold.

## Configuration and Security Considerations

The following conditions should be observed:

1. Only the stored fleet administrator can configure the identity contract address.
2. The identity contract must be initialized before registration calls are made.
3. Driver registration requires authorization from the driver address.
4. The identity contract prevents duplicate driver-profile registration.
5. Identity contract calls are Soroban cross-contract invocations.
6. Reputation-based eligibility should not be assumed to be enforced by the fleet contract until an explicit eligibility check is integrated.

## Relevant Contract Functions

### Fleet Management Contract

- `init`
- `set_identity_contract`
- `register_fleet`
- `add_driver_to_fleet`
- `accept_fleet_invite`

### Identity Reputation Contract

- `init`
- `initialize`
- `register_driver`
- `get_driver_profile`
- `get_driver_tier`
- `is_eligible_for_enterprise`

## Architecture Reference

See [Smart Contract Architecture](../../architecture/smart-contract-architecture.md).

Relevant source files:

- `contracts/fleet_management_contract/lib.rs`
- `contracts/identity_reputation_contract/lib.rs`

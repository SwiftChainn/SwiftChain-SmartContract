
# Fleet Owner Authorization and Security

## Overview

The fleet management contract uses Soroban authorization and stored ownership verification to protect fleet operations.

Fleet owners control important fleet-management operations, including:

- Updating the fleet treasury.
- Inviting drivers.
- Managing fleet membership.

The contract also maintains the fleet treasury as the designated payout destination for active fleet members.

Implementation:

`contracts/fleet_management_contract/lib.rs`

## Fleet Ownership

Each registered fleet is represented by a `FleetProfile`.

```rust
pub struct FleetProfile {
    pub fleet_id: FleetId,
    pub owner: Address,
    pub treasury: Address,
    pub total_active_drivers: u32,
}
```

The `owner` field identifies the account authorized to manage the fleet.

The `treasury` field stores the fleet's designated payout destination.

Fleet profiles are stored using:

```rust
DataKey::Fleet(fleet_id)
```

This allows the contract to retrieve the registered owner and treasury for a specific fleet.

## Soroban require_auth Enforcement

Fleet-management functions use Soroban's `require_auth()` mechanism to require authorization from the relevant address.

For example:

```rust
owner.require_auth();
```

This verifies that the supplied owner address has authorized the invocation.

The authorization requirement is enforced at the contract execution level.

Passing an address as a function argument does not, by itself, establish authorization.

## Stored Owner Verification

In addition to requiring authorization, protected operations compare the supplied owner with the owner stored in the fleet profile.

For example, `update_fleet_treasury` performs:

```rust
if profile.owner != owner {
    panic_with_error!(&env, FleetError::Unauthorized);
}
```

This prevents a different authorized account from modifying another owner's fleet.

The authorization check and stored-owner comparison serve different purposes:

- `require_auth()` verifies that the address authorized the transaction.
- The ownership comparison verifies that the authorized address actually owns the requested fleet.

Both checks are necessary for the intended ownership restriction.

## Protected Operations

### 1. update_fleet_treasury

The fleet owner must authorize the transaction before changing the treasury.

The function also verifies the stored owner before saving the updated fleet profile.

An unauthorized owner receives `FleetError::Unauthorized`.

### 2. add_driver_to_fleet

The function requires the supplied caller to authorize the transaction.

It then loads the fleet profile and verifies ownership:

```rust
if profile.owner != caller {
    panic_with_error!(&env, FleetError::Unauthorized);
}
```

Only the registered owner can invite drivers to that fleet.

### 3. set_identity_contract

The fleet administrator must authorize the configuration request.

The function compares the supplied administrator with the stored administrator before updating the identity contract address.

### 4. register_fleet

The address registering the fleet must authorize the operation:

```rust
owner.require_auth();
```

This ensures that a fleet cannot be registered on behalf of an address without its authorization.

### 5. accept_fleet_invite

The invited driver must authorize the operation:

```rust
driver.require_auth();
```

This prevents another account from accepting a fleet invitation on the driver's behalf.

### 6. remove_driver_from_fleet

The contract allows either the fleet owner or the driver being removed to initiate removal.

The function first verifies that the caller is one of these two authorized parties.

It then requires the caller's authorization:

```rust
caller.require_auth();
```

This supports both owner-initiated removal and voluntary driver departure.

## Unauthorized Access Rejection

The contract uses `FleetError::Unauthorized` when a supplied address does not have the required ownership or role.

The relevant error definition is:

```rust
Unauthorized = 3,
```

Unauthorized requests are rejected through:

```rust
panic_with_error!(&env, FleetError::Unauthorized);
```

Examples include:

- A non-owner attempting to update a fleet treasury.
- An unrelated account attempting to invite a driver.
- A non-administrator attempting to configure the identity contract.
- An unrelated account attempting to remove a driver.

Additionally, Soroban authorization failures reject transactions when the required address has not authorized the invocation.

## Treasury as the Canonical Fleet Payout Source

The fleet profile stores the fleet's treasury address.

The `get_payout_address` function uses this stored value when a driver has active membership:

```rust
Some(DriverFleetStatus::Active) => {
    let profile: FleetProfile = env
        .storage()
        .persistent()
        .get(&DataKey::Fleet(fleet_id))
        .unwrap_or_else(|| {
            panic_with_error!(&env, FleetError::FleetNotFound)
        });

    profile.treasury
}
```

This establishes the fleet profile's treasury as the canonical payout address within the fleet management contract.

A pending, missing or removed membership record does not qualify for fleet treasury routing.

Instead, the driver's individual address is returned.

### Treasury Update Implications

When the registered owner updates the fleet treasury through `update_fleet_treasury`, subsequent calls to `get_payout_address` for active members return the updated treasury address.

The update changes the stored payout destination but does not itself transfer tokens.

**Escrow integration note:** The current escrow contract does not yet call `get_payout_address`. Consequently, the canonical treasury rule described here applies to fleet payout-address resolution and should not be interpreted as proof that escrow releases already use the fleet treasury.

## Security Principles

The fleet management security model relies on:

1. Explicit Soroban authorization through `require_auth()`.
2. Verification against the stored fleet owner.
3. Administrator authorization for identity contract configuration.
4. Driver authorization when accepting invitations.
5. Role-based checks for driver removal.
6. Persistent fleet profiles containing the authoritative owner and treasury.
7. Membership-state checks before returning the fleet treasury.

## Relevant Error

| Error | Value | Meaning |
|---|---:|---|
| `FleetError::Unauthorized` | 3 | The supplied account does not have the required authority. |
| `FleetError::FleetNotFound` | 4 | The requested fleet does not exist. |
| `FleetError::NotInitialized` | 2 | Required contract initialization has not occurred. |

## Relevant Tests

Existing fleet contract tests cover:

- Treasury update by the fleet owner.
- Treasury update rejection for a non-owner.
- Driver invitation restrictions.
- Unauthorized driver-removal attempts.
- Driver membership lifecycle.
- Treasury routing for active and non-active members.

Implementation:

`contracts/fleet_management_contract/test.rs`

## Architecture Reference

See [Smart Contract Architecture](../../architecture/smart-contract-architecture.md).

Relevant files:

- `contracts/fleet_management_contract/lib.rs`
- `contracts/fleet_management_contract/test.rs`
- `contracts/escrow_contract/lib.rs`

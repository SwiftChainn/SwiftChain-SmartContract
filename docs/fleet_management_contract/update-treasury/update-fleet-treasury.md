
# Fleet Treasury Update

## Overview

The `update_fleet_treasury` function allows the registered owner of a fleet to change the wallet address designated to receive payouts for that fleet.

The treasury is stored as part of the fleet's `FleetProfile` and serves as the fleet's designated payout destination.

The implementation is located in:

`contracts/fleet_management_contract/lib.rs`

## Function Signature

```rust
pub fn update_fleet_treasury(
    env: Env,
    owner: Address,
    fleet_id: FleetId,
    treasury: Address,
)
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban contract execution environment. |
| `owner` | `Address` | Address of the fleet owner requesting the update. |
| `fleet_id` | `FleetId` | Unique identifier of the fleet. |
| `treasury` | `Address` | New wallet address designated to receive fleet payouts. |

## Authorization

Updating a fleet treasury is restricted to the registered owner of the fleet.

The function enforces authorization using:

```rust
owner.require_auth();
```

This requires the owner to authorize the transaction through Soroban's authorization mechanism.

After authorization, the contract retrieves the fleet profile associated with the supplied `fleet_id`.

It then verifies that the supplied owner matches the owner stored in the profile:

```rust
if profile.owner != owner {
    panic_with_error!(&env, FleetError::Unauthorized);
}
```

Consequently, an account cannot update another fleet's treasury simply by supplying its fleet identifier.

## Fleet Existence Validation

Before modifying the treasury, the contract retrieves the existing fleet profile:

```rust
let mut profile: FleetProfile = env
    .storage()
    .persistent()
    .get(&DataKey::Fleet(fleet_id))
    .unwrap_or_else(|| panic_with_error!(&env, FleetError::FleetNotFound));
```

If the fleet does not exist, the operation is rejected with `FleetError::FleetNotFound`.

## New Treasury Address

The new treasury is supplied as a Soroban `Address`.

The implementation updates the existing fleet profile:

```rust
profile.treasury = treasury.clone();
```

The function uses the Soroban address type, so the input must be represented as a valid contract address value.

**Important implementation detail:** The current implementation does not contain an additional business-level validation for treasury ownership, wallet type, or whether the new address differs from the existing treasury.

The documentation therefore does not imply that such checks are currently enforced.

## Storage Update

After authorization and fleet existence checks succeed, the modified profile is saved:

```rust
let fleet_key = DataKey::Fleet(fleet_id);

env.storage().persistent().set(&fleet_key, &profile);

env.storage()
    .persistent()
    .extend_ttl(&fleet_key, 518400, 518400);
```

The updated profile retains the fleet identifier, owner and active driver count while replacing the treasury address.

## Treasury Updated Event

The contract emits the following event after successfully updating the treasury:

```rust
env.events().publish(
    (Symbol::new(&env, "fleet_treasury_updated"),),
    (fleet_id, owner, treasury),
);
```

The event contains:

- `fleet_id`: The affected fleet.
- `owner`: The fleet owner who authorized the update.
- `treasury`: The newly configured treasury address.

Off-chain services can monitor this event to identify treasury changes.

## Treasury as the Fleet Payout Destination

The treasury represents the wallet designated to receive payouts for active fleet drivers.

The fleet management contract exposes `get_payout_address` to resolve the appropriate payout destination.

When a driver has an active membership in the specified fleet, the function returns the fleet treasury.

Otherwise, it returns the driver's individual address.

Changing the treasury therefore changes the address returned for subsequent payout-address lookups involving active members of that fleet.

This does not independently transfer existing funds or modify previously completed transactions.

## Error Handling

| Error | Description |
|---|---|
| `FleetError::NotInitialized` | The fleet contract has not been initialized when the fleet lookup requires its counter or configuration. |
| `FleetError::FleetNotFound` | The supplied fleet identifier does not exist. |
| `FleetError::Unauthorized` | The supplied owner does not match the registered fleet owner. |

An invalid Soroban authorization causes the transaction to fail through the authorization mechanism.

## Related Contract Functions

- `register_fleet`: Creates the fleet profile and initial treasury.
- `get_fleet`: Retrieves a fleet profile.
- `update_fleet_treasury`: Updates the fleet treasury.
- `get_payout_address`: Resolves the payout destination.

## Security Considerations

Only the registered fleet owner can change the treasury.

The authorization check and stored-owner comparison prevent unauthorized accounts from changing fleet payout configuration.

The treasury is maintained in the fleet profile and should be treated as the authoritative treasury value within the fleet management contract.

## Architecture Reference

See [Smart Contract Architecture](../../architecture/smart-contract-architecture.md).

See also:

- `contracts/fleet_management_contract/lib.rs`
- `contracts/fleet_management_contract/test.rs`
- `contracts/escrow_contract/lib.rs`

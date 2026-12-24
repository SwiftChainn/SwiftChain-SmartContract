
# Fleet Payout Address Routing

## Overview

The fleet management contract exposes `get_payout_address` to determine the appropriate payout destination for a driver.

The function supports two payout destinations:

1. Fleet treasury for drivers with active fleet membership.
2. Individual driver address for drivers without active membership.

This allows the fleet management system to distinguish between independent drivers and drivers operating under a registered fleet.

Implementation:

`contracts/fleet_management_contract/lib.rs`

## Function Signature

```rust
pub fn get_payout_address(
    env: Env,
    driver: Address,
    fleet_id: FleetId,
) -> Address
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban execution environment. |
| `driver` | `Address` | Address of the driver whose payout destination is being resolved. |
| `fleet_id` | `FleetId` | Fleet identifier used to check membership. |

### Return Value

The function returns a Soroban `Address`.

The returned address represents the destination that the fleet management contract recommends for the driver's payout.

## Payout Routing Behavior

The function retrieves the driver's membership status using:

```rust
let status: Option<DriverFleetStatus> = env
    .storage()
    .persistent()
    .get(&DataKey::DriverFleet(fleet_id, driver.clone()));
```

It then evaluates the driver's membership status.

### 1. Active Fleet Driver

When the driver's membership status is `DriverFleetStatus::Active`, the contract retrieves the corresponding fleet profile.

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

The fleet treasury is returned as the payout destination.

This ensures that active members of the same fleet can share the fleet's designated payout destination.

### 2. Solo Driver

When no membership record exists, the function returns the driver's own address.

```rust
_ => driver,
```

This also covers drivers with a pending invitation.

A pending invitation does not establish active fleet membership and therefore does not qualify the driver for fleet treasury routing.

### 3. Removed Driver

When a driver is removed from a fleet, their membership record is deleted.

A subsequent payout-address lookup therefore returns the driver's individual address.

## Routing Summary

| Driver status | Returned address |
|---|---|
| Active | Fleet treasury |
| Pending | Driver address |
| No membership | Driver address |
| Removed | Driver address |

## Membership Lifecycle

Fleet membership is managed through the following functions:

- `add_driver_to_fleet`: Creates a pending invitation.
- `accept_fleet_invite`: Changes the driver's membership status to active.
- `remove_driver_from_fleet`: Removes the driver's membership record.
- `get_driver_fleet_status`: Retrieves the current membership status.

Only active membership qualifies a driver for treasury routing.

## Escrow Integration

The escrow contract is responsible for holding delivery funds and releasing payments after the appropriate authorization and state checks.

The relevant implementation is:

`contracts/escrow_contract/lib.rs`

The current `release_escrow` function:

1. Requires authorization from the caller.
2. Retrieves the escrow record.
3. Verifies that the caller is the administrator or recipient.
4. Confirms that the escrow is locked.
5. Checks that sufficient token balance exists.
6. Calculates the platform fee.
7. Processes the driver's payout.
8. Updates the escrow status and emits the release event.

The current implementation invokes:

```rust
payout_driver(
    &env,
    &record.token,
    &record.driver,
    driver_amount,
);
```

The `payout_driver` helper currently routes payment to `record.driver`, or through the configured settlement contract when applicable.

**Integration status:** The current escrow implementation does not yet invoke the fleet management contract's `get_payout_address` function.

Therefore, fleet treasury routing is exposed by the fleet management contract but is not yet wired into the escrow release path.

## Intended Cross-Contract Routing Flow

The intended integration between the two contracts is:

```text
Escrow Contract
      |
      v
release_escrow()
      |
      v
Retrieve escrow driver and fleet context
      |
      v
Fleet Management Contract
      |
      v
get_payout_address(driver, fleet_id)
      |
      v
Resolve membership status
      |
      +------------------------+
      |                        |
      v                        v
Active Fleet Member       Solo / Pending /
      |                   Removed Driver
      v                        |
Fleet Treasury                 v
      |                  Driver Address
      |                        |
      +-----------+------------+
                  |
                  v
       Payout Destination
```

This describes the intended integration, not a currently completed cross-contract call.

The escrow contract must have the necessary fleet context and configured fleet contract address before it can perform this routing.

## Return Semantics

The function returns an address rather than transferring funds.

It does not:

- Release escrow funds.
- Transfer tokens.
- Modify fleet membership.
- Change the treasury.
- Update the driver's reputation.

It only resolves the payout destination using the stored membership and fleet profile.

## Error Handling

| Error | Description |
|---|---|
| `FleetError::FleetNotFound` | The driver is marked active for a fleet whose profile cannot be retrieved. |

For pending, missing or removed membership records, the driver's address is returned.

## Security Considerations

Payout routing relies on the stored fleet membership state.

A pending invitation must not be treated as active membership.

Similarly, removing a driver deletes the membership record and restores individual payout-address resolution.

The fleet treasury should be treated as the authoritative payout destination for active fleet members within this contract.

## Architecture Reference

See [Smart Contract Architecture](../../architecture/smart-contract-architecture.md).

Relevant implementation files:

- `contracts/fleet_management_contract/lib.rs`
- `contracts/fleet_management_contract/test.rs`
- `contracts/escrow_contract/lib.rs`

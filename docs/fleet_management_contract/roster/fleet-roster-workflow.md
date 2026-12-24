# Fleet Driver Roster Management

## Overview

The `fleet_management_contract` provides functionality for fleet owners to invite drivers, manage driver acceptance, and remove drivers from their fleets.

The roster management workflow consists of three primary functions:

1. `add_driver_to_fleet`
2. `accept_fleet_invite`
3. `remove_driver_from_fleet`

Each driver has an individual membership status within a fleet.

The available membership states are:

- `Pending`
- `Active`

**Source:** [`contracts/fleet_management_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/fleet_management_contract/lib.rs)

## 1. DriverFleetStatus

The contract defines the membership status using:

```rust
#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
pub enum DriverFleetStatus {
    Pending,
    Active,
}
```

### Status Descriptions

| Status | Description |
|---|---|
| `Pending` | Driver has been invited but has not accepted the invitation. |
| `Active` | Driver has accepted the invitation and is an active fleet member. |

The membership status is stored using:

```rust
DataKey::DriverFleet(FleetId, Address)
```

This allows the contract to maintain independent membership records for different drivers and fleets.

## 2. add_driver_to_fleet

### Function Signature

```rust
pub fn add_driver_to_fleet(
    env: Env,
    caller: Address,
    fleet_id: FleetId,
    driver: Address,
)
```

### Purpose

Allows a fleet owner to invite a driver to join an existing fleet.

### Authentication and Authorization

The caller must authorize the transaction:

```rust
caller.require_auth();
```

The contract retrieves the fleet profile and checks that the caller matches the registered fleet owner.

```rust
if profile.owner != caller {
    panic_with_error!(&env, FleetError::Unauthorized);
}
```

Only the fleet owner can invite drivers.

### Execution Flow

1. Authenticate the fleet owner.
2. Retrieve the fleet profile.
3. Verify fleet ownership.
4. Check whether the driver already has a membership record.
5. Reject duplicate invitations or existing active memberships.
6. Store the driver's status as `Pending`.
7. Extend the persistent storage TTL.
8. Publish the `driver_invited` event.

### Duplicate Invitation Protection

The contract rejects an invitation if the driver already has a membership record.

The following errors are used:

| Error | Meaning |
|---|---|
| `DriverAlreadyInvited` | Driver already has a pending invitation. |
| `DriverAlreadyActive` | Driver is already an active fleet member. |
| `FleetNotFound` | Requested fleet does not exist. |
| `Unauthorized` | Caller is not the fleet owner. |

### Event

```rust
driver_invited
```

Event data:

```rust
(fleet_id, driver)
```

## 3. accept_fleet_invite

### Function Signature

```rust
pub fn accept_fleet_invite(
    env: Env,
    fleet_id: FleetId,
    driver: Address,
)
```

### Purpose

Allows an invited driver to accept a fleet invitation and become an active fleet member.

### Authentication Requirement

The driver must authorize the transaction:

```rust
driver.require_auth();
```

This ensures that a fleet owner cannot independently activate a driver without the driver's authorization.

### Execution Flow

1. Authenticate the driver.
2. Retrieve the fleet profile.
3. Verify that the fleet exists.
4. Retrieve the driver's invitation record.
5. Verify that a pending invitation exists.
6. Reject an already active membership.
7. Change the membership status from `Pending` to `Active`.
8. Increment `total_active_drivers`.
9. Persist the updated fleet profile.
10. Publish the `invite_accepted` event.

### State Transition

```text
Pending → Active
```

A driver cannot accept an invitation that does not exist.

The contract rejects:

- Invitations for unknown fleets.
- Missing invitation records.
- Attempts to accept an invitation a second time.

### Active Driver Count

When a driver accepts an invitation, the fleet's active driver count increases:

```rust
profile.total_active_drivers += 1;
```

The updated profile is persisted after the membership transition.

### Event

```rust
invite_accepted
```

Event data:

```rust
(fleet_id, driver)
```

## 4. remove_driver_from_fleet

### Function Signature

```rust
pub fn remove_driver_from_fleet(
    env: Env,
    fleet_id: FleetId,
    caller: Address,
    driver: Address,
)
```

### Purpose

Allows either the fleet owner or the driver themselves to remove the driver's membership record.

This supports both owner-initiated removal and voluntary driver departure.

### Authorization Rules

Two parties are permitted to initiate removal:

1. The registered fleet owner.
2. The driver whose membership is being removed.

The contract checks:

```rust
let is_owner = caller == profile.owner;
let is_driver = caller == driver;

if !is_owner && !is_driver {
    panic_with_error!(&env, FleetError::Unauthorized);
}
```

The caller must also authorize the transaction:

```rust
caller.require_auth();
```

An unrelated address cannot remove another driver's membership.

### Execution Flow

1. Retrieve the fleet profile.
2. Verify that the fleet exists.
3. Check whether the caller is the owner or the driver.
4. Require caller authorization.
5. Retrieve the driver's membership status.
6. If the driver is active, decrement the active driver count.
7. Remove the driver's membership record.
8. Publish the `driver_removed` event.

### Active Driver Count Adjustment

The contract only decrements the active driver count when the driver's status is `Active`.

```rust
if status == DriverFleetStatus::Active
    && profile.total_active_drivers > 0
{
    profile.total_active_drivers -= 1;
}
```

Removing a pending invitation does not affect the active driver count.

### Membership Record Removal

After authorization and validation, the contract removes the membership record:

```rust
env.storage().persistent().remove(&invite_key);
```

The driver no longer has an associated membership status for that fleet.

### Event

```rust
driver_removed
```

Event data:

```rust
(fleet_id, driver)
```

## 5. Complete Fleet Roster Lifecycle

The normal driver onboarding lifecycle follows:

```text
Fleet Owner
    |
    v
add_driver_to_fleet
    |
    v
Pending Invitation
    |
    v
Driver Authorizes Transaction
    |
    v
accept_fleet_invite
    |
    v
Active Membership
    |
    v
remove_driver_from_fleet
    |
    v
Membership Record Removed
```

The driver may also leave voluntarily by calling `remove_driver_from_fleet` with their own address as the caller.

## 6. Roster State and Count Management

| Operation | Previous state | Resulting state | Active count |
|---|---|---|---|
| Invite driver | No record | Pending | Unchanged |
| Accept invitation | Pending | Active | Increases by 1 |
| Remove pending driver | Pending | No record | Unchanged |
| Remove active driver | Active | No record | Decreases by 1 |

Each membership record is associated with a specific fleet ID and driver address.

Consequently, a driver's membership in one fleet does not automatically determine their membership in another fleet.

## 7. Fleet Payout Integration

The fleet contract also exposes:

```rust
pub fn get_payout_address(
    env: Env,
    driver: Address,
    fleet_id: FleetId,
) -> Address
```

This function determines the appropriate payout destination for a driver.

### Payout Rules

| Membership status | Payout destination |
|---|---|
| Active | Fleet treasury |
| Pending | Driver's own address |
| No membership record | Driver's own address |

For an active member, the contract retrieves the fleet profile and returns its treasury address.

Otherwise, it returns the driver's own address.

This allows integrating escrow systems to route payments according to the driver's fleet membership.

## 8. Reading Driver Membership

The contract exposes:

```rust
pub fn get_driver_fleet_status(
    env: Env,
    fleet_id: FleetId,
    driver: Address,
) -> Option<DriverFleetStatus>
```

The function returns:

- `Some(Pending)` when an invitation exists but has not been accepted.
- `Some(Active)` when the driver is an active fleet member.
- `None` when no membership record exists.

This function supports off-chain applications, fleet dashboards, and integration tests.

## 9. Fleet Roster Errors

The contract defines the following error codes:

| Error | Code | Description |
|---|---:|---|
| `AlreadyInitialized` | 1 | Contract has already been initialized. |
| `NotInitialized` | 2 | Required initialization is missing. |
| `Unauthorized` | 3 | Caller lacks the required permission. |
| `FleetNotFound` | 4 | Fleet does not exist. |
| `DriverAlreadyInvited` | 5 | Driver already has a pending invitation. |
| `InviteNotFound` | 6 | Driver has no membership record for the fleet. |
| `DriverAlreadyActive` | 7 | Driver is already an active member. |

## 10. Fleet Roster Events

| Event | Purpose |
|---|---|
| `driver_invited` | A fleet owner invited a driver. |
| `invite_accepted` | A driver accepted a fleet invitation. |
| `driver_removed` | A driver was removed or voluntarily left a fleet. |

These events allow off-chain services to track roster changes and update fleet-related application data.

## 11. Related Source Files

- [`fleet_management_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/fleet_management_contract/lib.rs)
- [`fleet_management_contract/test.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/fleet_management_contract/test.rs)
- [`identity_reputation_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/identity_reputation_contract/lib.rs)
- [Smart Contract Architecture](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/docs/architecture/smart-contract-architecture.md)

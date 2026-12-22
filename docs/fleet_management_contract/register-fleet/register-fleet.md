# Fleet Registration and FleetProfile

## Overview

The `fleet_management_contract` allows logistics businesses and transport operators to register fleets on the Stellar blockchain.

Fleet registration establishes:

- A unique fleet identifier.
- An authenticated fleet owner.
- A treasury wallet for fleet payments.
- An initial active driver count.
- An optional integration with the identity reputation contract.

The primary registration function is `register_fleet`.

**Source:** [`contracts/fleet_management_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/fleet_management_contract/lib.rs)

## 1. Fleet Identifier

The contract defines the fleet identifier as:

```rust
pub type FleetId = u64;
```

Fleet identifiers are generated using a persistent counter stored under:

```rust
DataKey::FleetCounter
```

During initialization, the counter is set to zero.

Each successful fleet registration increments the counter:

```rust
let fleet_id: FleetId = current + 1;
env.storage().persistent().set(&counter_key, &fleet_id);
```

### Fleet ID Generation Process

1. Retrieve the current fleet counter.
2. Increment the counter by one.
3. Persist the updated counter.
4. Use the resulting value as the new fleet ID.
5. Create and store the corresponding fleet profile.

For example:

| Registration | Previous counter | Generated fleet ID |
|---|---:|---:|
| First fleet | 0 | 1 |
| Second fleet | 1 | 2 |
| Third fleet | 2 | 3 |

The generated identifier is returned by `register_fleet`.

## 2. FleetProfile Structure

The contract defines the following structure:

```rust
#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct FleetProfile {
    pub fleet_id: FleetId,
    pub owner: Address,
    pub treasury: Address,
    pub total_active_drivers: u32,
}
```

### Field Descriptions

| Field | Type | Description |
|---|---|---|
| `fleet_id` | `FleetId` | Unique identifier assigned to the fleet. |
| `owner` | `Address` | Stellar address of the fleet owner. |
| `treasury` | `Address` | Wallet designated to receive fleet payouts. |
| `total_active_drivers` | `u32` | Number of active drivers currently associated with the fleet. |

When a fleet is registered, `total_active_drivers` starts at zero.

It increases when drivers accept invitations and decreases when active drivers are removed.

## 3. register_fleet Function

The registration function has the following signature:

```rust
pub fn register_fleet(
    env: Env,
    owner: Address,
    treasury: Address,
) -> FleetId
```

### Parameters

- `env`: Soroban contract environment.
- `owner`: Address of the fleet owner.
- `treasury`: Address of the fleet treasury wallet.

### Authentication Requirement

The fleet owner must authorize the registration transaction:

```rust
owner.require_auth();
```

This ensures that the owner has signed the transaction establishing the fleet.

The function does not require a separate administrator signature for each fleet registration.

## 4. Fleet Registration Workflow

The registration process follows these steps:

### Step 1: Owner Authentication

The owner authorizes the transaction through Soroban authorization.

### Step 2: Retrieve Fleet Counter

The contract reads the current value stored under `DataKey::FleetCounter`.

If the counter has not been initialized, registration fails with `FleetError::NotInitialized`.

### Step 3: Generate Fleet ID

The counter is incremented and the new identifier is persisted.

### Step 4: Create FleetProfile

The contract creates a profile containing:

- Generated fleet ID.
- Owner address.
- Treasury address.
- Initial active driver count of zero.

### Step 5: Persist FleetProfile

The profile is stored using:

```rust
DataKey::Fleet(fleet_id)
```

The contract also extends the persistent storage entry's TTL.

### Step 6: Optional Identity Integration

If an identity contract address has been configured, the fleet contract invokes its `register_driver` function to create an identity profile for the fleet owner.

This integration is optional and depends on the identity contract being configured through `set_identity_contract`.

### Step 7: Publish Registration Event

The contract publishes the `fleet_registered` event.

Its event data contains:

```rust
(fleet_id, owner, treasury)
```

### Step 8: Return Fleet ID

The newly generated fleet ID is returned to the transaction caller.

## 5. Identity Contract Configuration

The fleet contract provides:

```rust
pub fn set_identity_contract(
    env: Env,
    admin: Address,
    identity_contract: Address,
)
```

This function allows the administrator to configure the identity reputation contract.

The administrator must:

1. Authorize the transaction.
2. Match the stored administrator address.
3. Provide the identity contract address.

An unauthorized administrator request fails with `FleetError::Unauthorized`.

Once configured, subsequent fleet registrations attempt to create the fleet owner's identity driver profile through the cross-contract integration.

## 6. Retrieving a Fleet Profile

The contract exposes:

```rust
pub fn get_fleet(
    env: Env,
    fleet_id: FleetId,
) -> FleetProfile
```

This function retrieves the stored fleet profile using the supplied identifier.

If the fleet does not exist, the contract returns `FleetError::FleetNotFound`.

This read operation allows integrating applications to retrieve fleet ownership, treasury information, and active driver counts.

## 7. Fleet Treasury Management

The contract also exposes:

```rust
pub fn update_fleet_treasury(
    env: Env,
    owner: Address,
    fleet_id: FleetId,
    treasury: Address,
)
```

Only the registered fleet owner can update the treasury wallet.

The function:

1. Requires owner authorization.
2. Retrieves the fleet profile.
3. Verifies that the supplied owner matches the stored owner.
4. Updates the treasury address.
5. Persists the updated profile.
6. Publishes the `fleet_treasury_updated` event.

An unauthorized caller is rejected with `FleetError::Unauthorized`.

## 8. Registration Events

The registration process publishes:

| Event | Data | Purpose |
|---|---|---|
| `fleet_registered` | `(fleet_id, owner, treasury)` | Signals successful fleet registration. |
| `fleet_treasury_updated` | `(fleet_id, owner, treasury)` | Signals a fleet treasury update. |

These events support off-chain indexing and application-level fleet activity tracking.

## 9. Fleet Registration Errors

The fleet contract defines the following errors:

| Error | Code | Meaning |
|---|---:|---|
| `AlreadyInitialized` | 1 | Contract initialization was already completed. |
| `NotInitialized` | 2 | Required initialization or fleet counter is missing. |
| `Unauthorized` | 3 | Caller does not have the required permission. |
| `FleetNotFound` | 4 | Requested fleet does not exist. |

## 10. Related Source Files

- [`fleet_management_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/fleet_management_contract/lib.rs)
- [`fleet_management_contract/test.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/fleet_management_contract/test.rs)
- [`identity_reputation_contract/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/identity_reputation_contract/lib.rs)
- [`shared_types/lib.rs`](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/shared_types/lib.rs)
- [Smart Contract Architecture](https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/docs/architecture/smart-contract-architecture.md)

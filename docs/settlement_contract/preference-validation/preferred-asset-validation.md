
# Preferred Asset Validation and Overwrite Rules

## Overview

The settlement contract provides driver preference storage so that a driver can register a preferred asset for receiving settlement payments.

The preference is associated with the driver's Soroban address and is stored in persistent contract storage.

The relevant functions are:

- `register_driver_preference`
- `get_driver_preference`
- `set_supported_asset_pair`
- `is_supported_asset_pair`
- `is_supported`

These functions provide preference registration, retrieval, and supported-asset-pair management.

## Driver Preference Registration

### Function Signature

```rust
pub fn register_driver_preference(
    env: Env,
    driver: Address,
    asset: Address,
)
```

### Authentication

The driver must authorize the registration transaction.

The contract enforces this requirement through:

```rust
driver.require_auth();
```

This ensures that a caller cannot register or overwrite another driver's preference without the driver's authorization.

### Storage Behaviour

The preference is stored using:

```rust
DataKey::DriverPreference(driver)
```

The selected asset address is written into persistent storage.

Each driver has an independent preference entry.

Registering another preference for the same driver updates the existing value associated with that driver's address.

## Preference Retrieval

### Function Signature

```rust
pub fn get_driver_preference(
    env: Env,
    driver: Address,
) -> Option<Address>
```

The function retrieves the stored preferred asset for the specified driver.

Possible return values:

| Return value | Meaning |
|---|---|
| `Some(Address)` | A preference has been registered. |
| `None` | No preference has been registered. |

The function does not modify the stored preference.

## Supported Asset Pair Management

The contract maintains supported source and destination asset pairs through:

```rust
pub fn set_supported_asset_pair(
    env: Env,
    admin: Address,
    source_asset: Address,
    destination_asset: Address,
    supported: bool,
)
```

Only the authorized contract administrator can update supported-pair configuration.

The administrator must satisfy both:

1. `admin.require_auth()`
2. The stored administrator identity check.

### Pair Acceptance

When an administrator enables a pair, the contract stores:

```rust
DataKey::AssetPair(source_asset, destination_asset)
```

with a value of `true`.

For example:

| Source | Destination | Result |
|---|---|---|
| Asset A | Asset B | Supported when explicitly registered. |
| Asset B | Asset A | Requires separate registration. |
| Asset A | Asset A | Rejected by `set_supported_asset_pair`. |

Supported pairs are directional.

Registering A → B does not automatically authorize B → A.

### Pair Removal

When the administrator disables a pair, the corresponding persistent storage entry is removed.

The pair is subsequently treated as unsupported unless it is registered again.

## Deterministic Overwrite Behaviour

Driver preferences are stored using the driver's address as the storage key.

Consequently:

- Each driver has a separate preference.
- A driver can update their own preference.
- A successful subsequent registration replaces the previous value.
- The latest successfully committed registration determines the stored preference.
- A preference update does not automatically modify the administrator's supported-pair configuration.

The overwrite behaviour is deterministic because each driver preference maps to a single storage key.

For example:

1. Driver A registers Asset X.
2. Driver A subsequently registers Asset Y.
3. The stored preference becomes Asset Y.
4. Driver B's preference remains unchanged.

The contract does not maintain a history of previous preferences.

## Unsupported Asset Handling

### Important Implementation Distinction

The current implementation of `register_driver_preference` authenticates the driver but does not independently verify that the supplied asset belongs to an enabled supported asset or supported asset pair.

Therefore, registering a preference is not equivalent to validating that a swap can execute.

Supported-pair validation occurs when the settlement contract processes a cross-asset quote or execution.

The validation helper is:

```rust
require_supported_pair(
    &env,
    &source_asset,
    &destination_asset,
);
```

If the requested cross-asset pair is not registered, the contract raises:

`SettlementError::UnsupportedAssetPair`

The `is_supported_asset_pair` function can also be used to check whether a specific directional pair is registered.

Identical source and destination assets are accepted by the helper without requiring a registered pair.

### Integration Guidance

Off-chain applications should:

1. Retrieve the driver's preferred asset.
2. Identify the asset being paid from escrow.
3. Check whether the source and preferred destination form a supported pair.
4. Request a swap estimate before execution.
5. Avoid presenting an unsupported conversion as executable.

A missing preference should be handled explicitly by the integration.

The frontend should not assume that every registered driver preference is currently executable.

## Validation Improvement Consideration

For stronger preference validation, a future contract enhancement should validate the proposed asset against an explicitly maintained supported-asset registry before storing the preference.

Such a change should preserve:

- Driver authorization.
- Independent preference storage.
- Deterministic overwrite behaviour.
- Compatibility with existing contract storage.
- Existing supported-pair semantics.

This enhancement is not currently implemented by `register_driver_preference` and should not be assumed by integrators.

## Error Handling

| Condition | Behaviour |
|---|---|
| Driver does not authorize registration | Soroban authorization failure. |
| Driver registers another asset | Existing preference is overwritten. |
| Preference does not exist | Retrieval returns `None`. |
| Requested cross-asset pair is unsupported | `UnsupportedAssetPair` during quote or execution validation. |
| Administrator attempts an unauthorized pair update | `Unauthorized`. |

## Implementation Reference

Source implementation:

- `contracts/settlement_contract/lib.rs`
- `SettlementContract::register_driver_preference`
- `SettlementContract::get_driver_preference`
- `SettlementContract::set_supported_asset_pair`
- `SettlementContract::is_supported_asset_pair`
- `SettlementContract::is_supported`

Architecture reference:

- `docs/architecture/smart-contract-architecture.md`

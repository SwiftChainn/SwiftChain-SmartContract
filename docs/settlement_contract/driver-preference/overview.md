
# Driver Payout Preference

## 1. Overview

The SwiftChain settlement contract provides a mechanism for drivers to register their preferred payout asset.

This functionality allows the settlement system to associate a driver's selected payout asset with their Stellar address.

The implementation is located in:

`contracts/settlement_contract/lib.rs`

Two public functions are provided:

- `register_driver_preference`
- `get_driver_preference`

## 2. Registering a Driver Preference

The contract exposes:

```rust
pub fn register_driver_preference(
    env: Env,
    driver: Address,
    asset: Address
)
```

### Parameters

| Parameter | Description |
|---|---|
| `env` | Soroban execution environment. |
| `driver` | Stellar address of the driver registering the preference. |
| `asset` | Contract address of the driver's preferred payout asset. |

The function stores the selected asset against the driver's address.

## 3. Authorization

A driver must authorize the registration operation.

The implementation uses:

```rust
driver.require_auth();
```

This ensures that the driver authorizes changes to their own payout preference.

The function does not use the administrator authorization mechanism because the preference belongs to the individual driver.

## 4. Storage Mechanism

Driver preferences are stored in Soroban persistent storage.

The contract uses:

```rust
DataKey::DriverPreference(driver)
```

The corresponding value is the selected asset address.

Conceptually, the stored relationship is:

```text
Driver Address -> Preferred Asset Address
```

Each driver has an independently keyed preference.

Registering another preference for the same driver updates the existing value associated with that key.

## 5. Retrieving a Driver Preference

The contract exposes:

```rust
pub fn get_driver_preference(
    env: Env,
    driver: Address
) -> Option<Address>
```

The function retrieves the preferred asset associated with the supplied driver address.

### Return values

| Return value | Meaning |
|---|---|
| `Some(asset_address)` | The driver has a registered payout preference. |
| `None` | No preference has been registered for the driver. |

The getter is read-only and does not require driver authorization.

Other contracts or application components can use this function to retrieve a driver's configured payout asset.

## 6. Supported Asset and Pair Validation

The settlement contract provides two related validation mechanisms:

```rust
is_supported(asset: SupportedAsset) -> bool
```

and:

```rust
is_supported_asset_pair(
    source_asset: Address,
    destination_asset: Address
) -> bool
```

The first checks whether an individual supported asset is enabled.

The second checks whether a specific source and destination asset combination has been registered.

These functions are relevant when determining whether a driver's preferred payout asset can be used in a settlement.

### Important implementation limitation

The current implementation of `register_driver_preference` only:

1. Requires the driver's authorization.
2. Constructs the driver's preference storage key.
3. Stores the supplied asset address.

It does not currently call `is_supported` or `is_supported_asset_pair`.

Consequently, registration itself does not reject an unsupported payout asset.

Although the settlement execution functions validate supported asset pairs before cross-asset swaps, that validation is separate from driver preference registration.

A future validation enhancement should establish the source asset associated with the driver's delivery or escrow payment before checking the selected destination asset.

This distinction is important because validating a destination asset against a supported pair requires knowing the corresponding source asset.

## 7. Example Usage

A driver can register a preferred USDC payout asset:

```rust
client.register_driver_preference(
    &driver_address,
    &usdc_contract_address
);
```

The driver must authorize this operation.

The application can retrieve the preference:

```rust
let preference = client.get_driver_preference(
    &driver_address
);
```

The result can be inspected as an optional address:

```rust
match preference {
    Some(asset) => {
        // A payout preference has been registered.
    },
    None => {
        // No payout preference has been registered.
    }
}
```

The returned address identifies the driver's stored preference. It does not independently guarantee that the asset is enabled or that a corresponding trading pair exists.

## 8. Integration with Settlement

The driver preference mechanism provides information that can be used by the broader settlement workflow.

A typical integration can follow this sequence:

1. Retrieve the driver's preferred payout asset.
2. Determine the original payment asset held by escrow.
3. Check whether the preferred asset is enabled.
4. Check whether the source and destination asset pair is supported.
5. Request a swap estimate.
6. Execute settlement through the configured escrow-authorized flow.

The settlement contract currently provides the storage and retrieval functions, while the application or an appropriately authorized integration component must coordinate the preference with the actual settlement operation.

## 9. Security Considerations

- Driver registration requires the driver's authorization.
- Each preference is associated with the driver's own address.
- Persistent storage maintains preferences independently.
- A missing preference returns `None`.
- Reading a preference does not require administrative authorization.
- The current registration function does not validate the supplied asset against the supported-asset whitelist.
- Settlement execution separately enforces escrow authorization and supported-pair checks.

## 10. Related Documentation

- [Settlement Contract Overview and Initialization](../initialization/overview.md)
- [Supported Asset Pairs Storage](../supported-assets/overview.md)
- [Router and Escrow Contract Wiring](../router-wiring/overview.md)
- [Smart Contract Architecture](../../architecture/smart-contract-architecture.md)

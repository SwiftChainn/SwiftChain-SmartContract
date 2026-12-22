
# Supported Asset Pairs Storage

## 1. Overview

The SwiftChain settlement contract maintains an asset whitelist and a supported asset-pair registry.

These mechanisms determine which assets and asset combinations can participate in cross-border settlement operations.

The implementation is located in:

`contracts/settlement_contract/lib.rs`

Two separate validation mechanisms are provided:

1. Supported asset validation through `is_supported`.
2. Supported asset-pair validation through `is_supported_asset_pair`.

These functions serve different purposes.

## 2. SupportedAsset Enumeration

The contract defines the following asset enumeration:

```rust
pub enum SupportedAsset {
    Xlm,
    Usdc,
    Ngnc,
    Kes,
}
```

| Asset | Variant | Description |
|---|---|---|
| Stellar Lumens | `Xlm` | Native Stellar asset. |
| USD Coin | `Usdc` | USD-denominated stablecoin. |
| Nigerian Naira Coin | `Ngnc` | Nigerian Naira-denominated asset. |
| Kenyan Shilling | `Kes` | Kenyan Shilling-denominated asset. |

These variants are represented internally by the `SupportedAsset` contract type.

The `asset_key` helper maps each enum variant to its corresponding storage key.

## 3. Individual Asset Whitelist

The administrator enables or disables an asset using:

```rust
pub fn set_supported_asset(
    env: Env,
    admin: Address,
    asset: SupportedAsset,
    supported: bool
)
```

### Parameters

| Parameter | Description |
|---|---|
| `env` | Soroban execution environment. |
| `admin` | Administrator address. |
| `asset` | Asset enumeration to configure. |
| `supported` | Whether the asset should be enabled. |

### Authorization

The function requires:

```rust
admin.require_auth();
require_admin(&env, &admin);
```

The first statement verifies the administrator's authorization.

The second verifies that the supplied address matches the administrator stored during initialization.

### Storage

Individual asset flags are stored in instance storage.

The corresponding keys are:

- `DataKey::Xlm`
- `DataKey::Usdc`
- `DataKey::Ngnc`
- `DataKey::Kes`

The initial value for each asset is `false`.

## 4. Supported Asset-Pair Configuration

The administrator configures supported source and destination asset combinations through:

```rust
pub fn set_supported_asset_pair(
    env: Env,
    admin: Address,
    source_asset: Address,
    destination_asset: Address,
    supported: bool
)
```

### Parameters

| Parameter | Description |
|---|---|
| `env` | Soroban execution environment. |
| `admin` | Administrator address. |
| `source_asset` | Address of the asset being exchanged. |
| `destination_asset` | Address of the requested output asset. |
| `supported` | Whether the pair should be enabled. |

### Authorization

The setter requires administrator authorization and verifies the stored administrator address.

### Storage mechanism

Asset pairs are stored in persistent storage using:

```rust
DataKey::AssetPair(source_asset, destination_asset)
```

When `supported` is `true`, the contract stores the pair:

```rust
env.storage().persistent().set(&key, &true);
```

When `supported` is `false`, the pair is removed:

```rust
env.storage().persistent().remove(&key);
```

### Identical asset addresses

The setter rejects identical source and destination addresses using:

```rust
SettlementError::UnsupportedAssetPair
```

This prevents registering a redundant swap pair.

## 5. Checking Supported Asset Pairs

The contract exposes:

```rust
pub fn is_supported_asset_pair(
    env: Env,
    source_asset: Address,
    destination_asset: Address,
) -> bool
```

This function checks whether a specific asset pair exists in persistent storage.

### Validation behavior

1. If the source and destination addresses are identical, it returns `true`.
2. Otherwise, it constructs the corresponding `AssetPair` storage key.
3. It checks persistent storage for that key.
4. It returns `true` if the pair is enabled.
5. It returns `false` if the pair has not been registered.

The function does not require administrator authorization because it is a read-only operation.

### Directional pairs

The pair key contains both addresses in their supplied order.

For example:

```text
USDC -> NGNC
NGNC -> USDC
```

These are two different storage entries.

Enabling one direction does not automatically enable the reverse direction.

Both directions must be registered separately if both are required.

## 6. Checking Individual Asset Support

The contract also exposes:

```rust
pub fn is_supported(
    env: Env,
    asset: SupportedAsset
) -> bool
```

This function checks the enabled flag for an individual asset.

For example:

```rust
is_supported(SupportedAsset::Usdc)
```

Returns:

- `true` when USDC has been enabled.
- `false` when USDC has not been enabled.

The function reads instance storage through the corresponding asset key.

Unlike `is_supported_asset_pair`, it does not accept token contract addresses.

## 7. How Settlement Uses Pair Validation

The settlement contract uses supported-pair validation when performing cross-asset operations.

The internal helper is:

```rust
require_supported_pair(
    env,
    source_asset,
    destination_asset
)
```

For different asset addresses, the helper checks the registered pair.

If the pair is not enabled, it raises:

```rust
SettlementError::UnsupportedAssetPair
```

The following operations rely on this validation:

- `calculate_swap_estimate`
- `execute_settlement_swap`

The validation prevents swaps involving unregistered asset combinations.

For identical asset addresses, the helper permits the operation without requiring a registered pair.

## 8. Example Configuration

Consider a deployment that supports USDC-to-NGNC settlement.

The administrator can enable the individual assets:

```rust
client.set_supported_asset(
    &admin,
    &SupportedAsset::Usdc,
    &true
);

client.set_supported_asset(
    &admin,
    &SupportedAsset::Ngnc,
    &true
);
```

The administrator can then enable the corresponding token-address pair:

```rust
client.set_supported_asset_pair(
    &admin,
    &usdc_address,
    &ngnc_address,
    &true
);
```

The pair can be checked using:

```rust
let supported = client.is_supported_asset_pair(
    &usdc_address,
    &ngnc_address
);
```

Individual asset support can be checked using:

```rust
let usdc_enabled = client.is_supported(
    &SupportedAsset::Usdc
);
```

These checks should not be treated as interchangeable.

## 9. Important Implementation Distinction

The individual asset whitelist and the asset-pair registry are separate storage mechanisms.

Enabling USDC through `set_supported_asset` does not automatically register every possible USDC trading pair.

Similarly, registering a token-address pair does not automatically enable the corresponding `SupportedAsset` enum variants.

Both configurations should be maintained according to the deployment's settlement requirements.

## 10. Related Documentation

- [Settlement Contract Overview and Initialization](../initialization/overview.md)
- [Router and Escrow Contract Wiring](../router-wiring/overview.md)
- [Driver Payout Preferences](../driver-preference/overview.md)
- [Smart Contract Architecture](../../architecture/smart-contract-architecture.md)

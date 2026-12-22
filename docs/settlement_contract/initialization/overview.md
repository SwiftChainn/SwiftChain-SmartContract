
# Settlement Contract Overview and Initialization

## 1. Overview

The `settlement_contract` manages cross-border asset settlement within the SwiftChain logistics ecosystem.

It enables the platform to support different payout assets, configure decentralized exchange (DEX) routing, connect the escrow contract, and apply platform foreign exchange (FX) fees during settlement.

The contract is implemented using Rust and the Stellar Soroban SDK.

**Source:** `contracts/settlement_contract/lib.rs`

## 2. Contract Initialization

The settlement contract is initialized through the `init` function:

```rust
pub fn init(env: Env, admin: Address)
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban execution environment. |
| `admin` | `Address` | Initial administrator address. |

The administrator address is stored in instance storage using `DataKey::Admin`.

### Initialization behavior

During initialization, the contract:

1. Checks whether an administrator has already been registered.
2. Rejects repeated initialization.
3. Stores the administrator address.
4. Initializes the supported-asset flags to `false`.

The initial supported assets are:

- XLM
- USDC
- NGNC
- KES

All four assets must be explicitly enabled by the administrator before they are considered supported.

### Initialization protection

The contract uses `SettlementError::AlreadyInitialized` to prevent repeated initialization.

The administrator can subsequently be retrieved using:

```rust
get_admin(env: Env) -> Address
```

If the contract has not been initialized, the function returns `SettlementError::NotInitialized`.

## 3. Storage Configuration

The settlement contract uses two Soroban storage categories.

### Instance storage

Instance storage holds contract-wide configuration.

The relevant `DataKey` entries include:

| Storage key | Purpose |
|---|---|
| `Admin` | Administrator address. |
| `Router` | Configured DEX router address. |
| `EscrowContract` | Connected escrow contract address. |
| `Xlm` | XLM support flag. |
| `Usdc` | USDC support flag. |
| `Ngnc` | NGNC support flag. |
| `Kes` | KES support flag. |
| `PlatformFeeBps` | Platform FX fee in basis points. |

### Persistent storage

Persistent storage holds configuration associated with individual asset pairs and drivers.

| Storage key | Purpose |
|---|---|
| `AssetPair(Address, Address)` | Supported source and destination asset pair. |
| `DriverPreference(Address)` | Preferred payout asset associated with a driver. |

The distinction allows contract-wide settings to remain separate from individual asset-pair and driver configuration.

## 4. Router Configuration

The administrator configures the DEX router through:

```rust
set_router(env, admin, router)
```

The configured router address is stored under `DataKey::Router`.

The current router address can be retrieved through:

```rust
get_router(env) -> Address
```

The router is used by settlement operations to estimate exchange rates and execute asset swaps.

An unconfigured router causes operations requiring router access to fail with `SettlementError::NotInitialized`.

See [Router and Escrow Contract Wiring](../router-wiring/overview.md).

## 5. Escrow Contract Configuration

The administrator connects the escrow contract through:

```rust
set_escrow_contract(env, admin, escrow_contract)
```

The address is stored under `DataKey::EscrowContract`.

The configured address can be retrieved using:

```rust
get_escrow_contract(env) -> Address
```

The escrow address is particularly important because settlement execution is restricted to the configured escrow contract.

The `execute_settlement_swap` function verifies the caller against the stored escrow address before processing a settlement.

This prevents unauthorized contracts or external accounts from invoking the escrow settlement operation.

## 6. Platform FX Fee Storage

The platform FX fee is configured using:

```rust
set_platform_fee_bps(env, admin, fee_bps)
```

The fee is represented in basis points (BPS).

| Fee | Basis points |
|---|---:|
| 0.01% | 1 |
| 0.10% | 10 |
| 0.50% | 50 |
| 1.00% | 100 |
| 5.00% | 500 |
| 10.00% | 1,000 |

The maximum permitted fee is 1,000 BPS (10%).

The contract rejects values above this limit using `SettlementError::InvalidAmount`.

The configured fee is stored in instance storage under:

```rust
DataKey::PlatformFeeBps
```

The current fee can be retrieved using:

```rust
get_platform_fee_bps(env) -> u32
```

If no fee has been configured, the getter returns `0`.

### Fee calculation

The fee is calculated using:

```rust
let fee: i128 = (amount_in * fee_bps as i128) / 10000;
let net = amount_in - fee;
```

For example, if the settlement amount is 10,000 units and the platform fee is 100 BPS:

- Gross amount: 10,000
- Platform fee: 100
- Net settlement amount: 9,900

The fee is transferred to the configured administrator address.

For cross-asset swaps, the fee is calculated against the resulting output amount.

## 7. Initialization and Configuration Sequence

A typical deployment configuration follows this order:

1. Deploy the settlement contract.
2. Invoke `init` with the administrator address.
3. Enable the required supported assets.
4. Configure supported asset pairs.
5. Configure the DEX router address.
6. Configure the escrow contract address.
7. Configure the platform FX fee.
8. Verify the stored configuration using the corresponding getter functions.

The administrator must authorize administrative configuration operations.

## 8. Security Considerations

- Initialization can only happen once.
- Administrative setters require administrator authorization.
- Administrative operations verify the stored administrator address.
- Settlement execution verifies the configured escrow contract.
- Unsupported asset pairs are rejected during cross-asset settlement.
- Platform FX fees cannot exceed 10%.
- Missing router and escrow configuration prevents operations requiring those addresses.

## 9. Related Documentation

- [Supported Asset Pairs Storage](../supported-assets/overview.md)
- [Router and Escrow Contract Wiring](../router-wiring/overview.md)
- [Driver Payout Preferences](../driver-preference/overview.md)
- [Smart Contract Architecture](../../architecture/smart-contract-architecture.md)

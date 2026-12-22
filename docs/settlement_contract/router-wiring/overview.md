
# Router and Escrow Contract Wiring

## 1. Overview

The settlement contract integrates with two important external contract components:

1. A decentralized exchange (DEX) router.
2. The SwiftChain escrow contract.

The router handles asset exchange operations, while the escrow contract is authorized to initiate settlement execution.

The implementation is located in:

`contracts/settlement_contract/lib.rs`

## 2. Router Configuration

The DEX router address is configured using:

```rust
pub fn set_router(
    env: Env,
    admin: Address,
    router: Address
)
```

### Parameters

| Parameter | Description |
|---|---|
| `env` | Soroban execution environment. |
| `admin` | Administrator address. |
| `router` | DEX router contract address. |

### Authorization

The function requires:

```rust
admin.require_auth();
require_admin(&env, &admin);
```

Only the configured administrator can update the router address.

### Storage

The router address is stored in instance storage:

```rust
DataKey::Router
```

The setter replaces the existing address when called again by an authorized administrator.

## 3. Retrieving the Router Address

The configured router can be retrieved through:

```rust
pub fn get_router(env: Env) -> Address
```

The function returns the stored router address.

If no router has been configured, it raises:

```rust
SettlementError::NotInitialized
```

The getter is read-only and does not require administrator authorization.

## 4. Router Interface

The settlement contract interacts with the configured router through two contract methods.

### Quote operation

```rust
quote_exact_input
```

The settlement contract supplies:

- The source-to-destination asset path.
- The input amount.

The router returns the estimated output amount.

The settlement contract uses this estimate when calculating whether a proposed settlement meets the requested minimum output.

### Swap operation

```rust
swap_exact_tokens_for_tokens
```

The settlement contract supplies:

- The caller/contract address.
- The recipient address used by the router.
- The asset path.
- The input amount.
- The minimum output amount.

The router executes the exchange and returns the resulting output amount.

The settlement contract subsequently calculates the platform fee and transfers the net amount to the intended recipient.

## 5. Asset Path Construction

The settlement contract constructs a two-address swap path:

```rust
fn pair_path(
    env: &Env,
    source_asset: Address,
    destination_asset: Address
) -> Vec<Address>
```

The path contains:

1. Source asset address.
2. Destination asset address.

This path is supplied to the router for quote and swap operations.

## 6. Mock Router vs Production Router

The settlement contract contains a `MockRouter` implementation inside its test module.

It is intended for contract testing.

The mock router provides:

- `set_rate`
- `quote_exact_input`
- `set_fail_swap`
- `swap_exact_tokens_for_tokens`

The configurable rate allows tests to simulate different exchange rates.

The failure flag allows tests to exercise fallback behavior.

### Production configuration

The production router address is not hardcoded in the settlement contract.

Instead, the administrator supplies the router address through `set_router`.

This means deployment configuration determines which router implementation the settlement contract interacts with.

A production deployment must use a router contract that implements the expected interface.

The mock router should not be used as a production DEX integration.

## 7. Escrow Contract Configuration

The escrow contract address is configured using:

```rust
pub fn set_escrow_contract(
    env: Env,
    admin: Address,
    escrow_contract: Address
)
```

### Authorization

The function requires administrator authorization and verifies the stored administrator address.

### Storage

The address is stored under:

```rust
DataKey::EscrowContract
```

The configured address can be retrieved through:

```rust
pub fn get_escrow_contract(env: Env) -> Address
```

If the address has not been configured, the getter raises `SettlementError::NotInitialized`.

## 8. Escrow Authorization

The settlement contract uses an internal authorization check:

```rust
fn require_escrow_contract(
    env: &Env,
    caller: &Address
)
```

The helper retrieves the configured escrow address and compares it against the supplied caller address.

If the addresses do not match, the contract raises:

```rust
SettlementError::Unauthorized
```

The settlement execution function also requires caller authorization:

```rust
caller.require_auth();
```

This ensures that settlement execution is restricted to the configured escrow contract.

## 9. Settlement Execution Flow

The `execute_settlement_swap` function coordinates escrow and router interaction.

The general flow is:

1. The escrow contract invokes the settlement contract.
2. The settlement contract verifies the caller's authorization.
3. The caller is checked against the configured escrow address.
4. The input amount is validated.
5. The configured platform fee is retrieved.
6. The supported asset pair is validated when a cross-asset swap is required.
7. The router is queried for an estimated output.
8. The minimum output requirement is checked.
9. The source tokens are transferred to the settlement contract.
10. The settlement contract approves the router to spend the required input amount.
11. The router executes the swap.
12. The platform fee is deducted from the output amount.
13. The net settlement amount is transferred to the recipient.

For identical source and destination assets, the contract skips the DEX swap and processes the payout directly.

## 10. Slippage and Fallback Behavior

The settlement contract protects settlement operations using `min_amount_out`.

If the estimated output is below the requested minimum, the operation raises:

```rust
SettlementError::SlippageExceeded
```

The router's returned amount is also checked against the minimum output.

The implementation contains a fallback path that attempts to pay out the original asset when the router returns an amount below the minimum.

The fallback applies the platform fee to the original input amount.

## 11. Deployment Configuration Checklist

Before enabling settlement operations, deployment administrators should verify:

- The settlement contract has been initialized.
- The router address has been configured.
- The escrow contract address has been configured.
- The router implements the required quote and swap methods.
- The required asset pairs have been enabled.
- The relevant token contracts are valid.
- The escrow contract is configured to invoke the settlement contract correctly.

The router and escrow addresses should be verified against the intended deployment network.

The repository does not hardcode separate production and mock router addresses in the settlement contract. The configured address determines the actual router integration.

## 12. Related Documentation

- [Settlement Contract Overview and Initialization](../initialization/overview.md)
- [Supported Asset Pairs Storage](../supported-assets/overview.md)
- [Driver Payout Preferences](../driver-preference/overview.md)
- [Smart Contract Architecture](../../architecture/smart-contract-architecture.md)

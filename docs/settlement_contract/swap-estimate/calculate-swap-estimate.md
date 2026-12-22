
# Calculate Swap Estimate

## Overview

The `calculate_swap_estimate` function provides an off-chain-friendly quote for converting one supported asset into another through the configured settlement router.

It allows frontend applications, wallets, and other off-chain integrations to retrieve an estimated output amount before requesting an actual settlement swap.

The function is read-only with respect to settlement state. It does not transfer tokens, execute a swap, charge platform fees, or modify driver preferences.

## Function Signature

```rust
pub fn calculate_swap_estimate(
    env: Env,
    source_asset: Address,
    destination_asset: Address,
    amount_in: i128,
) -> i128
```

## Input Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban execution environment. |
| `source_asset` | `Address` | Contract address of the asset being exchanged. |
| `destination_asset` | `Address` | Contract address of the asset expected in return. |
| `amount_in` | `i128` | Amount of the source asset to exchange in its smallest token unit. |

### Amount Requirements

The input amount must be greater than zero.

If `amount_in` is zero or negative, the contract raises:

`SettlementError::InvalidAmount`

The amount must be supplied in the token's smallest denomination. Integrations should account for the source token's decimals when converting human-readable amounts into contract units.

## Quote Calculation

The function follows these steps:

1. Validates that `amount_in` is positive.
2. Checks whether the source and destination assets are identical.
3. If both assets are identical, returns `amount_in` without invoking the router.
4. For different assets, verifies that the asset pair is registered as supported.
5. Retrieves the configured router address.
6. Constructs a two-asset swap path.
7. Invokes the router's `quote_exact_input` function.
8. Returns the amount supplied by the router.

The router invocation uses:

- Function: `quote_exact_input`
- Path: `[source_asset, destination_asset]`
- Input: `amount_in`

The router is responsible for determining the estimated output based on its available liquidity and pricing mechanism.

## Return Value

The function returns an `i128` representing the estimated destination-asset output.

The returned value:

- Represents the router's quoted output for the specified input.
- Is denominated in the destination asset's smallest unit.
- Is a gross estimate before platform fees.
- Is not a guarantee of the amount ultimately received.
- Does not reserve liquidity or execute a token transfer.

For identical source and destination assets, the returned value is equal to `amount_in`.

## Supported Asset Pair Validation

For different assets, the function checks the persistent storage entry associated with:

`DataKey::AssetPair(source_asset, destination_asset)`

If the pair has not been registered as supported, the contract raises:

`SettlementError::UnsupportedAssetPair`

The registered pair is directional. Supporting A → B does not automatically establish support for B → A.

## Error Conditions

| Condition | Contract behaviour |
|---|---|
| Input amount is zero or negative | Raises `InvalidAmount`. |
| Different assets with an unsupported pair | Raises `UnsupportedAssetPair`. |
| Router is not configured | Raises `NotInitialized`. |
| Router invocation fails | The invocation error propagates. |
| Identical source and destination assets | Returns the input amount directly. |

## Off-Chain UI Integration

Frontend applications should call `calculate_swap_estimate` before initiating `execute_settlement_swap`.

A typical integration flow is:

1. Obtain the user's source asset and preferred destination asset.
2. Convert the requested amount into the source token's smallest unit.
3. Invoke `calculate_swap_estimate`.
4. Display the returned estimate in the destination asset.
5. Allow the user to review the expected conversion.
6. Determine an appropriate minimum acceptable output.
7. Submit the settlement execution request through the authorized integration.

The frontend should not treat the estimate as a guaranteed execution result.

### Example

Suppose a user requests a conversion of 1,000 units of Asset A into Asset B.

The router returns an estimated output of 950 units.

The frontend can display:

| Field | Example |
|---|---:|
| Source amount | 1,000 Asset A |
| Estimated output | 950 Asset B |
| Platform fee included | No |
| Swap executed | No |

These values are illustrative, not fixed contract rates.

## Relationship With Settlement Execution

`calculate_swap_estimate` is a quoting function.

`execute_settlement_swap` is the function responsible for performing the actual conversion and distributing the resulting tokens.

An estimate should therefore be retrieved before execution, and the minimum acceptable output should be enforced by the execution flow.

The estimate may become outdated if market conditions or router liquidity change between the quote and execution transactions.

## Implementation Reference

Source implementation:

- `contracts/settlement_contract/lib.rs`
- `SettlementContract::calculate_swap_estimate`
- `SettlementContract::execute_settlement_swap`

Architecture reference:

- `docs/architecture/smart-contract-architecture.md`

The settlement contract integrates with a Soroban-compatible router to facilitate asset conversion during escrow settlement.

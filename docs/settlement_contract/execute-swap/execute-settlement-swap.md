
# Execute Settlement Swap

## Overview

The `execute_settlement_swap` function performs the settlement conversion between two Stellar assets through the configured Soroban-compatible router.

It is designed to support escrow settlement where the asset originally deposited may differ from the asset preferred by the recipient.

The function validates the caller, checks the requested amount and minimum output, interacts with the configured router when a cross-asset conversion is necessary, and distributes the resulting tokens.

## Function Signature

```rust
pub fn execute_settlement_swap(
    env: Env,
    caller: Address,
    source_asset: Address,
    destination_asset: Address,
    recipient: Address,
    amount_in: i128,
    min_amount_out: i128,
) -> i128
```

## Input Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban execution environment. |
| `caller` | `Address` | Authorized escrow contract invoking settlement. |
| `source_asset` | `Address` | Token contract address of the asset being spent. |
| `destination_asset` | `Address` | Token contract address of the requested output asset. |
| `recipient` | `Address` | Address receiving the settlement payout. |
| `amount_in` | `i128` | Amount of source tokens to exchange. |
| `min_amount_out` | `i128` | Minimum acceptable output supplied by the caller. |

All token amounts use the respective asset's smallest denomination.

## Caller Authentication

The function first requires authorization from the caller:

```rust
caller.require_auth();
```

It then verifies that the caller matches the escrow contract address configured in settlement storage.

This check is performed by:

```rust
require_escrow_contract(&env, &caller);
```

If the caller is not the configured escrow contract, the function raises:

`SettlementError::Unauthorized`

Therefore, an arbitrary external account cannot directly invoke settlement execution as an authorized escrow caller.

## Input Validation

The function validates the following conditions:

1. The caller must authorize the transaction.
2. The caller must match the configured escrow contract.
3. `amount_in` must be greater than zero.
4. `min_amount_out` must not be negative.

Invalid input amounts raise:

`SettlementError::InvalidAmount`

## Settlement Execution Flow

### Step 1: Retrieve Settlement Configuration

The contract retrieves:

- The configured platform fee.
- The administrator address.
- The configured router when a cross-asset conversion is required.

An uninitialized settlement contract raises:

`SettlementError::NotInitialized`

### Step 2: Check Whether the Assets Are Identical

If:

```rust
source_asset == destination_asset
```

the contract does not invoke the router.

Instead, it:

1. Checks that `amount_in` is at least `min_amount_out`.
2. Calculates the platform fee.
3. Transfers the net amount to the recipient.
4. Transfers the fee to the administrator when the fee is greater than zero.
5. Returns the net amount.

The minimum-output comparison occurs before the platform fee deduction in this branch.

### Step 3: Validate the Asset Pair

For different assets, the contract checks whether the requested directional pair is supported.

Unsupported pairs raise:

`SettlementError::UnsupportedAssetPair`

### Step 4: Calculate the Estimated Output

The contract invokes:

```rust
Self::calculate_swap_estimate(
    env.clone(),
    source_asset.clone(),
    destination_asset.clone(),
    amount_in,
);
```

This retrieves the router's estimated output.

If the estimated output is lower than `min_amount_out`, execution stops with:

`SettlementError::SlippageExceeded`

### Step 5: Transfer Source Tokens Into the Settlement Contract

The settlement contract obtains its own contract address and transfers the requested source amount from the escrow caller into its own address.

The transfer is performed through the source token client.

### Step 6: Approve Router Spending

The settlement contract approves the configured router to spend the source tokens.

The approval includes:

- Settlement contract as token owner.
- Configured router as spender.
- `amount_in` as the approved amount.
- An expiration ledger sequence based on the current ledger sequence plus 100.

### Step 7: Invoke the Router

The contract constructs the path:

```rust
[source_asset, destination_asset]
```

It then invokes:

```rust
swap_exact_tokens_for_tokens
```

The router receives:

| Argument | Meaning |
|---|---|
| Settlement contract address | Router caller parameter. |
| Settlement contract address | Router recipient parameter. |
| Asset path | Source and destination token addresses. |
| `amount_in` | Source token amount. |
| `min_amount_out` | Minimum requested output. |

The router returns an `i128` output amount.

The router is expected to deliver the destination tokens to the settlement contract before the final payout is distributed.

### Step 8: Validate the Router Output

The contract checks the actual returned amount against `min_amount_out`.

If the returned amount is below the requested minimum, the current implementation attempts to pay the recipient in the original source asset instead.

This fallback uses the original input amount after applying the platform fee.

It is important to distinguish this fallback from a successful destination-asset swap.

### Step 9: Distribute the Destination Asset

When the router returns an acceptable amount:

1. The platform fee is calculated against the gross output.
2. The net destination amount is transferred to the recipient.
3. The platform fee is transferred to the administrator when applicable.
4. A settlement execution event is published.

The event is named:

`settlement_swap_executed`

Its published values include:

- Caller.
- Recipient.
- Input amount.
- Net output amount.

## Platform Fee Calculation

The platform fee is stored in basis points.

The calculation is:

```rust
fee = (amount * fee_bps) / 10000;
net = amount - fee;
```

One basis point represents 0.01%.

The contract restricts the configurable platform fee to a maximum of 1,000 basis points (10%).

The fee is deducted from the output asset in a successful cross-asset conversion.

For a same-asset payout or original-asset fallback, the fee is deducted from the source asset.

## Return Value

The function returns an `i128` representing the net amount transferred to the recipient.

The return value is therefore not necessarily equal to the router's gross output.

For successful cross-asset swaps:

`returned_amount = gross_destination_output - platform_fee`

For same-asset payouts:

`returned_amount = amount_in - platform_fee`

For the original-asset fallback:

`returned_amount = amount_in - platform_fee`

The returned amount is denominated in the asset actually transferred to the recipient.

## Execution Errors

| Condition | Contract behaviour |
|---|---|
| Unauthorized caller | Raises `Unauthorized`. |
| Uninitialized settlement configuration | Raises `NotInitialized`. |
| Zero or negative input | Raises `InvalidAmount`. |
| Negative minimum output | Raises `InvalidAmount`. |
| Unsupported cross-asset pair | Raises `UnsupportedAssetPair`. |
| Estimated output below minimum | Raises `SlippageExceeded`. |
| Router invocation failure | Invocation error propagates. |
| Router returns output below minimum | Attempts original-asset fallback. |

## Integration Guidance

The escrow integration should:

1. Identify the source asset and recipient's preferred asset.
2. Retrieve a current estimate using `calculate_swap_estimate`.
3. Calculate an acceptable minimum output.
4. Invoke `execute_settlement_swap` using the authorized escrow contract.
5. Inspect the returned net amount.
6. Account for the possibility of original-asset fallback.

Integrations should not assume that every successful function return represents receipt of the destination asset. In particular, the fallback path returns the net source-asset amount.

## Implementation Reference

Source implementation:

- `contracts/settlement_contract/lib.rs`
- `SettlementContract::execute_settlement_swap`
- `SettlementContract::calculate_swap_estimate`

Architecture reference:

- `docs/architecture/smart-contract-architecture.md`

The settlement contract provides the asset conversion layer used during escrow payout processing.

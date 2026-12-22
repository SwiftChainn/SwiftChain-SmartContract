
# Settlement Swap Slippage Protection

## Overview

Slippage protection helps prevent a settlement swap from proceeding when the expected output is below the minimum amount accepted by the caller.

The settlement contract implements this safeguard through the `min_amount_out` parameter in:

`execute_settlement_swap`

The parameter represents the minimum acceptable output supplied by the authorized escrow caller.

It is used alongside the router quote and the router's actual swap result.

## Minimum Output Parameter

The relevant function parameter is:

```rust
min_amount_out: i128
```

It represents the minimum acceptable output in the destination asset's smallest denomination for a cross-asset conversion.

For identical source and destination assets, it represents the minimum amount expected from the same-asset payout.

The contract rejects negative values:

```rust
if min_amount_out < 0 {
    panic_with_error!(&env, SettlementError::InvalidAmount);
}
```

A zero minimum is permitted.

## Slippage Validation Process

The contract performs slippage checks at different stages depending on the settlement path.

### 1. Same-Asset Payout

When the source and destination assets are identical, the contract compares:

```rust
amount_in < min_amount_out
```

If the input amount is below the requested minimum, the contract raises:

`SettlementError::SlippageExceeded`

If the check passes, the platform fee is deducted and the net amount is transferred.

Important: the minimum comparison occurs before the platform fee deduction. Therefore, the final net amount can be lower than `min_amount_out` when a non-zero platform fee applies.

### 2. Cross-Asset Estimate Validation

For different assets, the contract first obtains an estimate using:

`calculate_swap_estimate`

The estimated output is compared against `min_amount_out`.

Conceptually:

```rust
if estimated_amount_out < min_amount_out {
    panic_with_error!(&env, SettlementError::SlippageExceeded);
}
```

If the estimate is below the minimum, the swap is rejected before source tokens are transferred into the settlement contract.

### 3. Router-Level Minimum Output

The contract passes `min_amount_out` to the router's:

`swap_exact_tokens_for_tokens`

This allows the router to apply its own minimum-output protection during the actual swap.

The router receives the requested minimum as part of the execution arguments.

### 4. Post-Execution Output Validation

After the router returns its output, the settlement contract performs another comparison:

```rust
if amount_out < min_amount_out {
    // Original-asset fallback
}
```

In the current implementation, this condition does not explicitly raise `SlippageExceeded`.

Instead, the contract attempts to distribute the original source asset to the recipient after deducting the platform fee.

This distinction is important when interpreting the settlement result.

## Understanding the Worst-Case Output

The minimum output defines the lowest acceptable gross destination-asset amount for the cross-asset swap path.

For example:

| Parameter | Example |
|---|---:|
| Source amount | 1,000 |
| Estimated destination output | 950 |
| Minimum acceptable output | 900 |
| Estimated output | Acceptable |

The estimate passes because:

`950 >= 900`

However, the final output can differ from the estimate because market prices and available liquidity may change between quoting and execution.

These values are illustrative.

## Excessive Slippage

Consider a situation where the router quote is 950 units, but the minimum requested output is 970 units.

The contract evaluates:

`950 < 970`

The comparison is true, so the contract raises:

`SettlementError::SlippageExceeded`

The swap does not proceed through the normal cross-asset execution path.

This protects the escrow settlement from proceeding when the quoted output is already below the caller's accepted threshold.

## Original-Asset Fallback Behaviour

The current settlement implementation includes a fallback when the router returns an output below the requested minimum.

Rather than explicitly reverting at this post-execution check, the contract attempts to return the original source asset to the recipient.

The fallback:

1. Calculates the platform fee using the original input amount.
2. Transfers the net source asset to the recipient.
3. Transfers the fee to the administrator when applicable.
4. Returns the net source-asset amount.

Consequently, a successful function return after fallback must not be interpreted as a successful destination-asset conversion.

A router invocation that itself fails may propagate an invocation error instead; the contract does not implement a general-purpose catch mechanism for router errors.

## Platform Fee Considerations

The platform fee is deducted after the relevant minimum-output comparison.

For a successful cross-asset conversion:

```rust
fee = (amount_out * fee_bps) / 10000;
net = amount_out - fee;
```

Therefore, the recipient receives the net amount rather than the gross router output.

The same-asset branch also checks the minimum before fee deduction.

Off-chain applications should clearly distinguish:

- Estimated gross output.
- Minimum acceptable gross output.
- Platform fee.
- Expected net recipient amount.

## Off-Chain Integration Recommendations

Applications integrating with the settlement contract should:

1. Retrieve a fresh estimate before settlement execution.
2. Determine an appropriate minimum output based on the estimate and the application's slippage policy.
3. Pass the minimum as `min_amount_out`.
4. Avoid assuming that an estimate is guaranteed.
5. Account for platform fees when displaying the expected recipient amount.
6. Inspect the actual settlement outcome.
7. Distinguish destination-asset execution from original-asset fallback.

The minimum-output parameter should be calculated using the destination asset's smallest denomination for cross-asset swaps.

The frontend should not rely on a hardcoded minimum output for every transaction.

## Security and Behaviour Considerations

Slippage protection reduces exposure to unfavourable price changes, but it does not independently guarantee a particular exchange rate.

Its effectiveness depends on:

- The accuracy and freshness of the router quote.
- The router's minimum-output enforcement.
- The minimum output supplied by the authorized caller.
- The correctness of the actual router return value.
- The platform fee applied after the comparison.

The current implementation's fallback behaviour should also be considered by any integration that expects excessive slippage to always result in a reverted transaction.

A future implementation that requires strict revert-on-excessive-slippage semantics should replace the post-router original-asset fallback with an explicit `SettlementError::SlippageExceeded` failure, subject to the desired escrow refund and recovery design.

## Implementation Reference

Source implementation:

- `contracts/settlement_contract/lib.rs`
- `SettlementContract::execute_settlement_swap`
- `SettlementContract::calculate_swap_estimate`
- `SettlementError::SlippageExceeded`

Architecture reference:

- `docs/architecture/smart-contract-architecture.md`

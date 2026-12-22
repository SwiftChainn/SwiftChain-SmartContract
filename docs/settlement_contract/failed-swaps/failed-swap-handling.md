
# Failed Swap Handling

## Overview

The SwiftChain settlement contract supports cross-asset payouts through a configured Soroban AMM router.

When a driver prefers to receive an asset different from the original escrow payment asset, the settlement contract attempts to exchange the original asset for the preferred asset.

The settlement implementation includes a fallback path that pays the recipient in the original asset when the router returns an output amount below the required minimum.

The relevant implementation is located in:

- `contracts/settlement_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`

The main functions involved are:

- `execute_settlement_swap`
- `calculate_swap_estimate`
- `payout_original_asset`
- `MockRouter::set_fail_swap`
- `MockRouter::swap_exact_tokens_for_tokens`

## 1. Swap Failure Detection

The settlement contract executes a swap through the configured router using the Soroban `invoke_contract` mechanism.

Before executing the swap, the contract:

1. Validates that the caller is the configured escrow contract.
2. Validates that the input amount is positive.
3. Checks the minimum acceptable output amount.
4. Verifies that the source and destination asset pair is supported.
5. Calculates an estimated output using `calculate_swap_estimate`.
6. Transfers the input asset into the settlement contract.
7. Approves the router to spend the input asset.
8. Invokes `swap_exact_tokens_for_tokens`.

The contract compares the returned swap amount against `min_amount_out`.

If the returned amount is lower than the required minimum, the original asset payout fallback is executed.

Conceptually:

```rust
if amount_out < min_amount_out {
    let net = payout_original_asset(
        &env,
        &source_asset,
        &contract_address,
        &recipient,
        &admin,
        amount_in,
        fee_bps,
    );

    return net;
}
```

This fallback prevents a zero or insufficient router output from being treated as a successful preferred-asset payout.

### Important distinction

The current implementation does not catch every possible router execution error.

In particular:

- A router that successfully returns an amount below `min_amount_out` reaches the fallback.
- A router that returns zero reaches the fallback when `min_amount_out` is positive.
- A router invocation that traps or fails at the Soroban execution level is not explicitly caught by the current implementation.
- If the initial estimated output is already below `min_amount_out`, the contract rejects the swap before executing the router call.

Therefore, the fallback should not be interpreted as a guarantee that every AMM liquidity failure or contract execution error will result in an original-asset payout.

## 2. `set_fail_swap` Test Control

The `set_fail_swap` function belongs to the test-only `MockRouter` implementation inside the settlement contract's test module.

It allows tests to simulate a router that cannot produce a usable swap output.

Implementation:

```rust
pub fn set_fail_swap(env: Env, should_fail: bool) {
    env.storage().instance().set(&1u32, &should_fail);
}
```

The mock router stores the failure flag using the instance storage key `1u32`.

When the failure flag is enabled, the mock swap function returns zero:

```rust
let should_fail: bool = env.storage()
    .instance()
    .get(&1u32)
    .unwrap_or(false);

if should_fail {
    return 0;
}
```

This control makes it possible to test the settlement fallback without requiring an actual AMM liquidity failure.

Example test setup:

```rust
MockRouterClient::new(&env, &router_id)
    .set_fail_swap(&true);
```

The test then executes a settlement swap with a positive minimum output requirement.

The returned zero amount triggers the original-asset fallback.

**Note:** `set_fail_swap` is a test utility, not a production settlement administration function.

## 3. Original Asset Payout Fallback

When the router returns an output amount below the required minimum, the settlement contract invokes:

`payout_original_asset`

This helper transfers the original source asset directly to the recipient instead of completing the preferred-asset payout.

The helper calculates the applicable platform FX fee before transferring the funds.

The calculation is:

```rust
let fee: i128 = (amount_in * fee_bps as i128) / 10000;
let net = amount_in - fee;
```

The resulting amounts are distributed as follows:

- Recipient: Original asset amount minus the platform FX fee.
- Admin: Platform FX fee, when greater than zero.

When the configured FX fee is zero, the recipient receives the full original input amount.

This fallback does not convert the funds into the driver's preferred asset.

## 4. Liquidity Failure Guarantees and Limitations

The current implementation provides the following behavior:

| Scenario | Current behavior |
|---|---|
| Router returns sufficient output | Preferred-asset payout proceeds |
| Router returns zero with a positive minimum output | Original-asset fallback |
| Router returns less than the required minimum | Original-asset fallback |
| Estimated output is below the minimum | Swap rejected before router execution |
| Router invocation traps or fails | No explicit fallback handler |
| Same source and destination asset | Direct payout without AMM execution |

The fallback also depends on the settlement contract having sufficient original-asset balance to complete the payout.

Soroban transaction atomicity is important here: if a contract invocation traps, the transaction's state changes are rolled back rather than automatically continuing through the fallback branch.

Consequently, the current code guarantees the fallback for the handled insufficient-return condition, not for arbitrary external contract failures.

## 5. Testing Failed Swaps

The settlement contract includes the test:

`cross_asset_swap_falls_back_to_original_asset_when_router_returns_zero`

This test verifies that:

1. The mock router is configured to return zero.
2. The escrow caller receives authorization to execute settlement.
3. The original source asset is available to the settlement flow.
4. The settlement function executes with a positive minimum output.
5. The recipient receives the original asset.
6. The recipient receives no destination asset.

The test also verifies the returned payout amount.

With the default zero FX fee, the original input amount is returned to the recipient.

## 6. Security Considerations

The failed-swap fallback is designed to preserve the original payment asset when a swap returns an insufficient output.

The implementation relies on:

- Escrow-only settlement authorization.
- Supported asset-pair validation.
- Minimum-output checks.
- Soroban transaction atomicity.
- Correct token balances and transfer authorization.

The mock router is intended for deterministic local testing and does not establish guarantees about the liquidity or reliability of a production AMM.

## Related Source Files

- `contracts/settlement_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

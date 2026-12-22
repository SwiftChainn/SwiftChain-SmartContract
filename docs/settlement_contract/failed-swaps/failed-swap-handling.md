
# Failed Swap Handling

## Overview

The SwiftChain settlement contract supports cross-asset payouts through a configured Soroban AMM router.

When a driver prefers to receive an asset different from the original escrow payment asset, the settlement contract attempts to exchange the original asset for the preferred asset.

The current implementation includes an original-asset fallback when the router returns an amount below the requested minimum output.

The implementation is located in:

- `contracts/settlement_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`

The main functions involved are:

- `execute_settlement_swap`
- `calculate_swap_estimate`
- `payout_original_asset`
- `MockRouter::set_fail_swap`
- `MockRouter::swap_exact_tokens_for_tokens`

## 1. Swap Failure Detection

The settlement contract executes swaps through the configured router using Soroban contract invocation.

Before executing a cross-asset swap, the contract:

1. Validates the caller's authorization.
2. Verifies that the caller is the configured escrow contract.
3. Validates the input amount and minimum output.
4. Checks that the source and destination asset pair is supported.
5. Calculates an estimated output through `calculate_swap_estimate`.
6. Transfers the input asset into the settlement contract.
7. Approves the router to spend the input asset.
8. Invokes `swap_exact_tokens_for_tokens`.

After the router returns an output amount, the contract compares it with `min_amount_out`.

If the returned amount is below the requested minimum, the original-asset fallback is executed.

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

This prevents an insufficient returned amount from being treated as a successful preferred-asset payout when the minimum output requirement is positive.

### Important distinction

The implementation does not explicitly catch all possible router failures.

There are three distinct situations:

- A router successfully returns an amount below a positive minimum: the fallback executes.
- The estimated output is below the requested minimum: execution is rejected before the router swap.
- The router invocation traps or fails at the Soroban execution level: there is no explicit catch-and-fallback handler.

A contract invocation that traps does not automatically continue into the fallback branch.

## 2. `set_fail_swap` Test Control

The `set_fail_swap` function is part of the test-only `MockRouter` implementation inside `contracts/settlement_contract/lib.rs`.

It allows tests to simulate a router that cannot produce a usable swap output.

```rust
pub fn set_fail_swap(
    env: Env,
    should_fail: bool,
) {
    env.storage()
        .instance()
        .set(&1u32, &should_fail);
}
```

The failure flag is stored under the instance storage key `1u32`.

When enabled, the mock router returns zero from `swap_exact_tokens_for_tokens`:

```rust
let should_fail: bool = env.storage()
    .instance()
    .get(&1u32)
    .unwrap_or(false);

if should_fail {
    return 0;
}
```

Example:

```rust
MockRouterClient::new(&env, &router_id)
    .set_fail_swap(&true);
```

This control makes it possible to test the insufficient-output fallback without depending on a live AMM.

**Important:** `set_fail_swap` is a test utility. It is not a production administration function.

## 3. Original Asset Payout Fallback

When the router returns an amount below the requested minimum, the settlement contract invokes:

`payout_original_asset`

This helper transfers the original source asset directly to the recipient.

It calculates the applicable platform FX fee before transferring the funds.

```rust
let fee: i128 = (amount_in * fee_bps as i128) / 10000;
let net = amount_in - fee;
```

The distribution is:

- Recipient: Original input amount minus the platform FX fee.
- Administrator: Platform FX fee, when greater than zero.

When the configured FX fee is zero, the recipient receives the full original input amount.

The fallback does not convert the original asset into the driver's preferred asset.

## 4. Minimum Output and Fallback Conditions

The fallback depends on the comparison:

```rust
amount_out < min_amount_out
```

This condition is important because a zero output is only considered insufficient when the minimum output is greater than zero.

| Router output | Minimum output | Fallback |
|---:|---:|---|
| 950 | 900 | No |
| 500 | 600 | Yes |
| 0 | 1 | Yes |
| 0 | 0 | No |

### Escrow integration limitation

The current escrow contract's `payout_driver` helper invokes `execute_settlement_swap` with a minimum output of zero.

Consequently, when the router returns zero through this integration:

1. The settlement contract evaluates `0 < 0`.
2. The fallback condition is false.
3. The settlement contract can proceed with a zero output.
4. The escrow routing helper returns without executing its direct original-asset payout.
5. The enclosing escrow release flow can continue and mark the escrow as released.

Therefore, the existing fallback test does not establish that a zero-output router response will always trigger fallback during normal escrow release.

A positive minimum output must be supplied for the existing insufficient-output fallback condition to activate.

This is an implementation limitation that should be considered separately from the documentation change.

## 5. Liquidity Failure Guarantees and Limitations

The current implementation provides the following behavior:

| Scenario | Current behavior |
|---|---|
| Router returns sufficient output | Preferred-asset payout proceeds |
| Router returns zero with a positive minimum | Original-asset fallback |
| Router returns less than the minimum | Original-asset fallback |
| Router returns zero with a zero minimum | Fallback is not triggered |
| Estimated output is below minimum | Swap rejected before router execution |
| Router invocation traps | No explicit fallback handler |
| Same source and destination asset | Direct payout without AMM execution |

The fallback also depends on the settlement contract having sufficient original-asset balance to complete the payout.

Soroban transaction atomicity is important: if a contract invocation traps, state changes in the enclosing transaction are rolled back rather than automatically continuing through the fallback branch.

The current implementation therefore provides a fallback for handled insufficient-return conditions, not a universal guarantee against arbitrary AMM liquidity failures or contract execution errors.

## 6. Testing Failed Swaps

The settlement contract contains:

`cross_asset_swap_falls_back_to_original_asset_when_router_returns_zero`

This test verifies that:

1. The mock router is configured to return zero.
2. The escrow caller is authorized.
3. The original source asset is available.
4. The settlement function executes with a positive minimum output.
5. The recipient receives the original asset.
6. The recipient receives no destination asset.

The test uses a positive minimum output, so the zero router response satisfies the fallback condition.

With the default zero FX fee, the recipient receives the full original input amount.

## 7. Security Considerations

The failed-swap fallback is designed to preserve the original payment asset when the router returns an insufficient output.

The implementation relies on:

- Escrow-only settlement authorization.
- Supported asset-pair validation.
- Minimum-output checks.
- Soroban transaction atomicity.
- Correct token balances and transfer authorization.

The mock router provides deterministic local testing but does not establish guarantees about production AMM liquidity or external contract availability.

## Related Source Files

- `contracts/settlement_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

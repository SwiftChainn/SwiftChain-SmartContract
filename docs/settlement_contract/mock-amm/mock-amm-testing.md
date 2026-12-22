
# Mock Soroban AMM for Local Testing

## Overview

The SwiftChain settlement contract includes a test-only mock AMM router to simulate asset conversion during local contract testing.

The mock router is implemented inside the settlement contract's test module:

`contracts/settlement_contract/lib.rs`

It allows tests to simulate:

- Different exchange rates.
- Swap output calculations.
- Successful asset conversions.
- Insufficient swap output.
- Router failure through a configurable test flag.

The mock is designed to provide deterministic testing without requiring a live Soroban AMM deployment.

**Important:** The mock router is defined under `#[cfg(test)]`. It is a testing utility, not a separate production AMM contract.

## 1. Mock Router Structure

The mock contract is declared as:

```rust
#[soroban_contract]
pub struct MockRouter;
```

Its implementation is provided through the Soroban contract implementation macro:

```rust
#[soroban_contractimpl]
impl MockRouter {
    // Mock router functions
}
```

The mock uses Soroban instance storage to maintain its configuration.

Two storage keys are used:

| Storage key | Purpose | Default |
|---|---|---|
| `0u32` | Swap rate in basis points | `10000` |
| `1u32` | Swap failure flag | `false` |

The rate is expressed in basis points, where 10,000 represents a 1:1 conversion rate.

## 2. `set_rate`

The `set_rate` function configures the exchange rate used by the mock router.

Implementation:

```rust
pub fn set_rate(
    env: Env,
    rate_bps: i128,
) {
    env.storage()
        .instance()
        .set(&0u32, &rate_bps);
}
```

The rate is stored under the `0u32` storage key.

Examples:

| Rate | Meaning |
|---:|---|
| 10,000 | 1:1 conversion |
| 9,500 | 0.95x conversion |
| 8,000 | 0.80x conversion |
| 11,000 | 1.10x conversion |

The default rate is 10,000 bps when no rate has been explicitly configured.

The function is used in local tests to simulate different market conditions.

## 3. `quote_exact_input`

The quote function estimates the output amount for a supplied input amount.

Implementation:

```rust
pub fn quote_exact_input(
    env: Env,
    _path: Vec<Address>,
    amount_in: i128,
) -> i128 {
    let rate: i128 = env.storage()
        .instance()
        .get(&0u32)
        .unwrap_or(10000);

    amount_in * rate / 10000
}
```

The calculation is:

```text
amount_out = amount_in * rate_bps / 10000
```

For example:

- Input amount: 1,000 units.
- Configured rate: 9,500 bps.
- Estimated output: 950 units.

The mock quotation allows the settlement contract to perform its minimum-output validation before executing the swap.

The path parameter is included to match the router interface used by the settlement contract.

The mock currently calculates the output using one configured rate rather than maintaining separate liquidity pools for individual asset pairs.

## 4. `set_fail_swap`

The `set_fail_swap` function controls whether the mock router should simulate a failed swap.

Implementation:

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

The failure flag is stored under `1u32`.

When enabled, the mock router's swap function returns zero instead of performing the simulated asset transfer.

Example:

```rust
MockRouterClient::new(&env, &router_id)
    .set_fail_swap(&true);
```

To disable the simulated failure:

```rust
MockRouterClient::new(&env, &router_id)
    .set_fail_swap(&false);
```

This control is useful for verifying the settlement contract's insufficient-output fallback.

It is strictly a test control and is not exposed as a production settlement administration function.

## 5. `swap_exact_tokens_for_tokens`

The mock router implements:

`swap_exact_tokens_for_tokens`

Its signature is:

```rust
pub fn swap_exact_tokens_for_tokens(
    env: Env,
    _caller: Address,
    recipient: Address,
    path: Vec<Address>,
    amount_in: i128,
    _min_amount_out: i128,
) -> i128
```

The function:

1. Retrieves the destination asset from the second element of the supplied path.
2. Checks the configured failure flag.
3. Returns zero when simulated failure is enabled.
4. Retrieves the configured exchange rate.
5. Calculates the output amount.
6. Transfers the destination asset from the mock router's balance to the recipient.
7. Returns the calculated output amount.

The output calculation is:

```rust
let amount_out = amount_in * rate / 10000;
```

The mock uses the destination asset held by its contract address to perform the simulated transfer.

The `_min_amount_out` argument is currently unused by the mock. Minimum-output validation is performed by the settlement contract.

## 6. How the Mock AMM Integrates With Settlement

The settlement contract interacts with the configured router through two contract invocations.

### Step 1: Request a quote

The settlement contract calls:

`quote_exact_input`

This obtains an estimated output amount.

### Step 2: Validate minimum output

The settlement contract compares the estimated output with the requested minimum.

If the estimate is insufficient, the settlement call is rejected before executing the swap.

### Step 3: Execute the swap

The settlement contract calls:

`swap_exact_tokens_for_tokens`

The mock calculates the output using its configured rate.

### Step 4: Validate the returned amount

The settlement contract compares the actual returned output with the requested minimum.

When the router returns an insufficient amount, the settlement contract executes its original-asset payout fallback.

## 7. Local Testing Examples

The settlement contract contains a helper called `setup_with_router`.

This helper:

1. Creates a default Soroban test environment.
2. Registers the settlement contract.
3. Initializes the administrator.
4. Creates source and destination Stellar asset contracts.
5. Registers the mock router.
6. Configures the router and escrow contract addresses.
7. Registers the supported asset pair.

The following tests demonstrate the mock router's role.

### Successful swap

Test:

`cross_asset_swap_succeeds_within_slippage`

This test configures a 0.95x exchange rate and verifies that the destination asset reaches the recipient.

### Failed swap

Test:

`cross_asset_swap_falls_back_to_original_asset_when_router_returns_zero`

This test enables `set_fail_swap(true)`.

The mock returns zero, allowing the settlement contract's original-asset fallback to be tested.

### Platform fee during swap

Test:

`cross_asset_swap_deducts_platform_fee`

This verifies that the settlement contract deducts the configured FX fee from the actual destination-asset output.

### Excessive slippage

Test:

`cross_asset_swap_rejects_excessive_slippage`

This verifies that the settlement contract rejects a swap when the estimated output is below the requested minimum.

## 8. Testing Limitations

The mock AMM is designed for local contract testing.

It does not reproduce all behaviors of a production decentralized exchange.

In particular:

- It does not maintain realistic liquidity reserves.
- It does not model price impact across multiple trades.
- It does not simulate real network liquidity conditions.
- It uses a single configured exchange rate.
- Its failure control returns zero rather than deliberately trapping the contract invocation.
- It does not independently enforce the minimum output parameter.

Therefore, passing tests with the mock router should not be interpreted as proof that a production AMM will always have sufficient liquidity or execute successfully.

## Related Source Files

- `contracts/settlement_contract/lib.rs`
- `contracts/settlement_contract/Cargo.toml`
- `contracts/escrow_contract/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

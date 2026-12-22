
# Settlement Unit Test Reference

## 1. Overview

The settlement contract contains 15 unit tests covering its primary configuration, authorization, swap execution, slippage protection, and platform FX fee functionality.

The tests are implemented in:

`contracts/settlement_contract/lib.rs`

The test module uses Soroban's testing environment and a mock router to simulate asset conversion.

The primary objectives are to verify that:

- Settlement initialization works correctly.
- Supported assets can be configured.
- Only the configured escrow contract can execute settlement.
- Same-asset settlement respects slippage requirements.
- Cross-asset settlement respects slippage requirements.
- Router failures trigger the implemented original-asset fallback.
- Platform fees are configured and deducted correctly.

## 2. Test Environment

The settlement tests use the following components.

### 2.1 Soroban test environment

The tests use:

```rust
Env::default()
```

This creates an isolated Soroban test environment.

The setup helpers also use:

```rust
env.mock_all_auths();
```

This allows authorized test invocations to be executed without requiring real wallet signatures.

This is a testing convenience and should not be interpreted as disabling authorization checks in production.

### 2.2 Mock router

The test module defines a `MockRouter` contract.

It implements:

- `set_rate`
- `quote_exact_input`
- `set_fail_swap`
- `swap_exact_tokens_for_tokens`

The mock router uses basis points to simulate exchange rates.

Examples:

| Rate | Simulated conversion |
|---|---|
| 10,000 | 1:1 |
| 9,500 | 0.95x |
| 5,000 | 0.50x |

The mock router allows tests to simulate successful swaps and insufficient-output scenarios.

### 2.3 Token clients

The test module uses:

- `TokenClient`
- `StellarAssetClient`

These clients allow the tests to mint assets, inspect balances, and verify settlement transfers.

## 3. Test Setup Helpers

### 3.1 setup()

The `setup()` helper:

1. Creates a new Soroban environment.
2. Enables mocked authorization.
3. Registers the settlement contract.
4. Creates the administrator address.
5. Creates the escrow contract address.
6. Initializes the settlement contract.
7. Configures the authorized escrow contract.

It returns:

- Environment
- Settlement contract client
- Administrator address
- Escrow contract address

### 3.2 setup_with_router()

The `setup_with_router()` helper:

1. Creates a Soroban environment.
2. Enables mocked authorization.
3. Registers the settlement contract.
4. Initializes the contract.
5. Creates source and destination Stellar assets.
6. Registers the mock router.
7. Creates the escrow contract address.
8. Configures the router.
9. Configures the escrow contract.
10. Registers the source/destination pair as supported.

It returns the environment and the addresses required for cross-asset settlement tests.

## 4. Complete List of the 15 Unit Tests

### Test 1: init_sets_admin_and_defaults

**Purpose:** Verify settlement contract initialization.

**Scenario:**

- Initialize the settlement contract.
- Retrieve the stored administrator.
- Check the default supported asset flags.

**Expected result:**

- The administrator is correctly stored.
- XLM is initially unsupported.
- USDC is initially unsupported.
- NGNC is initially unsupported.
- KES is initially unsupported.

**Coverage:** Initialization and default configuration.

### Test 2: can_toggle_supported_assets

**Purpose:** Verify supported asset configuration.

**Scenario:**

- Enable XLM.
- Enable USDC.
- Read the supported asset flags.

**Expected result:**

- XLM is supported.
- USDC is supported.
- NGNC remains unsupported.
- KES remains unsupported.

**Coverage:** Supported asset management.

### Test 3: same_asset_swap_succeeds_within_slippage

**Purpose:** Verify settlement when source and destination assets are identical.

**Scenario:**

- Mint 1,000 units of the source token to the escrow address.
- Execute settlement using the same token for source and destination.
- Set the minimum output to 1,000.

**Expected result:**

- Settlement succeeds.
- The returned amount is 1,000.
- The recipient receives 1,000 tokens.

**Coverage:** Same-asset settlement and exact minimum-output matching.

### Test 4: same_asset_swap_rejects_excessive_slippage

**Purpose:** Reject a same-asset settlement when the minimum output exceeds the available input amount.

**Scenario:**

- Mint 900 tokens.
- Request a minimum output of 1,000 tokens.
- Execute settlement.

**Expected result:**

The contract rejects the operation with:

`SettlementError::SlippageExceeded`

**Coverage:** Same-asset slippage protection.

### Test 5: cross_asset_swap_rejects_excessive_slippage

**Purpose:** Reject a cross-asset swap when the estimated output is below the requested minimum.

**Scenario:**

- Configure the mock router to return a 0.50x exchange rate.
- Provide 1,000 source tokens.
- Set the minimum output to 600.

The estimated output is 500.

**Expected result:**

The contract rejects the operation with:

`SettlementError::SlippageExceeded`

**Coverage:** Cross-asset quote validation and slippage protection.

### Test 6: cross_asset_swap_succeeds_within_slippage

**Purpose:** Verify successful cross-asset conversion.

**Scenario:**

- Configure the router to return a 0.95x exchange rate.
- Provide 1,000 source tokens.
- Fund the mock router with destination tokens.
- Set the minimum output to 900.

**Expected result:**

- The swap succeeds.
- The router returns 950 destination tokens.
- The recipient receives 950 destination tokens.

**Coverage:** Successful FX conversion and minimum-output validation.

### Test 7: cross_asset_swap_falls_back_to_original_asset_when_router_returns_zero

**Purpose:** Verify the original-asset fallback when the router returns zero.

**Scenario:**

- Configure the mock router to simulate a failed swap.
- Provide 1,000 source tokens.
- Set the minimum output to 1.
- Execute settlement.

The mock router returns zero.

**Expected result:**

- The fallback branch executes.
- The recipient receives 1,000 source tokens.
- The recipient receives zero destination tokens.

**Coverage:** Router zero-output fallback.

Note: This test verifies the specific mock-router scenario. It does not establish that fallback will succeed for every router implementation or partial-swap behaviour.

### Test 8: only_escrow_contract_can_execute_settlement_swap

**Purpose:** Verify escrow-only authorization.

**Scenario:**

- Configure an authorized escrow contract.
- Create an unrelated caller address.
- Attempt to execute a settlement swap using the unrelated caller.

**Expected result:**

The contract rejects the invocation with:

`SettlementError::Unauthorized`

**Coverage:** Escrow-only execution authorization.

### Test 9: platform_fee_bps_defaults_to_zero

**Purpose:** Verify the default platform fee.

**Scenario:**

- Initialize the settlement contract.
- Retrieve the configured platform fee.

**Expected result:**

The fee is zero basis points.

**Coverage:** Default FX fee configuration.

### Test 10: admin_can_set_platform_fee_bps

**Purpose:** Verify administrator fee configuration.

**Scenario:**

- Initialize the contract.
- Set the platform fee to 50 basis points.
- Retrieve the stored fee.

**Expected result:**

The stored fee is 50 basis points, equivalent to 0.5%.

**Coverage:** Administrator fee configuration.

### Test 11: non_admin_cannot_set_platform_fee_bps

**Purpose:** Verify that an unauthorized account cannot change the platform fee.

**Scenario:**

- Initialize the contract.
- Generate an unrelated attacker address.
- Attempt to configure the fee using that address.

**Expected result:**

The contract rejects the invocation with:

`SettlementError::Unauthorized`

**Coverage:** Administrative authorization.

### Test 12: fee_bps_above_1000_is_rejected

**Purpose:** Verify the maximum platform fee restriction.

**Scenario:**

- Initialize the contract.
- Attempt to configure the platform fee to 1,001 basis points.

**Expected result:**

The contract rejects the operation with:

`SettlementError::InvalidAmount`

**Coverage:** Fee boundary validation.

### Test 13: same_asset_swap_deducts_platform_fee

**Purpose:** Verify platform fee deduction during same-asset settlement.

**Scenario:**

- Mint 1,000 source tokens.
- Configure a 100-basis-point fee.
- Execute same-asset settlement.

**Expected calculation:**

- Input: 1,000
- Fee: 10
- Recipient amount: 990

**Expected result:**

- Recipient receives 990 tokens.
- Administrator receives 10 tokens.
- Escrow caller balance becomes zero.

**Coverage:** Same-asset fee calculation and distribution.

### Test 14: cross_asset_swap_deducts_platform_fee

**Purpose:** Verify platform fee deduction during cross-asset settlement.

**Scenario:**

- Configure a 1:1 router rate.
- Mint 1,000 source tokens.
- Fund the router with destination tokens.
- Configure a 200-basis-point fee.
- Execute the swap.

**Expected calculation:**

- Swap output: 1,000
- Fee: 20
- Recipient amount: 980

**Expected result:**

- Recipient receives 980 destination tokens.
- Administrator receives 20 destination tokens.

**Coverage:** Cross-asset fee calculation and distribution.

### Test 15: zero_fee_transfers_full_amount

**Purpose:** Verify settlement when no platform fee is configured.

**Scenario:**

- Initialize the settlement contract.
- Mint 500 source tokens.
- Leave the default fee at zero.
- Execute same-asset settlement.

**Expected result:**

- Recipient receives all 500 tokens.
- Administrator receives zero tokens.

**Coverage:** Zero-fee settlement behaviour.

## 5. Test Coverage Matrix

| Test | Functional area | Positive / Negative |
|---|---|---|
| 1 | Initialization and defaults | Positive |
| 2 | Supported asset configuration | Positive |
| 3 | Same-asset settlement | Positive |
| 4 | Same-asset slippage | Negative |
| 5 | Cross-asset slippage | Negative |
| 6 | Cross-asset settlement | Positive |
| 7 | Router zero-output fallback | Positive fallback |
| 8 | Escrow-only authorization | Negative |
| 9 | Default FX fee | Positive |
| 10 | Administrator fee configuration | Positive |
| 11 | Non-admin fee configuration | Negative |
| 12 | Maximum fee validation | Negative |
| 13 | Same-asset fee deduction | Positive |
| 14 | Cross-asset fee deduction | Positive |
| 15 | Zero-fee settlement | Positive |

## 6. Functional Coverage Summary

| Feature | Covered |
|---|---|
| Contract initialization | Yes |
| Default supported asset flags | Yes |
| Supported asset configuration | Yes |
| Same-asset settlement | Yes |
| Cross-asset settlement | Yes |
| Same-asset slippage rejection | Yes |
| Cross-asset slippage rejection | Yes |
| Successful router conversion | Yes |
| Router zero-output fallback | Yes |
| Escrow-only authorization | Yes |
| Default platform fee | Yes |
| Administrator fee configuration | Yes |
| Non-admin rejection | Yes |
| Maximum fee validation | Yes |
| Same-asset fee distribution | Yes |
| Cross-asset fee distribution | Yes |
| Zero-fee settlement | Yes |

## 7. Test Scope and Limitations

The 15 tests cover the settlement functionality implemented in the current contract.

However, they should not be interpreted as exhaustive security verification.

The documented tests do not independently establish coverage for every possible failure scenario.

In particular:

- They do not test every unauthorized administrative entrypoint.
- They do not test every unsupported asset pair.
- They do not exhaustively test negative and zero amount inputs.
- They do not establish behaviour for every router implementation.
- They do not verify every possible partial-swap outcome.
- They do not constitute a complete audit of cross-contract failure atomicity.

Additional tests can be introduced as the settlement implementation evolves.

## 8. Running the Tests

Run the settlement contract's test module from the repository root using:

```bash
cargo test -p settlement_contract
```

To run the entire workspace test suite:

```bash
cargo test --workspace
```

The repository's current GitHub Actions workflow has its test execution step commented out because of a documented Soroban dependency compatibility issue.

Therefore, a successful WASM build should not be presented as proof that the full unit test suite ran in CI.

## 9. Source References

- `contracts/settlement_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

Architecture:

https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/docs/architecture/smart-contract-architecture.md

Settlement implementation and test module:

https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/settlement_contract/lib.rs


# Escrow payout_driver Routing Helper

## 1. Overview

This document explains the internal `payout_driver` helper in the escrow contract.

The helper determines how a driver receives their payout when escrow funds are released.

Depending on the driver's preferred settlement asset and the availability of a configured settlement contract, the payout is completed through either:

1. A settlement swap into the driver's preferred asset.
2. A direct token transfer using the original escrow token.

The implementation is located in:

`contracts/escrow_contract/lib.rs`

## 2. Helper Signature

Current implementation:

```rust
fn payout_driver(
    env: &Env,
    token: &Address,
    driver: &Address,
    amount: i128,
)
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `&Env` | Soroban execution environment. |
| `token` | `&Address` | Original escrow token address. |
| `driver` | `&Address` | Driver receiving the payout. |
| `amount` | `i128` | Amount allocated to the driver after platform fee deduction, where applicable. |

The helper is internal to the escrow contract and is not directly exposed as a public contract endpoint.

## 3. Initial Amount Validation

The helper first checks whether the payout amount is positive.

```rust
if amount <= 0 {
    return;
}
```

If the amount is zero or negative, the function exits without performing a transfer or settlement swap.

This prevents unnecessary payout operations when no positive amount is available.

## 4. Settlement Contract Lookup

The helper retrieves the configured settlement contract using:

```rust
fn get_settlement_contract(env: &Env) -> Option<Address> {
    env.storage().instance().get(&DataKey::SettlementContract)
}
```

The settlement contract address is stored under:

```rust
DataKey::SettlementContract
```

It can be configured through the public administrative function:

```rust
set_settlement_contract
```

The lookup returns an `Option<Address>`.

This means the helper must handle both situations:

- A settlement contract is configured.
- No settlement contract is configured.

## 5. Driver Preference Query

When a settlement contract is configured, the helper queries the driver's preferred settlement asset.

The cross-contract call is:

```rust
let preferred_asset: Option<Address> = env.invoke_contract(
    &settlement_addr,
    &Symbol::new(env, "get_driver_preference"),
    soroban_sdk::vec![env, driver.into_val(env)],
);
```

The settlement contract receives the driver's address and returns an optional preferred asset address.

The return value determines whether a conversion is necessary.

Possible outcomes:

| Preference Result | Expected Behavior |
|---|---|
| `Some(preferred_asset)` different from escrow token | Execute settlement swap. |
| `Some(preferred_asset)` equal to escrow token | Direct token transfer. |
| `None` | Direct token transfer. |

## 6. Swap Versus Direct Transfer

### 6.1 Settlement Swap

When the driver has a preferred asset different from the original escrow token, the helper calls:

```rust
execute_settlement_swap
```

The invocation is:

```rust
let _: () = env.invoke_contract(
    &settlement_addr,
    &Symbol::new(env, "execute_settlement_swap"),
    soroban_sdk::vec![
        env,
        env.current_contract_address().into_val(env),
        token.into_val(env),
        preferred_asset.into_val(env),
        driver.into_val(env),
        amount.into_val(env),
        0i128.into_val(env),
    ],
);
```

The arguments represent:

| Argument | Purpose |
|---|---|
| Escrow contract address | Contract supplying the payout funds. |
| Original token | Token currently held in escrow. |
| Preferred asset | Token requested by the driver. |
| Driver address | Intended payout recipient. |
| Amount | Amount supplied for settlement. |
| Minimum output | Zero in the current implementation. |

The settlement contract is responsible for executing the asset conversion and completing the payout according to its implementation.

### 6.2 Direct Token Transfer

If no conversion is required, the helper performs a normal token transfer.

```rust
token::Client::new(env, token).transfer(
    &env.current_contract_address(),
    driver,
    &amount,
);
```

This transfers the original escrow token directly from the escrow contract to the driver.

Direct transfer occurs when:

- No settlement contract is configured.
- The settlement contract returns `None` for the driver's preference.
- The preferred asset matches the original escrow token.

## 7. Why the Helper Returns Early After a Swap

After a successful settlement swap invocation, the helper executes:

```rust
return;
```

This is an important part of the payout routing logic.

The settlement swap is expected to complete the driver's payout as part of the settlement operation.

Without the early return, execution would continue to the direct token transfer at the bottom of the helper.

That could result in an additional payout using the original escrow token.

The early return therefore prevents the normal direct-transfer branch from executing after a successful swap.

The intended behavior is:

```text
Settlement swap executed
        |
        v
       return
        |
        v
No additional direct token transfer
```

## 8. Complete Routing Flow

The payout helper follows this decision process:

```text
                 payout_driver
                       |
                       v
              Is amount <= 0?
                 /         \
               Yes          No
                |            |
             Return          v
                    Is settlement configured?
                       /          \
                     No            Yes
                      |             |
                      |             v
                      |     Query driver preference
                      |             |
                      |             v
                      |    Preferred asset exists?
                      |        /          \
                      |      No            Yes
                      |       |              |
                      |       |              v
                      |       |      Different from
                      |       |      escrow token?
                      |       |        /       \
                      |       |      No         Yes
                      |       |       |           |
                      |       |       |           v
                      |       |       |    Execute settlement
                      |       |       |          swap
                      |       |       |           |
                      |       |       |         Return
                      |       |       |
                      +-------+-------+
                              |
                              v
                      Direct token transfer
```

## 9. Behavior When No Settlement Contract Is Configured

The helper does not require a settlement contract to complete an ordinary driver payout.

When `get_settlement_contract` returns `None`, the conditional settlement-routing block is skipped.

Execution continues to:

```rust
token::Client::new(env, token).transfer(
    &env.current_contract_address(),
    driver,
    &amount,
);
```

Consequently, the driver receives the original escrow token.

This provides a fallback payout route when settlement functionality has not been configured.

## 10. Integration with Escrow Release

The helper is called from two important settlement operations.

### 10.1 release_escrow

After calculating the platform fee, the contract determines the driver's payout:

```rust
let driver_amount = record.amount.saturating_sub(platform_fee);
```

It then calls:

```rust
payout_driver(&env, &record.token, &record.driver, driver_amount);
```

Once the driver payout has been completed, the contract transfers the platform fee to the administrator when the fee is greater than zero.

The escrow record is subsequently updated to:

```rust
record.status = EscrowStatus::Released;
```

### 10.2 resolve_dispute

When an administrator resolves a dispute in favor of the driver, the contract performs the same fee calculation and invokes:

```rust
payout_driver(&env, &record.token, &record.driver, driver_amount);
```

This ensures the driver's preferred settlement asset is considered during dispute-related payouts as well.

If the administrator resolves the dispute in favor of the sender, the sender receives a refund instead, and `payout_driver` is not called.

## 11. Important Security and Integration Considerations

### 11.1 Cross-Contract Execution

The helper invokes an external settlement contract when a different preferred asset is selected.

The external call must execute successfully for the enclosing escrow operation to complete.

A failed invocation propagates an error rather than silently falling back to a direct transfer.

### 11.2 Zero Minimum Output

The current implementation supplies:

```rust
0i128
```

as the minimum settlement output.

This means the escrow helper does not enforce a positive minimum amount of preferred tokens through that argument.

The settlement contract's swap validation and slippage controls should therefore be reviewed independently.

### 11.3 Settlement Contract Availability

The helper falls back to a direct transfer when no settlement contract is configured.

However, an unsuccessful invocation of an already configured settlement contract is not equivalent to the settlement contract being absent.

The current implementation does not catch swap invocation errors and retry through direct transfer.

### 11.4 Single Payout Path

The early return after a successful swap is important for avoiding an additional direct transfer.

Both settlement and direct transfer should be understood as alternative payout routes, not sequential payout operations.

## 12. Related Source Files

- `contracts/escrow_contract/lib.rs`
- `contracts/escrow_contract/test.rs`
- `contracts/shared_types/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

## 13. Conclusion

The `payout_driver` helper provides conditional driver payout routing.

It checks the settlement contract configuration, queries the driver's preferred asset, and determines whether a swap or direct transfer is appropriate.

When a swap is executed successfully, the helper returns immediately to prevent the direct-transfer branch from running.

This design allows the escrow contract to support both ordinary token payouts and preferred-asset settlement without requiring a settlement contract for every payout.

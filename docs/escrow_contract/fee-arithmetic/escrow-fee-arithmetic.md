
# Escrow Fee Arithmetic Helper

## 1. Overview

This document explains the escrow contract's platform fee calculation, basis-point arithmetic, fee limits, and the relationship between fee calculations and escrow settlement operations.

The implementation is located in:

`contracts/escrow_contract/lib.rs`

The internal helper `calculate_fee` is used to calculate the platform fee deducted from eligible driver payouts.

The calculation uses basis points (BPS), where 10,000 basis points represent 100 percent.

## 2. Fee Calculation Helper

Current implementation:

```rust
fn calculate_fee(amount: i128, platform_fee_bps: u32) -> i128 {
    amount.saturating_mul(platform_fee_bps as i128) / 10_000
}
```

### Function Parameters

| Parameter | Type | Description |
|---|---|---|
| `amount` | `i128` | Original escrow amount used for the fee calculation. |
| `platform_fee_bps` | `u32` | Platform fee expressed in basis points. |

### Return Value

The function returns the calculated platform fee as an `i128` integer.

## 3. Understanding Basis-Point Arithmetic

One basis point represents 0.01 percent.

The conversion is:

| Basis Points | Percentage |
|---|---|
| 100 BPS | 1% |
| 250 BPS | 2.5% |
| 500 BPS | 5% |
| 750 BPS | 7.5% |
| 1000 BPS | 10% |
| 10000 BPS | 100% |

The mathematical formula is:

```text
Platform Fee = (Amount × Platform Fee BPS) / 10,000
```

### Example

Assume:

```text
Escrow Amount = 10,000
Platform Fee = 500 BPS
```

Calculation:

```text
Platform Fee = (10,000 × 500) / 10,000

Platform Fee = 5,000,000 / 10,000

Platform Fee = 500
```

The driver receives:

```text
Driver Amount = 10,000 - 500

Driver Amount = 9,500
```

Therefore:

- Platform receives 500.
- Driver receives 9,500.

## 4. Why saturating_mul Is Used

The implementation uses:

```rust
amount.saturating_mul(platform_fee_bps as i128)
```

The `saturating_mul` operation prevents integer multiplication overflow from wrapping around or causing an arithmetic overflow panic.

When a multiplication exceeds the maximum or minimum representable `i128` value, the result saturates at the corresponding integer boundary.

This provides predictable arithmetic behavior for the multiplication operation.

However, saturation does not guarantee that the resulting fee is economically correct for invalid or unusually large input values.

The contract should continue enforcing appropriate input constraints.

## 5. Integer Division and Rounding

The calculation divides the multiplication result by:

```rust
10_000
```

Rust integer division truncates the fractional component toward zero.

For normal positive escrow amounts, this means any fractional remainder is discarded.

Example:

```text
Amount = 101
Fee = 250 BPS

(101 × 250) / 10,000 = 2.525

Stored fee result = 2
```

The remaining amount is calculated using:

```rust
amount.saturating_sub(platform_fee)
```

For the example above:

```text
Driver Amount = 101 - 2

Driver Amount = 99
```

Therefore, fractional fee units are not collected.

## 6. Platform Fee Limit

The contract enforces a maximum platform fee of 1000 basis points (10%) when the administrator updates the platform fee.

Implementation:

```rust
pub fn update_platform_fee(env: Env, admin: Address, new_fee_bps: u32) {
    let stored_admin: Address = env
        .storage()
        .instance()
        .get(&StorageKey::Admin)
        .unwrap_or_else(|| panic_with_error!(&env, SwiftChainError::NotInitialized));

    if admin != stored_admin {
        panic_with_error!(&env, SwiftChainError::Unauthorized);
    }

    admin.require_auth();

    if new_fee_bps > 1000 {
        panic_with_error!(&env, EscrowError::InvalidFee);
    }

    let mut config = load_protocol_config(&env);
    let old_fee = config.platform_fee_bps;
    config.platform_fee_bps = new_fee_bps;
    save_protocol_config(&env, &config);

    // FeeUpdated event publication follows.
}
```

The important validation is:

```rust
if new_fee_bps > 1000 {
    panic_with_error!(&env, EscrowError::InvalidFee);
}
```

This establishes the following behavior:

| Fee | Result |
|---|---|
| 0 BPS | Accepted |
| 100 BPS | Accepted |
| 250 BPS | Accepted |
| 500 BPS | Accepted |
| 1000 BPS | Accepted |
| 1001 BPS | Rejected |
| 1100 BPS | Rejected |

Only the administrator can update the platform fee.

The initial value supplied to `init` is not subject to this same 1000-BPS validation in the current implementation. Therefore, initialization should also be considered when reviewing fee configuration constraints.

## 7. Fee Calculation Call Sites

The `calculate_fee` helper is used in two payout paths.

### 7.1 release_escrow

Function:

```rust
pub fn release_escrow(env: Env, caller: Address, delivery_id: u64)
```

The function:

1. Loads the escrow record.
2. Checks caller authorization.
3. Verifies that the escrow is `Locked`.
4. Checks that the contract holds sufficient funds.
5. Loads the configured platform fee.
6. Calculates the platform fee.
7. Calculates the driver's payout.
8. Executes the driver payout through `payout_driver`.
9. Transfers the platform fee to the administrator.
10. Updates the escrow status to `Released`.

Relevant arithmetic:

```rust
let platform_fee = calculate_fee(record.amount, platform_fee_bps);

let driver_amount = record.amount.saturating_sub(platform_fee);
```

The driver receives the amount remaining after the platform fee is deducted.

### 7.2 resolve_dispute

Function:

```rust
pub fn resolve_dispute(
    env: Env,
    caller: Address,
    delivery_id: u64,
    release_to_driver: bool,
)
```

When `release_to_driver` is true, the contract uses the same fee calculation:

```rust
let platform_fee = calculate_fee(record.amount, platform_fee_bps);

let driver_amount = record.amount.saturating_sub(platform_fee);
```

The resulting driver amount is passed to `payout_driver`.

The platform fee is transferred to the administrator.

The escrow status is then updated to `Released`.

When `release_to_driver` is false, the sender receives a refund instead, and no platform fee is calculated through this path.

### 7.3 resolve_dispute_split

Function:

```rust
pub fn resolve_dispute_split(
    env: Env,
    caller: Address,
    delivery_id: u64,
    sender_share_bps: u32,
)
```

This settlement path uses a separate basis-point calculation.

Relevant implementation:

```rust
let sender_amount =
    record.amount.saturating_mul(sender_share_bps as i128) / 10000;

let driver_amount = record.amount.saturating_sub(sender_amount);
```

Unlike `release_escrow` and the driver-payout branch of `resolve_dispute`, this function does not call `calculate_fee`.

Instead, it calculates the sender's share and allocates the remaining amount directly to the driver.

The contract validates:

```rust
if sender_share_bps > 10000 {
    panic_with_error!(&env, EscrowError::InvalidFee);
}
```

This ensures the sender's configured share does not exceed 100%.

The function transfers the calculated amounts to the sender and driver and records the escrow state as `Refunded`.

**Important distinction:** `sender_share_bps` is a dispute allocation percentage, not the platform fee configured through `update_platform_fee`.

## 8. Arithmetic and Settlement Comparison

| Function | Calculation | Driver Payout | Final Escrow State |
|---|---|---|---|
| `release_escrow` | `calculate_fee` | Via `payout_driver` | `Released` |
| `resolve_dispute` (driver) | `calculate_fee` | Via `payout_driver` | `Released` |
| `resolve_dispute` (sender) | No platform fee | No driver payout | `Refunded` |
| `resolve_dispute_split` | Direct sender-share BPS calculation | Direct token transfer | `Refunded` |

## 9. Overflow and Rounding Considerations

The current arithmetic has the following characteristics:

1. Multiplication uses `saturating_mul`.
2. Basis-point division uses integer division by 10,000.
3. Fractional fee units are truncated.
4. Driver payout uses `saturating_sub`.
5. The split-resolution calculation also uses `saturating_mul`.
6. The contract does not explicitly reject negative escrow amounts in `create_escrow`.

The fee calculations assume economically valid, non-negative escrow amounts.

Additional validation of escrow amounts and fee initialization is worth considering in a separate implementation change.

## 10. Related Source Files

- `contracts/escrow_contract/lib.rs`
- `contracts/escrow_contract/test.rs`
- `contracts/shared_types/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

## 11. Conclusion

The escrow contract uses basis-point arithmetic to calculate platform fees.

The `calculate_fee` helper is reused by normal escrow release and dispute resolution in favor of the driver.

Split dispute resolution uses separate sender-share arithmetic rather than calling the platform fee helper.

Understanding these distinctions is important when reviewing payout amounts, validating fee configuration, and integrating off-chain financial reporting systems.

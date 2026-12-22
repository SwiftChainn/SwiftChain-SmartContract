
# Escrow-Only Swap Authorization and Routing Hook

## Overview

SwiftChain uses the settlement contract to support driver payouts in preferred assets.

The settlement contract is integrated with the escrow contract so that an escrow release can trigger an asset conversion before the driver's payment is delivered.

This integration establishes a restricted execution boundary: only the configured escrow contract is permitted to execute settlement swaps.

The relevant implementations are:

- `contracts/settlement_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`

The primary functions are:

Settlement contract:

- `set_escrow_contract`
- `get_escrow_contract`
- `register_driver_preference`
- `get_driver_preference`
- `execute_settlement_swap`

Escrow contract:

- `set_settlement_contract`
- `get_settlement_contract`
- `payout_driver`
- `release_escrow`
- `resolve_dispute`

## 1. Escrow Contract Configuration

The settlement contract stores the address of the authorized escrow contract through the `EscrowContract` storage key.

The configured address is updated through:

`set_escrow_contract`

The function requires administrator authorization and verifies that the supplied administrator matches the stored administrator.

```rust
pub fn set_escrow_contract(
    env: Env,
    admin: Address,
    escrow_contract: Address,
) {
    admin.require_auth();
    require_admin(&env, &admin);

    env.storage()
        .instance()
        .set(&DataKey::EscrowContract, &escrow_contract);
}
```

The configured address can be retrieved through:

`get_escrow_contract`

This configuration establishes which contract is trusted to initiate settlement swaps.

The escrow contract also stores its configured settlement contract address through `set_settlement_contract`.

Both contracts must be configured correctly for preferred-asset routing to work.

## 2. Escrow-Only Authorization Gate

The main settlement entry point is:

`execute_settlement_swap`

Its authorization checks are:

```rust
caller.require_auth();
require_escrow_contract(&env, &caller);
```

The `require_escrow_contract` helper retrieves the configured escrow contract address and compares it with the supplied caller.

Conceptually:

```rust
fn require_escrow_contract(
    env: &Env,
    caller: &Address,
) {
    let escrow_contract: Address = get_escrow_contract(env);

    if escrow_contract != *caller {
        panic_with_error!(
            env,
            SettlementError::Unauthorized
        );
    }
}
```

Two conditions must therefore be satisfied:

1. The caller must provide valid Soroban authorization.
2. The caller must be the exact escrow contract address configured in settlement storage.

A normal user, unrelated contract, or arbitrary external caller cannot execute settlement swaps simply by supplying a different address.

The administrator does not receive a general bypass of this settlement execution restriction.

## 3. Driver Preferred Asset Registration

Drivers can register their preferred payout asset using:

`register_driver_preference`

Implementation:

```rust
pub fn register_driver_preference(
    env: Env,
    driver: Address,
    asset: Address,
) {
    driver.require_auth();

    env.storage()
        .persistent()
        .set(
            &DataKey::DriverPreference(driver),
            &asset,
        );
}
```

The driver must authorize the registration transaction.

The preference is stored in persistent storage under the driver's address.

The stored preference can be retrieved through:

`get_driver_preference`

The getter returns an optional asset address.

Registering a preference does not itself execute a swap or transfer funds.

The settlement execution path separately validates that the source and destination asset pair is supported.

## 4. Escrow Routing Hook

The escrow contract implements the routing hook through:

`payout_driver`

This helper determines whether a driver's payout should be delivered in the original escrow asset or routed through settlement.

The process is:

1. Check whether a settlement contract has been configured.
2. Retrieve the driver's preferred asset.
3. Compare the preferred asset with the original payout asset.
4. If the preferred asset differs, invoke `execute_settlement_swap`.
5. Otherwise, transfer the original asset directly to the driver.

The settlement invocation passes:

- The escrow contract's current contract address.
- The original payout asset.
- The driver's preferred asset.
- The driver as recipient.
- The amount available for the driver.
- A minimum output amount of zero.

The contract-to-contract invocation is performed through Soroban's `invoke_contract` mechanism.

The settlement contract still performs its own authorization and asset-pair validation.

### Routing behavior

| Condition | Payout behavior |
|---|---|
| Settlement contract not configured | Direct original-asset payout |
| Driver preference not registered | Direct original-asset payout |
| Preferred asset matches original asset | Direct original-asset payout |
| Preferred asset differs from original asset | Invoke settlement swap |
| Preferred asset pair is unsupported | Settlement invocation fails |

## 5. Escrow Release Integration

The routing hook is used by `release_escrow`.

After validating the escrow release authorization and checking the escrow balance, the contract calculates its own platform fee.

The driver payout amount is calculated as:

```rust
let platform_fee = calculate_fee(
    record.amount,
    platform_fee_bps,
);

let driver_amount = record.amount
    .saturating_sub(platform_fee);
```

The escrow contract then calls:

```rust
payout_driver(
    &env,
    &record.token,
    &record.driver,
    driver_amount,
);
```

When a preferred asset is configured and differs from the original payment asset, the settlement contract handles the conversion.

The escrow platform fee remains a separate payment to the escrow administrator.

The same routing helper is also used when an administrator resolves a dispute in favor of the driver through `resolve_dispute`.

## 6. Security Rationale

Restricting settlement execution to the configured escrow contract provides an important security boundary.

It ensures that:

- Settlement swaps originate from the escrow-controlled payout flow.
- Arbitrary external callers cannot independently trigger settlement payouts.
- The escrow contract remains responsible for determining when a driver is eligible for payment.
- Driver preferences do not independently authorize transfers.
- Settlement validates supported asset pairs before executing conversions.

The separation of responsibilities is intentional:

| Contract | Responsibility |
|---|---|
| Escrow contract | Controls locked funds and determines payout eligibility |
| Settlement contract | Validates and executes authorized asset conversions |
| AMM router | Provides swap quotations and performs the requested swap |
| Driver | Registers a preferred payout asset |

## 7. Important Failure Consideration

The escrow routing hook currently invokes settlement directly when a different preferred asset is configured.

The settlement contract has an insufficient-output fallback for router responses that return less than the required minimum.

However, the escrow contract does not implement a separate catch-and-retry mechanism for settlement invocation traps or errors.

A failed cross-contract invocation can therefore prevent the enclosing escrow release transaction from completing.

This distinction is important when reasoning about payout reliability and should be considered when extending the settlement integration.

## Related Source Files

- `contracts/settlement_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `docs/architecture/smart-contract-architecture.md`


# Platform FX Fee

## Overview

The SwiftChain settlement contract implements a configurable platform fee for cross-border asset conversion.

The fee is denominated in basis points (bps) and deducted from the amount transferred to the recipient during settlement.

The fee applies to:

- Same-asset settlement payouts.
- Successful cross-asset swaps.
- Original-asset payouts when the insufficient-output fallback is executed.

The implementation is located in:

`contracts/settlement_contract/lib.rs`

The primary functions are:

- `set_platform_fee_bps`
- `get_platform_fee_bps`
- `execute_settlement_swap`
- `payout_original_asset`

## 1. Fee Storage

The platform FX fee is stored using the `PlatformFeeBps` variant of the settlement contract's `DataKey` enum.

```rust
#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
enum DataKey {
    Admin,
    Router,
    EscrowContract,
    Xlm,
    Usdc,
    Ngnc,
    Kes,
    AssetPair(Address, Address),
    DriverPreference(Address),
    PlatformFeeBps,
}
```

The fee is stored in Soroban instance storage.

Its value is represented as a `u32`.

The fee is initialized implicitly through the default behavior of the getter rather than being explicitly written during contract initialization.

## 2. Basis Points and Fee Semantics

One basis point represents 0.01%.

The settlement contract uses 10,000 basis points as the denominator.

| Basis points | Percentage |
|---:|---:|
| 0 | 0% |
| 10 | 0.10% |
| 50 | 0.50% |
| 100 | 1% |
| 200 | 2% |
| 500 | 5% |
| 1,000 | 10% |

The maximum permitted platform FX fee is 1,000 bps (10%).

The contract rejects values greater than this maximum.

### Fee calculation

The implementation uses:

```rust
let fee: i128 = (amount * fee_bps as i128) / 10000;
let net = amount - fee;
```

Where:

- `amount` is the applicable settlement amount.
- `fee_bps` is the configured platform fee.
- `fee` is the amount transferred to the admin.
- `net` is the amount transferred to the recipient.

Integer division is used, so fractional units are rounded down.

## 3. Default Fee

The getter returns zero when no platform FX fee has been configured.

```rust
pub fn get_platform_fee_bps(env: Env) -> u32 {
    env.storage()
        .instance()
        .get(&DataKey::PlatformFeeBps)
        .unwrap_or(0)
}
```

This means that a newly initialized settlement contract does not automatically charge a platform FX fee.

The default behavior is a zero-fee settlement until an administrator configures a fee.

## 4. Updating the Platform FX Fee

The platform FX fee can be updated through:

`set_platform_fee_bps`

Implementation:

```rust
pub fn set_platform_fee_bps(
    env: Env,
    admin: Address,
    fee_bps: u32,
) {
    admin.require_auth();
    require_admin(&env, &admin);

    if fee_bps > 1000 {
        panic_with_error!(
            &env,
            SettlementError::InvalidAmount
        );
    }

    env.storage()
        .instance()
        .set(&DataKey::PlatformFeeBps, &fee_bps);
}
```

The update process enforces three conditions:

1. The supplied administrator must authorize the transaction.
2. The supplied address must match the administrator stored during initialization.
3. The new fee must not exceed 1,000 bps.

An unauthorized caller receives `SettlementError::Unauthorized`.

A fee greater than 1,000 bps is rejected with `SettlementError::InvalidAmount`.

Setting the fee to zero is permitted.

### Administrative security

The administrator is established during contract initialization through `init`.

Only the configured administrator can update the platform FX fee.

The fee update function does not currently publish a dedicated fee-update event.

## 5. Fee Deduction During Settlement

The fee is applied differently depending on the settlement path.

### A. Same-asset settlement

When the source and destination assets are identical, no AMM swap is required.

The contract calculates the fee against the original input amount.

For example:

- Input amount: 1,000 units.
- Fee: 100 bps (1%).
- Platform fee: 10 units.
- Recipient receives: 990 units.

The fee and recipient payout are transferred in the original asset.

### B. Successful cross-asset settlement

For a successful cross-asset swap, the fee is calculated against the actual output amount returned by the router.

For example:

- Input amount: 1,000 source-asset units.
- Swap output: 950 destination-asset units.
- Fee: 100 bps (1%).
- Platform fee: 9 destination-asset units.
- Recipient receives: 941 destination-asset units.

The fee is deducted from the destination asset rather than the original input asset.

### C. Failed-swap fallback

If the router returns an amount below the required minimum, the contract falls back to the original asset payout.

In this case, the FX fee is calculated against the original input amount.

The recipient receives the original asset minus the applicable fee.

The admin receives the fee in the same original asset.

See `docs/settlement_contract/failed-swaps/failed-swap-handling.md` for the fallback behavior and its limitations.

## 6. Relationship With Escrow Platform Fees

The settlement contract's FX fee is separate from the platform fee configured in the escrow contract.

The escrow contract maintains its own platform fee through `ProtocolConfig`.

During escrow release:

1. The escrow contract calculates its platform fee.
2. The remaining driver payout amount is passed to the settlement integration.
3. If the driver has a different preferred asset, settlement performs the conversion.
4. The settlement contract applies its own configured FX fee to the applicable settlement amount.

These are separate fee mechanisms with separate storage and administration.

They should not be treated as the same fee or automatically assumed to share the same configuration.

## 7. Testing

The settlement contract includes tests covering the FX fee configuration and deduction.

Relevant tests include:

- `platform_fee_bps_defaults_to_zero`
- `admin_can_set_platform_fee_bps`
- `non_admin_cannot_set_platform_fee_bps`
- `fee_bps_above_1000_is_rejected`
- `same_asset_swap_deducts_platform_fee`
- `cross_asset_swap_deducts_platform_fee`
- `zero_fee_transfers_full_amount`

These tests verify default behavior, administrator authorization, maximum fee validation, and payout calculations.

## Related Source Files

- `contracts/settlement_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

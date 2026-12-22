  
# Settlement Security Controls Reference

## 1. Overview

The SwiftChain Settlement Contract provides controlled asset settlement and cross-asset swaps for the escrow system.

It is implemented in:

`contracts/settlement_contract/lib.rs`

The contract supports:

- Administrative configuration of supported assets.
- Registration of supported asset pairs.
- Configuration of the settlement router.
- Configuration of the authorized escrow contract.
- Driver asset preferences.
- Cross-asset settlement swaps.
- Slippage protection.
- Platform FX fees.

The settlement contract is designed to restrict configuration changes to the administrator and settlement execution to the configured escrow contract.

This document describes the security controls implemented in the current contract source.

## 2. Authorization Model

The settlement contract uses Soroban address authorization through:

```rust
address.require_auth();
```

This requires the specified address to authorize the invocation.

The contract also uses application-level authorization checks to ensure that the authenticated address has the appropriate protocol role.

Authentication and role authorization serve different purposes:

- `require_auth()` establishes that the address authorized the invocation.
- `require_admin()` verifies that the address matches the stored administrator.
- `require_escrow_contract()` verifies that the caller matches the configured escrow contract.

A successful authentication check does not automatically grant administrative or escrow privileges.

## 3. Complete Authorization Gate Reference

The current settlement implementation contains seven externally exposed functions that explicitly invoke `require_auth()`.

| Function | Required authorization | Purpose |
|---|---|---|
| `set_supported_asset` | Admin | Configure supported assets |
| `set_router` | Admin | Configure the swap router |
| `set_escrow_contract` | Admin | Configure the authorized escrow contract |
| `set_supported_asset_pair` | Admin | Enable or disable asset pairs |
| `register_driver_preference` | Driver | Register the driver's preferred asset |
| `set_platform_fee_bps` | Admin | Configure platform settlement fees |
| `execute_settlement_swap` | Escrow contract | Execute settlement transfers and swaps |

### 3.1 set_supported_asset

```rust
admin.require_auth();
require_admin(&env, &admin);
```

Only the stored administrator can enable or disable an asset in the supported asset configuration.

The supported asset values are:

- XLM
- USDC
- NGNC
- KES

The administrator must first authenticate, after which the contract verifies the stored administrator address.

### 3.2 set_router

```rust
admin.require_auth();
require_admin(&env, &admin);
```

Only the administrator can configure the address of the settlement router.

The router is used for:

- Obtaining swap estimates.
- Executing cross-asset swaps.

### 3.3 set_escrow_contract

```rust
admin.require_auth();
require_admin(&env, &admin);
```

Only the administrator can configure the escrow contract authorized to execute settlement swaps.

This configuration establishes the trusted contract-to-contract authorization boundary.

### 3.4 set_supported_asset_pair

```rust
admin.require_auth();
require_admin(&env, &admin);
```

Only the administrator can register or remove a supported source/destination asset pair.

Identical source and destination addresses are rejected when registering a pair.

Supported pairs are stored in persistent contract storage.

### 3.5 register_driver_preference

```rust
driver.require_auth();
```

A driver must authorize the registration of their preferred settlement asset.

The preference is stored under the driver's address.

This prevents another account from registering a preference on behalf of the driver without their authorization.

### 3.6 set_platform_fee_bps

```rust
admin.require_auth();
require_admin(&env, &admin);
```

Only the administrator can configure the platform settlement fee.

The maximum accepted fee is 1,000 basis points (10%).

Values exceeding this limit cause `SettlementError::InvalidAmount`.

### 3.7 execute_settlement_swap

```rust
caller.require_auth();
require_escrow_contract(&env, &caller);
```

Settlement execution requires two checks:

1. The caller must authorize the invocation.
2. The caller must match the configured escrow contract address.

An ordinary user, driver, or unrelated contract cannot directly execute a settlement swap through this entrypoint.

Unauthorized callers receive `SettlementError::Unauthorized`.

## 4. Initialization and Administrative Trust

The contract is initialized through:

```rust
pub fn init(env: Env, admin: Address)
```

Initialization checks whether an administrator has already been configured.

If the contract has already been initialized, it returns:

`SettlementError::AlreadyInitialized`

Otherwise, it stores the administrator and initializes the supported asset flags to false.

**Important:** `init()` does not explicitly call `admin.require_auth()` in the current implementation.

Consequently, deployment and initialization must be handled through a trusted deployment process. The supplied administrator address should be verified before initialization.

The initialization function must not be documented as having an explicit Soroban authentication gate that does not exist in the source.

## 5. Escrow-Only Authorization

The settlement contract is designed to receive settlement requests from the configured escrow contract.

The authorization check is implemented by:

```rust
fn require_escrow_contract(env: &Env, caller: &Address) {
    let escrow_contract: Address = get_escrow_contract(env);

    if escrow_contract != *caller {
        panic_with_error!(env, SettlementError::Unauthorized);
    }
}
```

The configured escrow contract address is retrieved from instance storage.

The settlement execution function calls this check before performing settlement operations.

### 5.1 Escrow integration

The escrow contract integrates with the settlement contract through its payout logic.

In:

`contracts/escrow_contract/lib.rs`

The `payout_driver` function:

1. Checks whether a settlement contract is configured.
2. Retrieves the driver's preferred asset.
3. Compares the preferred asset with the original escrow token.
4. Invokes `execute_settlement_swap` when conversion is required.
5. Uses the normal token transfer path when no conversion is required.

The escrow contract passes its own current contract address as the settlement caller.

This is important because the settlement contract checks the caller against the configured escrow contract address.

### 5.2 Security implications

The escrow-only restriction ensures that:

- Settlement cannot be initiated by arbitrary external accounts.
- Drivers cannot directly transfer escrow-held funds through the settlement execution entrypoint.
- Unrelated contracts cannot impersonate the configured escrow contract.
- Settlement execution remains integrated with the escrow payout lifecycle.

The administrator should configure the correct escrow contract address before settlement functionality is used.

## 6. Supported Asset Controls

The settlement contract distinguishes between supported asset types and supported asset pairs.

### 6.1 Supported asset types

The `SupportedAsset` enum defines:

```rust
pub enum SupportedAsset {
    Xlm,
    Usdc,
    Ngnc,
    Kes,
}
```

These values are configured through `set_supported_asset()`.

Their configuration is stored using the corresponding `DataKey` values.

### 6.2 Supported asset pairs

The contract maintains a separate persistent storage mapping:

```rust
AssetPair(Address, Address)
```

A pair is checked through:

```rust
require_supported_pair(
    &env,
    &source_asset,
    &destination_asset,
);
```

If the source and destination addresses are identical, the helper permits the operation.

Otherwise, the pair must exist in persistent storage and have a true supported value.

An unsupported pair produces:

`SettlementError::UnsupportedAssetPair`

### 6.3 Pair registration

The administrator manages pairs through:

```rust
set_supported_asset_pair(
    env,
    admin,
    source_asset,
    destination_asset,
    supported,
)
```

When `supported` is true, the pair is stored.

When `supported` is false, the pair is removed.

The registration function rejects identical source and destination addresses.

### 6.4 Pair validation coverage

| Operation | Supported-pair validation |
|---|---|
| `calculate_swap_estimate` | Required for different assets |
| `execute_settlement_swap` | Required for different assets |
| Same-asset estimate | Pair validation bypassed |
| Same-asset settlement | Pair validation bypassed |
| `is_supported_asset_pair` | Returns true for identical assets |

The supported asset flag and supported pair mapping are separate controls.

Enabling an asset does not automatically enable every possible pair involving that asset.

## 7. Amount Validation

The settlement contract uses `require_positive_amount()` to reject zero or negative input amounts.

The validation is applied to:

- `calculate_swap_estimate`
- `execute_settlement_swap`

Invalid input produces:

`SettlementError::InvalidAmount`

Additionally, `execute_settlement_swap()` rejects a negative `min_amount_out`.

A zero minimum output is permitted.

## 8. Slippage Protection

The settlement contract uses `min_amount_out` to protect against receiving less than the minimum acceptable output.

### 8.1 Same-asset settlement

When source and destination assets are identical:

```rust
if amount_in < min_amount_out {
    panic_with_error!(
        &env,
        SettlementError::SlippageExceeded
    );
}
```

The original amount is compared with the minimum output before transfers are performed.

### 8.2 Cross-asset settlement

For different assets, the contract:

1. Validates the supported asset pair.
2. Requests an estimated output from the router.
3. Compares the estimate against `min_amount_out`.
4. Rejects the operation if the estimate is insufficient.
5. Transfers the source asset into the settlement contract.
6. Approves the router to spend the source asset.
7. Invokes the router swap.
8. Processes the returned output and platform fee.

If the estimated output is below the minimum, the contract raises:

`SettlementError::SlippageExceeded`

The pre-swap check prevents the contract from proceeding with a swap whose quoted output is already below the requested minimum.

## 9. Platform Fee Controls

Platform fees are configured in basis points.

One basis point represents 0.01%.

Examples:

| Basis points | Percentage |
|---|---:|
| 50 | 0.5% |
| 100 | 1% |
| 200 | 2% |
| 500 | 5% |
| 1,000 | 10% |

The maximum fee is 1,000 basis points.

The fee is calculated as:

```rust
let fee: i128 =
    (amount * fee_bps as i128) / 10000;
```

The contract deducts the fee from the settlement amount and transfers it to the stored administrator address.

The recipient receives the net amount after fees.

When the configured fee is zero, the full settlement amount is transferred.

## 10. Failure Atomicity

Soroban contract execution is transactional.

When a contract invocation fails and the failure propagates, the transaction's state changes are rolled back.

This is important for settlement operations involving:

- Token transfers.
- Token approvals.
- Router invocations.
- Escrow-to-settlement contract calls.
- Settlement storage changes.
- Event publication.

### 10.1 Quote validation failure

If the router quote is below `min_amount_out`, the contract raises `SlippageExceeded`.

The failure occurs before the source asset is transferred into the settlement contract.

### 10.2 Router invocation failure

If the router invocation fails and the error propagates, the transaction is reverted.

The preceding state changes in that transaction are rolled back.

### 10.3 Router returns insufficient output

The current implementation has an explicit fallback branch:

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

This branch attempts to pay the recipient in the original asset instead of the destination asset.

This is a fallback path, not a propagated transaction failure.

Its success depends on the original asset remaining available at the settlement contract when the fallback transfer is attempted.

The code does not establish that every router implementation will preserve the full source balance or compensate for a partial swap. A router that consumes source tokens before returning insufficient output may cause the fallback transfer to fail.

Therefore, this fallback must not be described as a universally guaranteed refund.

### 10.4 Token transfer failure

Token transfer failures that propagate from the token contract cause the settlement invocation to fail.

The transaction rollback mechanism protects against partially committed settlement state.

### 10.5 Cross-contract execution

The escrow contract invokes the settlement contract during driver payout.

If the settlement invocation fails and the error propagates, the enclosing Soroban transaction is rolled back rather than committing a partially completed payout.

### 10.6 Atomicity guarantees and limitations

| Scenario | Expected behaviour |
|---|---|
| Invalid amount | Reject before settlement |
| Unsupported pair | Reject before swap |
| Quote below minimum | Reject before source transfer |
| Router invocation panics | Propagated failure and transaction rollback |
| Router returns insufficient output | Execute original-asset fallback |
| Fallback transfer fails | Propagated failure and transaction rollback |
| Successful swap | Transfer net destination asset and fee |

The fallback branch should be distinguished from transaction rollback when documenting the contract's failure behaviour.

## 11. Settlement Error Reference

| Error | Code | Meaning |
|---|---:|---|
| `AlreadyInitialized` | 1 | Contract already initialized |
| `NotInitialized` | 2 | Required configuration is missing |
| `Unauthorized` | 3 | Caller lacks the required role |
| `UnsupportedAssetPair` | 4 | Asset pair is not supported |
| `InvalidAmount` | 5 | Invalid amount or fee configuration |
| `SlippageExceeded` | 6 | Output does not satisfy minimum |

## 12. Security Review Checklist

- [ ] Confirm that the administrator is correct during initialization.
- [ ] Configure the authorized escrow contract.
- [ ] Configure a trusted settlement router.
- [ ] Enable the required supported assets.
- [ ] Register supported source/destination asset pairs.
- [ ] Confirm that administrative functions require administrator authorization.
- [ ] Confirm that driver preferences require driver authorization.
- [ ] Confirm that settlement execution requires escrow authorization.
- [ ] Confirm that non-escrow callers are rejected.
- [ ] Confirm that zero and negative input amounts are rejected.
- [ ] Confirm that minimum output validation is enforced.
- [ ] Confirm that platform fee limits are enforced.
- [ ] Review router behaviour for insufficient-output fallback.
- [ ] Verify that propagated failures roll back the enclosing transaction.

## 13. Source References

- `contracts/settlement_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/shared_types/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

Architecture reference:

https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/docs/architecture/smart-contract-architecture.md

Settlement implementation:

https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/settlement_contract/lib.rs

Escrow integration:

https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/escrow_contract/lib.rs

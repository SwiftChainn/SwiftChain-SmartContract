
# Escrow get_status Placeholder and Stub Analysis

## 1. Overview

This document analyzes the current implementation of `get_status` in the escrow contract.

The function currently returns a hardcoded `DeliveryStatus::Pending` value without inspecting escrow storage or determining the actual state of any delivery.

This behavior is a known implementation limitation and should be treated as a placeholder rather than a reliable status-query mechanism.

## 2. Implementation Location

Source file:

`contracts/escrow_contract/lib.rs`

Contract:

`EscrowContract`

Function:

`get_status`

Current implementation:

```rust
pub fn get_status(_env: Env) -> DeliveryStatus {
    DeliveryStatus::Pending
}
```

## 3. Current Function Behavior

The current function has the following characteristics:

| Property | Current Behavior |
|---|---|
| Function name | `get_status` |
| Contract | `EscrowContract` |
| Input | `Env` |
| Return type | `DeliveryStatus` |
| Storage access | None |
| Delivery identifier | None |
| Escrow record lookup | None |
| Returned value | `DeliveryStatus::Pending` |

The function does not inspect:

- The persistent escrow record.
- The escrow status associated with a delivery.
- Whether escrow funds have been released.
- Whether funds have been refunded.
- Whether an escrow has been paused because of a dispute.

As a result, every successful invocation returns the same value regardless of the actual escrow lifecycle.

## 4. Known Limitation: Hardcoded Placeholder

The implementation is a stub.

Returning `DeliveryStatus::Pending` does not represent the real escrow state because `DeliveryStatus` describes the delivery lifecycle rather than the escrow lifecycle.

The shared types define two separate status models:

### Delivery lifecycle

`DeliveryStatus`:

- `Pending`
- `Active`
- `InTransit`
- `Delivered`
- `Disputed`
- `Cancelled`

### Escrow lifecycle

`EscrowStatus`, aliased to `EscrowState`:

- `Locked`
- `Paused`
- `Released`
- `Refunded`

The current function mixes these two concepts by returning a delivery status from an escrow contract without querying the delivery contract.

## 5. Intended Return Contract

A correct implementation must first establish what the function is intended to report.

There are two possible API designs.

### Option A: Return the Actual Escrow Status

If the function is intended to report the financial state of a specific escrow, its interface should accept a delivery identifier and return `EscrowStatus`.

Conceptual signature:

```rust
pub fn get_status(env: Env, delivery_id: u64) -> EscrowStatus
```

The implementation should:

1. Accept the relevant `delivery_id`.
2. Construct the escrow storage key using `escrow_key(delivery_id)`.
3. Retrieve the corresponding `EscrowRecord`.
4. Return the record's actual `status`.
5. Return the existing `DeliveryNotFound` error when the record does not exist.

Conceptual implementation:

```rust
pub fn get_status(env: Env, delivery_id: u64) -> EscrowStatus {
    Self::get_escrow(env, delivery_id).status
}
```

This is an illustrative implementation of the intended behavior, not a replacement committed as part of this documentation task.

### Option B: Return the Corresponding Delivery Status

If the intended API is specifically to expose the delivery lifecycle through the escrow contract, it must accept a delivery identifier and query the configured delivery contract.

Conceptual signature:

```rust
pub fn get_status(env: Env, delivery_id: u64) -> DeliveryStatus
```

This implementation would require:

1. A configured delivery-contract address.
2. A cross-contract call to the delivery contract.
3. A query of the delivery record associated with the supplied identifier.
4. A clearly defined error when the delivery cannot be found or the contract is not configured.

This option introduces a cross-contract dependency and should not be implemented without confirming the intended public API.

## 6. Important API Design Consideration

The current function signature is:

```rust
pub fn get_status(_env: Env) -> DeliveryStatus
```

It has no `delivery_id` parameter.

Consequently, it cannot determine which delivery or escrow record the caller wants to inspect.

Simply replacing `DeliveryStatus::Pending` with a storage lookup is insufficient because the escrow storage is indexed by delivery identifier.

The intended public contract should therefore be confirmed before changing the function signature.

Any signature change should also account for generated Soroban clients and existing off-chain integrations.

## 7. Implications for Off-Chain Consumers

Until the placeholder is replaced, consumers must not treat `get_status` as an authoritative representation of the delivery or escrow lifecycle.

Potential consequences include:

### Incorrect delivery tracking

A frontend may continue displaying a delivery as pending even when the delivery has already been completed.

### Incorrect financial reporting

An indexing service may incorrectly classify released, refunded, or paused escrows as pending.

### Incorrect settlement decisions

A backend service that relies on this function may make decisions using outdated or misleading status information.

### Incorrect analytics

Monitoring systems may produce inaccurate statistics for completed deliveries, disputes, refunds, and escrow releases.

## 8. Recommended Integration Approach

Until the function is properly implemented:

- Use `get_escrow(delivery_id)` to obtain the authoritative escrow record.
- Read its `status` field to determine the actual escrow lifecycle state.
- Use the delivery contract's `get_delivery(delivery_id)` to obtain the delivery state.
- Correlate both records using the same delivery identifier.
- Avoid using the current `get_status` result for financial or operational decisions.

## 9. Relevant Source Files

- `contracts/escrow_contract/lib.rs`
- `contracts/escrow_contract/test.rs`
- `contracts/shared_types/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

## 10. Conclusion

The current `get_status` function is a placeholder that always returns `DeliveryStatus::Pending`.

It does not inspect escrow storage and cannot distinguish between locked, paused, released, or refunded funds.

The recommended design for an escrow-specific status query is to accept a delivery identifier and return the actual `EscrowStatus` stored in the corresponding `EscrowRecord`.

Until that implementation is completed, consumers should rely on `get_escrow` for accurate escrow status information.

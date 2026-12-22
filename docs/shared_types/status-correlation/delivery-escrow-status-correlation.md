
# DeliveryStatus and EscrowStatus Correlation Map

## 1. Overview

This document describes the relationship between the delivery lifecycle managed by `delivery_contract` and the financial lifecycle managed by `escrow_contract`.

Both contracts maintain separate state machines. Although their states are expected to progress together during normal operations, they are not interchangeable and can diverge when administrative escrow operations or independent contract calls occur.

The purpose of this reference is to establish the expected relationship between delivery completion, cancellation, disputes, and escrow settlement.

## 2. Source Definitions

The shared state definitions are maintained in:

`contracts/shared_types/lib.rs`

### DeliveryStatus

The `DeliveryStatus` enum defines six delivery states:

| State | Description |
|---|---|
| `Pending` | Delivery has been created but a driver has not yet been assigned. |
| `Active` | A driver has been assigned to the delivery. |
| `InTransit` | The assigned driver has started the delivery journey. |
| `Delivered` | The recipient has confirmed successful delivery. |
| `Disputed` | A sender or recipient has raised a delivery dispute. |
| `Cancelled` | The delivery has been cancelled. |

### EscrowStatus

`EscrowStatus` is an alias for `EscrowState` in `contracts/shared_types/lib.rs`.

It defines four financial states:

| State | Description |
|---|---|
| `Locked` | Funds are held by the escrow contract and have not been settled. |
| `Paused` | Funds are temporarily frozen while a dispute is being handled. |
| `Released` | Funds have been settled through the escrow payout process. |
| `Refunded` | Funds have been returned or the escrow has been settled through a refund or split-resolution path. |

## 3. Expected State Correlation

The following table describes the expected relationship between delivery and escrow states.

| DeliveryStatus | Expected EscrowStatus | Explanation |
|---|---|---|
| `Pending` | `Locked` or no escrow record | Escrow may already have been funded, or funding may not yet have occurred. |
| `Active` | `Locked` | Driver assignment does not release the escrow funds. |
| `InTransit` | `Locked` | Funds remain protected while the delivery is in progress. |
| `Delivered` | `Released` | Recipient confirmation triggers escrow release. |
| `Disputed` | `Paused` | Raising a dispute pauses escrow settlement. |
| `Cancelled` | `Refunded` | Cancellation triggers an escrow refund. |

These are expected operational relationships, not a guarantee that every contract record will always contain matching states.

## 4. Lifecycle Alignment

### 4.1 Pending → Locked

When a delivery is created, its initial state is `Pending`.

The delivery contract stores the delivery record without automatically creating an escrow record inside the delivery creation function.

Once `create_escrow` is successfully executed in the escrow contract, the corresponding escrow record starts in `Locked`.

Therefore, a pending delivery can exist without an escrow record.

### 4.2 Active → Locked

When a driver is assigned, `assign_driver` validates the transition from `Pending` to `Active`.

The delivery contract updates the driver assignment and delivery state.

This operation does not release or refund escrow funds.

The expected escrow state remains `Locked`.

### 4.3 InTransit → Locked

When the assigned driver calls `mark_in_transit`, the delivery contract validates the transition from `Active` to `InTransit`.

The contract records the transit timestamp.

Escrow remains `Locked` because the delivery has not yet been confirmed by the recipient.

### 4.4 Delivered → Released

When the recipient calls `confirm_delivery`, the delivery contract:

1. Verifies the recipient's authorization.
2. Validates the transition to `Delivered`.
3. Calls `release_escrow` on the configured escrow contract.
4. Updates the delivery record to `Delivered` after the escrow call succeeds.

The escrow contract distributes the driver payout and applicable platform fee before updating the escrow state to `Released`.

The expected final relationship is:

`DeliveryStatus::Delivered` ↔ `EscrowStatus::Released`

### 4.5 Disputed → Paused

When an authorized sender or recipient raises a dispute, `raise_dispute` validates the delivery transition.

The delivery contract calls the escrow contract's `raise_dispute` function before updating its own delivery record.

The escrow record transitions from `Locked` to `Paused`.

The delivery record then transitions to `Disputed`.

This prevents ordinary escrow release while the dispute is unresolved.

### 4.6 Cancelled → Refunded

When the sender cancels an eligible delivery, `cancel_delivery` validates the transition and invokes `refund_escrow`.

The escrow contract refunds the sender and updates the escrow state to `Refunded`.

The delivery record is then updated to `Cancelled`.

The expected final relationship is:

`DeliveryStatus::Cancelled` ↔ `EscrowStatus::Refunded`

## 5. Delivery State Machine Validation

The delivery contract implements transition validation through:

`contracts/delivery_contract/lib.rs`

Function:

`validate_transition(from, to)`

The currently permitted transitions are:

| Current State | Permitted Next State |
|---|---|
| `Pending` | `Active`, `Cancelled` |
| `Active` | `InTransit`, `Disputed`, `Cancelled` |
| `InTransit` | `Delivered`, `Disputed` |
| `Disputed` | `Delivered`, `Cancelled` |
| `Delivered` | None |
| `Cancelled` | None |

Invalid transitions return `DeliveryError::InvalidState`.

This validation protects the delivery lifecycle independently of the escrow lifecycle.

It is important to note that the escrow contract also implements its own state validation. For example, `release_escrow` only accepts an escrow record in the `Locked` state, while `refund_escrow` accepts `Locked` or `Paused`.

## 6. Divergence and Edge Cases

The two state machines are related but are not automatically synchronized in every possible execution path.

### 6.1 Delivery Created Before Escrow Funding

A delivery can be stored as `Pending` before an escrow record exists.

This is not necessarily an inconsistency.

Off-chain consumers should distinguish between an absent escrow record and an escrow record with the `Locked` state.

### 6.2 Direct Escrow Operations

The escrow contract exposes operations independently of the delivery contract.

Examples include:

- `refund_escrow`
- `release_escrow`
- `freeze_funds`
- `resolve_dispute`
- `resolve_dispute_split`

Calling these functions directly does not automatically update the corresponding `DeliveryRecord`.

Consequently, an escrow may be `Released` or `Refunded` while the delivery remains in a previous state.

### 6.3 Dispute Resolution

The delivery contract can remain in `Disputed` after an administrator resolves the escrow dispute.

`resolve_dispute` can release funds to the driver or refund the sender.

However, the current implementation does not perform a corresponding delivery-state update.

The resulting state can therefore be:

- `Disputed` ↔ `Released`
- `Disputed` ↔ `Refunded`

### 6.4 Split Dispute Resolution

`resolve_dispute_split` distributes funds between the sender and driver.

The current implementation records the escrow status as `Refunded` after the split.

This means `Refunded` represents a completed refund-oriented settlement path, not necessarily a full refund of the original escrow amount.

The delivery record is not automatically updated by this operation.

### 6.5 Administrative Fund Freezing

`freeze_funds` can change a `Locked` escrow to `Paused` without changing the delivery state.

This can produce:

`DeliveryStatus::InTransit` ↔ `EscrowStatus::Paused`

The delivery may still appear active or in transit even though its funds have been frozen.

### 6.6 Failed Cross-Contract Calls

The delivery contract performs escrow operations before committing the corresponding delivery state changes in important lifecycle operations.

For example:

- `confirm_delivery` calls `release_escrow` before setting `Delivered`.
- `cancel_delivery` calls `refund_escrow` before setting `Cancelled`.
- `raise_dispute` calls `raise_dispute` on escrow before setting `Disputed`.

If the invoked escrow operation fails and its error propagates, the transaction is reverted, preventing the delivery update from being committed independently.

This ordering helps preserve consistency during normal cross-contract execution.

## 7. Recommendations for Off-Chain Consumers

Applications, indexers, dashboards, and backend services should:

1. Read delivery and escrow records independently.
2. Correlate both records using the same `delivery_id`.
3. Avoid assuming that delivery status alone determines whether funds have been settled.
4. Treat `Paused` as a restriction on escrow settlement, not necessarily a final delivery state.
5. Listen to delivery and escrow events when maintaining off-chain state.
6. Reconcile both contract records after administrative dispute resolution.
7. Distinguish full refunds from split dispute settlements using transaction events and payout details.

The `delivery_id` is the common identifier used to associate the two records.

## 8. Related Implementation References

- `contracts/shared_types/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/delivery_contract/test.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/escrow_contract/test.rs`
- `docs/architecture/smart-contract-architecture.md`

## 9. Conclusion

The delivery and escrow contracts implement separate but interconnected state machines.

The normal lifecycle follows:

`Pending → Active → InTransit → Delivered`

with the corresponding escrow progression:

`Locked → Released`

Disputes and cancellations introduce alternative settlement paths.

Maintaining awareness of the possible divergences is essential for accurate financial reporting, backend integrations, event indexing, and user-facing delivery tracking.

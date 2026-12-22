# Dispute Query and DisputeCase Fields

## 1. Overview

The `DisputeResolutionContract` exposes the `get_dispute` query function for retrieving the on-chain dispute record associated with a delivery.

The query allows applications, administrators, indexers, and other off-chain consumers to inspect the current dispute status and the information recorded when a dispute was raised.

**Contract:** `DisputeResolutionContract`

**Implementation:** `contracts/dispute_resolution_contract/lib.rs`

**Storage:** Soroban persistent contract storage.

## 2. get_dispute Function

### Function Signature

```rust
pub fn get_dispute(env: Env, delivery_id: DeliveryId) -> DisputeCase
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban execution environment used to access contract storage. |
| `delivery_id` | `DeliveryId` | Identifier of the delivery whose dispute record is requested. |

### Return Type

The function returns:

```rust
DisputeCase
```

The returned structure contains the stored dispute information, including its delivery identifier, status, creation timestamp, initiating address, and submitted evidence hashes.

### Implementation

The current implementation is:

```rust
pub fn get_dispute(env: Env, delivery_id: DeliveryId) -> DisputeCase {
    let dispute_key = DataKey::Dispute(delivery_id);

    env.storage()
        .persistent()
        .get(&dispute_key)
        .unwrap_or_else(|| {
            panic_with_error!(&env, SwiftChainError::DeliveryNotFound)
        })
}
```

The function performs the following operations:

1. Receives the delivery identifier.
2. Constructs the corresponding `DataKey::Dispute` storage key.
3. Reads the dispute record from persistent storage.
4. Returns the stored `DisputeCase` when a record exists.
5. Raises `SwiftChainError::DeliveryNotFound` when no record exists.

### Missing Dispute Records

The function does not return an `Option<DisputeCase>`.

A missing dispute causes the contract invocation to fail with:

```rust
SwiftChainError::DeliveryNotFound
```

Off-chain consumers should therefore handle unsuccessful contract reads instead of assuming that every delivery has an associated dispute.

## 3. DisputeCase Structure

The `DisputeCase` structure represents the on-chain state of an individual delivery dispute.

### Rust Definition

```rust
#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct DisputeCase {
    pub delivery_id: DeliveryId,
    pub status: DisputeStatus,
    pub raised_at: u64,
    pub raised_by: Address,
    pub evidence_hashes: Vec<BytesN<32>>,
}
```

### Field Reference

| Field | Type | Description |
|---|---|---|
| `delivery_id` | `DeliveryId` | Identifies the delivery associated with the dispute. |
| `status` | `DisputeStatus` | Represents the current dispute resolution state. |
| `raised_at` | `u64` | Ledger timestamp recorded when the dispute was raised. |
| `raised_by` | `Address` | Address of the sender or recipient who initiated the dispute. |
| `evidence_hashes` | `Vec<BytesN<32>>` | Collection of 32-byte hashes representing submitted evidence references. |

### delivery_id

Identifies the delivery associated with the dispute.

The same identifier is used when constructing the persistent storage key:

```rust
DataKey::Dispute(delivery_id)
```

It also connects the dispute record to the corresponding delivery and escrow operations.

### status

Represents the current resolution state.

The contract defines the following statuses:

```rust
#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
pub enum DisputeStatus {
    Open,
    ResolvedRefund,
    ResolvedPayout,
    Split,
}
```

| Status | Meaning |
|---|---|
| `Open` | A dispute has been raised and is awaiting administrator resolution. |
| `ResolvedRefund` | The administrator resolved the dispute through the sender refund path. |
| `ResolvedPayout` | The administrator resolved the dispute by releasing the escrow to the driver. |
| `Split` | The administrator resolved the dispute by splitting escrow funds between the sender and driver. |

A dispute is initially created with:

```rust
status: DisputeStatus::Open
```

The resolution functions update this field according to the selected settlement path.

### raised_at

Stores the Soroban ledger timestamp at which the dispute was raised.

The contract obtains this value through:

```rust
env.ledger().timestamp()
```

This field can help off-chain applications establish when the dispute entered the resolution process.

### raised_by

Stores the address that initiated the dispute.

The `raise_dispute` function permits the original sender or recipient to initiate the dispute, subject to delivery-state and time-limit validation.

### evidence_hashes

Stores the hashes submitted through `add_evidence_hash`.

Each evidence hash uses:

```rust
BytesN<32>
```

This represents a fixed-length 32-byte value.

The contract appends submitted hashes to the collection:

```rust
dispute.evidence_hashes.push_back(evidence_hash.clone());
```

The dispute contract stores the hashes, not the underlying evidence documents or files.

Off-chain applications must maintain access to the corresponding evidence content and use the stored hashes as references for verification.

## 4. reason_code Field Semantics

### Current Implementation Status

The current `DisputeCase` structure does not define a `reason_code` field.

Its existing fields are:

- `delivery_id`
- `status`
- `raised_at`
- `raised_by`
- `evidence_hashes`

Consequently, `reason_code` is not currently an on-chain field that can be returned by `get_dispute`.

Documentation consumers and SDK integrations must not assume that the contract returns a reason code.

### Distinction Between Dispute Status and Reason Code

A dispute status describes the lifecycle or resolution outcome.

A reason code would describe the underlying reason for initiating or resolving a dispute.

These concepts are different:

| Concept | Purpose | Current implementation |
|---|---|---|
| `DisputeStatus` | Describes the dispute lifecycle and outcome. | Implemented. |
| `reason_code` | Would identify the reason associated with a dispute. | Not currently implemented in `DisputeCase`. |
| `evidence_hashes` | References submitted evidence. | Implemented. |

If structured reason codes are introduced in a future contract update, the Rust structure, storage representation, contract interface, and associated tests should be updated together.

Such a change is outside the scope of this documentation.

## 5. Persistent Storage

Dispute records are stored using the following storage key:

```rust
#[derive(Clone)]
pub enum DataKey {
    // Other contract keys...
    Dispute(DeliveryId),
}
```

When a dispute is created, the contract persists its record:

```rust
env.storage().persistent().set(&dispute_key, &dispute);
```

The contract also extends the record's time-to-live:

```rust
env.storage()
    .persistent()
    .extend_ttl(&dispute_key, 518400, 518400);
```

The `get_dispute` function reads the existing persistent record without changing its dispute fields.

## 6. Off-Chain Read Usage

The `get_dispute` function is useful for applications that need to retrieve dispute information without initiating a state-changing operation.

Typical consumers include:

- Frontend dispute dashboards.
- Administrator resolution interfaces.
- Delivery tracking applications.
- Backend services.
- Blockchain indexers and monitoring services.
- Reporting and audit applications.

### Example Soroban Contract Client Usage

The generated contract client can be used to retrieve a dispute:

```rust
let dispute = dispute_client.get_dispute(&delivery_id);

let current_status = dispute.status;
let submitted_evidence = dispute.evidence_hashes.len();
```

The exact client type and import depend on the generated bindings used by the application.

### Off-Chain Read Flow

```text
Frontend / Backend / Indexer
          |
          v
   Soroban RPC Provider
          |
          v
 Dispute Contract Invocation
          |
          v
       get_dispute
          |
          v
  Persistent Storage Lookup
          |
          v
     DisputeCase Result
          |
          v
   Off-Chain Application
```

### Recommended Consumer Behavior

Off-chain consumers should:

1. Obtain the deployed dispute contract address.
2. Supply the appropriate `DeliveryId`.
3. Invoke `get_dispute` through a supported Soroban RPC or generated client.
4. Handle contract invocation errors.
5. Decode the returned `DisputeCase`.
6. Display the current dispute status and associated metadata.
7. Avoid assuming that an unimplemented `reason_code` field is available.

A read-only query does not require an administrator to authorize a dispute resolution operation.

## 7. Related Contract Functions

| Function | Purpose |
|---|---|
| `raise_dispute` | Creates a new dispute record. |
| `add_evidence_hash` | Appends an evidence hash to an open dispute. |
| `resolve_dispute_refund_sender` | Resolves a dispute through the sender refund path. |
| `resolve_dispute_pay_driver` | Resolves a dispute through the driver payout path. |
| `resolve_dispute_split_funds` | Resolves a dispute through split settlement. |
| `get_dispute` | Retrieves an existing dispute record. |

## 8. Source References

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/dispute_resolution_contract/test.rs`
- `contracts/shared_types/lib.rs`
- `docs/architecture/smart-contract-architecture.md`



# Dispute Evidence Submission and Hash Storage

## Overview

The `add_evidence_hash` function allows an authorized dispute participant to submit an evidence hash to an existing dispute.

Instead of storing the original evidence document, image, or file directly on-chain, the dispute resolution contract stores a fixed-length cryptographic hash.

Evidence hashes are maintained as part of the corresponding `DisputeCase` record.

The implementation is located in:

`contracts/dispute_resolution_contract/lib.rs`

## 1. Function signature

```rust
pub fn add_evidence_hash(
    env: Env,
    caller: Address,
    delivery_id: DeliveryId,
    evidence_hash: BytesN<32>,
)
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `env` | `Env` | Soroban contract execution environment. |
| `caller` | `Address` | Account submitting the evidence hash. |
| `delivery_id` | `DeliveryId` | Identifier of the dispute receiving the evidence. |
| `evidence_hash` | `BytesN<32>` | Fixed-length 32-byte evidence hash. |

## 2. Authorization requirements

The function first requires transaction authorization:

```rust
caller.require_auth();
```

It then retrieves the dispute record from persistent storage:

```rust
let mut dispute: DisputeCase = env
    .storage()
    .persistent()
    .get(&dispute_key)
    .unwrap_or_else(|| {
        panic_with_error!(&env, SwiftChainError::DeliveryNotFound)
    });
```

The delivery record is subsequently retrieved from the configured delivery contract.

The caller must match either the original sender or the intended recipient:

```rust
if caller != delivery.sender && caller != delivery.recipient {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}
```

### Authorized participants

- Original delivery sender.
- Intended delivery recipient.

### Unauthorized participants

- Assigned driver, unless also the sender or recipient.
- Unrelated external addresses.
- Accounts that cannot satisfy the contract's authorization requirements.

The dispute administrator does not automatically receive permission to submit evidence through this function.

## 3. Dispute state requirement

Evidence can only be added while the dispute status is:

```rust
DisputeStatus::Open
```

The implementation checks:

```rust
if dispute.status != DisputeStatus::Open {
    panic_with_error!(&env, SwiftChainError::InvalidState);
}
```

Consequently, evidence submission is rejected after the dispute has been finalized.

This prevents the evidence collection process from modifying a resolved dispute through the normal submission function.

## 4. Evidence hash format

The contract accepts:

```rust
BytesN<32>
```

This is a fixed-length Soroban byte array containing exactly 32 bytes.

A 32-byte value is 256 bits in length.

The type is suitable for storing the output of a 256-bit cryptographic hash, such as SHA-256.

### Example representation

A hexadecimal representation of a 32-byte hash contains 64 hexadecimal characters.

```text
a1b2c3d4e5f60718293a4b5c6d7e8f90123456789abcdef0123456789abcdef0
```

This is an illustrative format example, not a hash generated from an actual evidence file.

### Validation behavior

The Rust parameter type:

```rust
evidence_hash: BytesN<32>
```

enforces the fixed 32-byte length at the contract interface.

However, the current implementation does not independently:

- Calculate the hash from an uploaded file.
- Verify that the submitted hash corresponds to actual evidence.
- Enforce a particular hash algorithm.
- Validate a file's MIME type or size.
- Verify an off-chain document's existence.
- Reject duplicate evidence hashes.

Applications submitting evidence should calculate the hash from the evidence content before calling the contract.

The application should also retain the original evidence securely off-chain.

## 5. Evidence storage model

The `DisputeCase` structure contains:

```rust
pub struct DisputeCase {
    pub delivery_id: DeliveryId,
    pub status: DisputeStatus,
    pub raised_at: u64,
    pub raised_by: Address,
    pub evidence_hashes: Vec<BytesN<32>>,
}
```

The `evidence_hashes` field stores the submitted hashes in a Soroban vector.

When a dispute is initially created, the vector is empty:

```rust
evidence_hashes: Vec::new(&env),
```

Each successful evidence submission appends another hash to the existing vector.

### Storage characteristics

| Property | Implementation |
|---|---|
| Storage location | Persistent contract storage |
| Storage key | `DataKey::Dispute(delivery_id)` |
| Data structure | `DisputeCase` |
| Evidence collection | `Vec<BytesN<32>>` |
| Hash length | 32 bytes |
| Initial evidence count | Zero |
| Update operation | `push_back` |

The evidence files themselves are not stored in this vector.

## 6. Evidence submission process

The contract appends the new evidence hash:

```rust
dispute.evidence_hashes.push_back(
    evidence_hash.clone()
);
```

The complete updated dispute record is then persisted:

```rust
env.storage()
    .persistent()
    .set(&dispute_key, &dispute);
```

The contract extends the storage TTL:

```rust
env.storage().persistent().extend_ttl(
    &dispute_key,
    518400,
    518400,
);
```

This preserves the updated evidence collection as part of the existing dispute record.

### Submission sequence

```text
Participant submits transaction
            |
            v
      Require caller auth
            |
            v
      Load dispute record
            |
            v
       Check Open status
            |
            v
     Retrieve delivery record
            |
            v
  Verify sender or recipient
            |
            v
    Append evidence hash
            |
            v
     Persist dispute record
            |
            v
        Extend TTL
            |
            v
       Publish event
```

## 7. Evidence-added event

After successfully storing the new hash, the contract publishes:

```rust
env.events().publish(
    (Symbol::new(&env, "evidence_added"), delivery_id),
    (caller, delivery_id, evidence_hash),
);
```

### Event structure

| Component | Value |
|---|---|
| Event topic | `evidence_added` |
| Delivery identifier | `delivery_id` |
| Event data | `(caller, delivery_id, evidence_hash)` |

This event allows off-chain indexers to detect evidence submissions and associate the hash with the relevant dispute.

## 8. Failure conditions

| Condition | Expected error or behavior |
|---|---|
| Caller authorization fails | Authorization failure |
| Dispute record does not exist | `SwiftChainError::DeliveryNotFound` |
| Dispute is not Open | `SwiftChainError::InvalidState` |
| Caller is neither sender nor recipient | `SwiftChainError::Unauthorized` |
| Delivery lookup fails | Propagated contract failure |
| Evidence hash does not satisfy the required 32-byte type | Contract interface validation failure |

A failed transaction does not commit the attempted evidence update.

## 9. Off-chain evidence verification

The contract stores evidence hashes rather than the underlying documents.

A recommended application-level workflow is:

1. The participant selects an evidence file.
2. The application calculates a SHA-256 hash of the file bytes.
3. The application stores the original file in an appropriate off-chain storage system.
4. The application submits the 32-byte hash to `add_evidence_hash`.
5. The contract records the hash in the dispute.
6. A verifier can later hash the retrieved evidence file and compare the result with the on-chain value.

A matching hash provides evidence that the retrieved file has the same content as the content originally hashed, assuming a secure hash algorithm and correct handling of the file bytes.

The contract itself does not perform the off-chain retrieval or comparison.

## 10. Source references

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/dispute_resolution_contract/test.rs`
- `contracts/shared_types/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

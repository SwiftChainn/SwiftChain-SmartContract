
# DeliveryId Newtype Wrapper Reference

## 1. Overview

`DeliveryId` is a strongly typed identifier defined in the SwiftChain shared types library.

It wraps a primitive Rust `u64` value to provide a dedicated type for identifying deliveries throughout the smart contract system.

Its implementation is located in:

`contracts/shared_types/lib.rs`

The definition is:

```rust
#[contracttype]
#[derive(Copy, Clone, Debug, Eq, PartialEq, PartialOrd, Ord)]
pub struct DeliveryId(pub u64);
```

The newtype is used to distinguish delivery identifiers from arbitrary numeric values while retaining convenient conversion and comparison operations.

## 2. Why DeliveryId Exists

Using raw `u64` values for every identifier can make contract interfaces difficult to understand and maintain.

For example:

```rust
fn get_delivery(delivery_id: u64)
```

A raw `u64` does not communicate whether the number represents:

- A delivery identifier.
- A timestamp.
- A counter.
- Another numeric value.

The `DeliveryId` newtype provides semantic meaning to the identifier.

Instead of accepting an arbitrary numeric value as the delivery identifier, functions can explicitly accept `DeliveryId`.

```rust
fn get_delivery(delivery_id: DeliveryId)
```

This improves:

- Type safety.
- Code readability.
- API clarity.
- Maintainability.
- Consistency between contracts.
- Storage key organization.

## 3. Struct Definition

```rust
#[contracttype]
#[derive(Copy, Clone, Debug, Eq, PartialEq, PartialOrd, Ord)]
pub struct DeliveryId(pub u64);
```

### 3.1 Inner value

The wrapper contains one field:

```rust
pub u64
```

This is the underlying numeric delivery identifier.

### 3.2 Soroban contracttype

The `#[contracttype]` attribute makes the type available to Soroban's contract type serialization and interface mechanisms.

It allows `DeliveryId` to be used in contract-facing data structures and function arguments.

### 3.3 Derived traits

The type derives several Rust traits:

| Trait | Purpose |
|---|---|
| `Copy` | Allows inexpensive copying of the identifier |
| `Clone` | Allows explicit cloning |
| `Debug` | Supports debugging output |
| `Eq` | Supports equality comparisons |
| `PartialEq` | Supports equality comparisons |
| `PartialOrd` | Supports partial ordering |
| `Ord` | Supports total ordering |

These traits make the identifier convenient to use without exposing it as an ordinary untyped number everywhere.

## 4. DeliveryId::new()

The constructor is:

```rust
impl DeliveryId {
    pub fn new(value: u64) -> Self {
        Self(value)
    }
}
```

### Purpose

`new()` creates a `DeliveryId` from a raw `u64`.

### Example

```rust
let delivery_id = DeliveryId::new(42);
```

The resulting value represents delivery identifier 42.

The constructor provides an explicit way to create the strongly typed identifier.

## 5. DeliveryId::value()

The value accessor is:

```rust
pub fn value(self) -> u64 {
    self.0
}
```

### Purpose

`value()` extracts the underlying `u64` from a `DeliveryId`.

### Example

```rust
let delivery_id = DeliveryId::new(42);

let raw_id = delivery_id.value();

assert_eq!(raw_id, 42);
```

This is useful when interacting with existing interfaces that expect a primitive numeric identifier.

Because `DeliveryId` implements `Copy`, calling this accessor does not prevent subsequent use of the original identifier.

## 6. Conversion Implementations

The implementation provides two `From` conversions.

### 6.1 From<u64> for DeliveryId

```rust
impl From<u64> for DeliveryId {
    fn from(value: u64) -> Self {
        Self::new(value)
    }
}
```

This allows a raw numeric identifier to be converted into a `DeliveryId`.

Example:

```rust
let delivery_id = DeliveryId::from(42);
```

The conversion is also supported through:

```rust
let delivery_id: DeliveryId = 42u64.into();
```

### 6.2 From<DeliveryId> for u64

```rust
impl From<DeliveryId> for u64 {
    fn from(value: DeliveryId) -> Self {
        value.0
    }
}
```

This allows a `DeliveryId` to be converted back into its underlying numeric representation.

Example:

```rust
let delivery_id = DeliveryId::new(42);

let raw_id = u64::from(delivery_id);
```

The resulting raw value is 42.

### 6.3 Conversion summary

| Conversion | Implementation | Result |
|---|---|---|
| `u64` to `DeliveryId` | `From<u64> for DeliveryId` | Strongly typed identifier |
| `DeliveryId` to `u64` | `From<DeliveryId> for u64` | Raw numeric identifier |

There are two `From` implementations in the current source, covering both conversion directions.

## 7. PartialEq Implementations

The implementation provides two equality comparisons.

These allow `DeliveryId` and `u64` values to be compared directly.

### 7.1 PartialEq<u64> for DeliveryId

```rust
impl PartialEq<u64> for DeliveryId {
    fn eq(&self, other: &u64) -> bool {
        self.0 == *other
    }
}
```

This allows a `DeliveryId` to be compared with a raw `u64`.

Example:

```rust
let delivery_id = DeliveryId::new(42);

assert_eq!(delivery_id, 42);
```

### 7.2 PartialEq<DeliveryId> for u64

```rust
impl PartialEq<DeliveryId> for u64 {
    fn eq(&self, other: &DeliveryId) -> bool {
        *self == other.0
    }
}
```

This provides the reverse comparison.

Example:

```rust
let delivery_id = DeliveryId::new(42);

assert_eq!(42u64, delivery_id);
```

### 7.3 Equality summary

| Comparison | Supported |
|---|---|
| `DeliveryId == DeliveryId` | Yes |
| `DeliveryId == u64` | Yes |
| `u64 == DeliveryId` | Yes |

These implementations improve convenience when comparing identifiers with existing numeric values.

## 8. Use in Storage Keys

`DeliveryId` is used as a component of the shared storage key enum.

The implementation is:

```rust
#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
pub enum StorageKey {
    Admin,
    Delivery(DeliveryId),
    Escrow(DeliveryId),
    DriverProfile(Address),
    ProtocolConfig,
}
```

Two storage key variants use `DeliveryId`:

- `StorageKey::Delivery(DeliveryId)`
- `StorageKey::Escrow(DeliveryId)`

This provides a consistent identifier type for delivery records and their corresponding escrow records.

### 8.1 delivery_key()

```rust
pub fn delivery_key(id: impl Into<DeliveryId>) -> StorageKey {
    StorageKey::Delivery(id.into())
}
```

This helper creates a delivery storage key.

Example:

```rust
let key = delivery_key(DeliveryId::new(42));
```

### 8.2 escrow_key()

```rust
pub fn escrow_key(id: impl Into<DeliveryId>) -> StorageKey {
    StorageKey::Escrow(id.into())
}
```

This helper creates an escrow storage key.

Example:

```rust
let key = escrow_key(DeliveryId::new(42));
```

### 8.3 Storage benefits

Using the same newtype in both storage key variants provides:

- Consistent delivery identification.
- Clear separation between delivery and escrow records.
- Reduced ambiguity when constructing storage keys.
- A shared identifier representation across contracts.

The storage key variant distinguishes the record type, while the `DeliveryId` identifies the associated delivery.

## 9. Use in DeliveryRecord

The shared delivery record uses `DeliveryId` directly:

```rust
#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct DeliveryRecord {
    pub delivery_id: DeliveryId,
    pub sender: Address,
    pub recipient: Address,
    pub driver: Option<Address>,
    pub status: DeliveryStatus,
    pub metadata: DeliveryMetadata,
    pub created_at: u64,
    pub delivered_at: Option<u64>,
    pub transit_started_at: Option<u64>,
}
```

The `delivery_id` field identifies the delivery record.

Using the newtype ensures that the record's identifier is explicitly represented as a delivery identifier rather than an arbitrary numeric value.

## 10. Consumption in Delivery Contract

The delivery contract imports and re-exports the shared identifier:

```rust
pub use shared_types::{
    DeliveryId,
    DeliveryStatus,
    DeliveryRecord
};
```

The `DeliveryId` type is used in delivery operations.

Examples include:

### 10.1 Creating a delivery

```rust
pub fn create_delivery(
    env: Env,
    sender: Address,
    recipient: Address,
    metadata: DeliveryMetadata,
) -> DeliveryId
```

The contract generates an identifier from its delivery counter:

```rust
let delivery_id = DeliveryId::from(counter);
```

The resulting identifier is returned to the caller.

### 10.2 Assigning a driver

```rust
pub fn assign_driver(
    env: Env,
    caller: Address,
    delivery_id: DeliveryId,
    driver: Address
)
```

The typed identifier is used to locate the corresponding delivery record.

### 10.3 Confirming a delivery

```rust
pub fn confirm_delivery(
    env: Env,
    recipient: Address,
    delivery_id: DeliveryId
)
```

The recipient confirms the delivery using the strongly typed identifier.

### 10.4 Raising a dispute

```rust
pub fn raise_dispute(
    env: Env,
    caller: Address,
    delivery_id: DeliveryId
)
```

The same identifier is used to locate the delivery and associated escrow record.

## 11. Cross-Contract Argument Conversion

The delivery contract also interacts with the escrow contract.

The delivery contract accepts `DeliveryId` in its public functions.

However, the existing escrow integration invokes escrow functions using a raw `u64`.

For example:

```rust
u64::from(delivery_id).into_val(&env)
```

This conversion is used when invoking:

- `refund_escrow`
- `release_escrow`
- `raise_dispute`

The conversion allows the delivery contract to maintain a strongly typed identifier internally while preserving compatibility with the existing escrow function signatures.

The escrow contract currently uses `u64` delivery identifiers in its relevant entrypoints and storage helpers.

This is an important interface distinction:

- Delivery contract: `DeliveryId`
- Escrow contract: `u64`
- Conversion boundary: `u64::from(delivery_id)`

The conversion should remain explicit when maintaining this cross-contract interface.

## 12. Related Tests

The shared types library includes the following test:

```rust
#[test]
fn delivery_id_wraps_raw_u64() {
    let delivery_id = DeliveryId::new(42);

    assert_eq!(delivery_id, 42);
    assert_eq!(u64::from(delivery_id), 42);
}
```

This test verifies:

1. Construction through `DeliveryId::new()`.
2. Equality between `DeliveryId` and `u64`.
3. Conversion from `DeliveryId` to `u64`.

The shared types library also contains:

```rust
fn storage_key_helpers_construct_expected_variants()
```

This test verifies that `delivery_key()` and `escrow_key()` construct the expected storage key variants.

The delivery contract test module exercises delivery lifecycle operations using the shared `DeliveryId` type.

## 13. Design Considerations

### Type safety

The newtype gives delivery identifiers a distinct semantic type.

This reduces accidental mixing of unrelated numeric values.

### Compatibility

The `From` implementations make it straightforward to integrate with existing functions that use raw `u64` values.

### Storage consistency

Both delivery and escrow storage key variants use the same identifier type.

### API clarity

Contract interfaces can explicitly communicate that a parameter represents a delivery identifier.

### Maintainability

If the identifier representation changes in the future, the newtype provides a central abstraction point.

Such a change would still require careful consideration of existing serialized contract interfaces and storage compatibility.

## 14. Source References

- `contracts/shared_types/lib.rs`
- `contracts/delivery_contract/lib.rs`
- `contracts/delivery_contract/test.rs`
- `contracts/escrow_contract/lib.rs`

Architecture reference:

https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/docs/architecture/smart-contract-architecture.md

Shared types implementation:

https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/shared_types/lib.rs

Delivery contract:

https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/delivery_contract/lib.rs

Escrow contract:

https://github.com/SwiftChainn/SwiftChain-SmartContract/blob/main/contracts/escrow_contract/lib.rs

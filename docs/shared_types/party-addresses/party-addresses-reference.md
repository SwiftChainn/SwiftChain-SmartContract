
# PartyAddresses Structural Grouping Reference

## 1. Overview

`PartyAddresses` is a shared data structure defined in the SwiftChain shared types library.

It groups the three primary participant addresses associated with a delivery:

- Sender
- Driver
- Recipient

Its implementation is located in:

`contracts/shared_types/lib.rs`

The structure is defined as:

```rust
#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct PartyAddresses {
    pub sender: Address,
    pub driver: Address,
    pub recipient: Address,
}
```

The purpose of this structure is to provide a consistent representation of the three delivery participants.

## 2. Struct Definition

```rust
#[contracttype]
#[derive(Clone, Debug, Eq, PartialEq)]
pub struct PartyAddresses {
    pub sender: Address,
    pub driver: Address,
    pub recipient: Address,
}
```

The structure contains three public fields.

Each field uses Soroban's `Address` type.

## 3. Field Reference

### 3.1 sender

```rust
pub sender: Address,
```

The `sender` field represents the account that initiates the delivery.

The sender is responsible for creating the delivery request and is associated with the original delivery payment and escrow funding process.

### 3.2 driver

```rust
pub driver: Address,
```

The `driver` field represents the account assigned to transport the delivery.

This address identifies the driver who is expected to fulfil the delivery assignment.

Unlike the `DeliveryRecord` driver field, the `PartyAddresses` driver field is not optional.

### 3.3 recipient

```rust
pub recipient: Address,
```

The `recipient` field represents the account expected to receive the delivery.

The recipient is associated with delivery confirmation and the completion of the delivery lifecycle.

## 4. Why PartyAddresses Exists

A delivery involves multiple participants.

Without a grouping structure, functions that require all three addresses may need to pass the sender, driver, and recipient independently.

For example:

```rust
fn process_delivery(
    sender: Address,
    driver: Address,
    recipient: Address,
)
```

A grouped representation allows these related values to be represented as one logical structure.

Example:

```rust
fn process_delivery(
    parties: PartyAddresses,
)
```

This improves:

- Structural organization.
- Parameter readability.
- Reusability.
- Consistency.
- Maintainability.
- Clarity when passing delivery participants together.

It also provides a common shared type that can be referenced by multiple contracts when required.

## 5. Relationship with DeliveryRecord

`PartyAddresses` exists alongside `DeliveryRecord` because the two structures serve different purposes.

### 5.1 DeliveryRecord

The existing delivery record is:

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

`DeliveryRecord` represents the complete state of a delivery.

It includes:

- Delivery identifier.
- Sender.
- Recipient.
- Optional driver.
- Delivery status.
- Delivery metadata.
- Creation timestamp.
- Delivery completion timestamp.
- Transit start timestamp.

### 5.2 PartyAddresses

`PartyAddresses` represents only the three participant addresses.

It does not contain:

- Delivery identifiers.
- Delivery status.
- Cargo metadata.
- Timestamps.
- Delivery lifecycle information.

### 5.3 Structural comparison

| Property | PartyAddresses | DeliveryRecord |
|---|---|---|
| Sender | Yes | Yes |
| Driver | Yes | Yes |
| Recipient | Yes | Yes |
| Driver optional | No | Yes |
| Delivery ID | No | Yes |
| Delivery status | No | Yes |
| Metadata | No | Yes |
| Timestamps | No | Yes |
| Primary purpose | Group participant addresses | Represent complete delivery state |

### 5.4 Why both structures are useful

`DeliveryRecord` is the main delivery state representation.

`PartyAddresses` provides a smaller grouping of participant addresses that can be reused independently when a function or interface only needs those addresses.

This separation avoids requiring the entire delivery record when only participant information is needed.

It also avoids duplicating delivery lifecycle and metadata fields in a participant-only structure.

An important distinction is that `PartyAddresses.driver` is a required address, whereas `DeliveryRecord.driver` is an `Option<Address>` because a newly created delivery may not yet have an assigned driver.

## 6. Soroban Serialization

The structure uses:

```rust
#[contracttype]
```

This attribute enables Soroban contract type serialization.

It allows the structure to participate in Soroban's contract-facing data representation.

The three fields are represented using Soroban-compatible `Address` values.

### 6.1 Serialization considerations

Because `PartyAddresses` is marked as a contract type:

- Its structure can be represented through Soroban's contract value serialization.
- Its fields are available as part of the serialized structure.
- It can be used in compatible contract interfaces and data structures.
- It can be passed between contracts when the corresponding interfaces use the same compatible type.

The `Clone`, `Debug`, and equality traits provide additional Rust-level usability.

The `#[contracttype]` attribute does not automatically create a contract function or register the structure as a public endpoint.

A contract must explicitly use the type in its interface or internal data model.

## 7. Current Contract Usage

The current shared types implementation defines `PartyAddresses` and includes a unit test verifying its fields.

The inspected delivery and escrow contract implementations do not currently use `PartyAddresses` in their production function signatures or stored record definitions.

This distinction is important when documenting its adoption.

### 7.1 Shared types

Location:

`contracts/shared_types/lib.rs`

The structure is declared in the shared library.

It is therefore available for import by other contracts that depend on `shared_types`.

### 7.2 Delivery contract

Location:

`contracts/delivery_contract/lib.rs`

The delivery contract currently uses `DeliveryRecord` directly.

Its delivery operations pass or retrieve the sender, driver, and recipient through the delivery record and individual function parameters.

The inspected implementation does not currently consume `PartyAddresses` directly.

### 7.3 Escrow contract

Location:

`contracts/escrow_contract/lib.rs`

The escrow contract uses `EscrowRecord` to represent escrow participants and financial state.

Its current record contains:

- Sender.
- Recipient.
- Driver.
- Token.
- Amount.
- Escrow status.
- Creation timestamp.
- Dispute information.

The inspected implementation does not currently use `PartyAddresses` directly.

### 7.4 Usage summary

| Component | Current relationship |
|---|---|
| `shared_types` | Declares `PartyAddresses` |
| `shared_types` tests | Tests its three fields |
| `delivery_contract` | Uses `DeliveryRecord` instead |
| `escrow_contract` | Uses `EscrowRecord` instead |
| Other production consumers | No direct consumer identified in the inspected contract source |

Future consumers can import the type from the shared types library when a function or data structure requires the three participant addresses together.

## 8. Existing Unit Test

The shared types library includes:

```rust
#[test]
fn party_addresses_preserve_fields() {
    let env = Env::default();

    let sender = Address::generate(&env);
    let driver = Address::generate(&env);
    let recipient = Address::generate(&env);

    let party_addresses = PartyAddresses {
        sender: sender.clone(),
        driver: driver.clone(),
        recipient: recipient.clone(),
    };

    assert_eq!(party_addresses.sender, sender);
    assert_eq!(party_addresses.driver, driver);
    assert_eq!(party_addresses.recipient, recipient);
}
```

### Test purpose

This test verifies that:

1. A sender address can be assigned.
2. A driver address can be assigned.
3. A recipient address can be assigned.
4. Each field retains the corresponding address.

The test confirms the basic field-preservation behaviour of the structure.

## 9. Design Considerations

### Grouping related values

The structure provides a single logical representation for the three delivery participants.

### Separation of concerns

It keeps participant addresses separate from delivery status, metadata, and lifecycle information.

### Reusability

Other contracts and interfaces can use the shared structure when all three addresses are required together.

### Type consistency

Using Soroban's `Address` type ensures that all participant fields use the same address representation.

### Optional driver distinction

`PartyAddresses` assumes that a driver address is available.

Functions dealing with deliveries that have not yet been assigned a driver should continue using the optional driver representation in `DeliveryRecord` or another appropriate interface.

### Adoption

The existence of the shared type does not mean every contract must immediately use it.

Its use should depend on whether the relevant contract interface benefits from grouping all three participant addresses.

## 10. Source References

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

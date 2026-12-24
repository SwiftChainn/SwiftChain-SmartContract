
# Arbitrator Whitelist Security

## Overview

The dispute resolution contract implements an administrator whitelist to restrict sensitive dispute-management operations to authorized addresses.

The whitelist determines which addresses can:

- Add other administrators.
- Remove existing administrators.
- Execute administrator-controlled dispute resolutions.
- Update the configured identity and reputation contract address.

The implementation is located in:

`contracts/dispute_resolution_contract/lib.rs`

The whitelist is managed through three primary functions:

```rust
add_admin()
remove_admin()
is_admin()
```

These functions work together to enforce administrator authorization throughout the dispute resolution lifecycle.

## 1. Administrator Storage

The dispute resolution contract defines its storage keys through:

```rust
#[contracttype]
#[derive(Clone)]
pub enum DataKey {
    Admin(Address),
    DeliveryContract,
    EscrowContract,
    IdentityReputationContract,
    DisputeTimeLimit,
    Dispute(DeliveryId),
}
```

Each administrator address is stored independently using:

```rust
DataKey::Admin(admin_address)
```

The value associated with the key is a boolean indicating whether the address is authorized.

```rust
env.storage()
    .instance()
    .set(&DataKey::Admin(admin), &true);
```

Administrator membership is maintained in Soroban instance storage.

## 2. Initial Administrator Registration

During contract initialization, the initial administrator is registered:

```rust
pub fn init(
    env: Env,
    admin: Address,
    delivery_contract: Address,
    escrow_contract: Address,
    dispute_time_limit: u64,
)
```

The contract stores the configured delivery contract, escrow contract, and dispute time limit.

It also registers the initial administrator:

```rust
env.storage()
    .instance()
    .set(&DataKey::Admin(admin), &true);
```

The initial administrator becomes the first authorized address capable of managing the dispute contract's administrator whitelist.

Initialization is protected against repeated execution through the existing `AlreadyInitialized` check.

## 3. Adding Administrators

The `add_admin` function allows an existing administrator to authorize another address.

### Function signature

```rust
pub fn add_admin(
    env: Env,
    caller: Address,
    new_admin: Address,
)
```

### Authorization

The caller must authorize the transaction:

```rust
caller.require_auth();
```

The contract then verifies that the caller is already an administrator:

```rust
if !Self::is_admin(env.clone(), caller.clone()) {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}
```

If the caller is not authorized, the operation fails with:

```rust
SwiftChainError::Unauthorized
```

### Registration

Once authorization succeeds, the new administrator is stored:

```rust
env.storage()
    .instance()
    .set(&DataKey::Admin(new_admin), &true);
```

This enables the newly registered address to participate in administrator-controlled dispute operations.

### Adding an administrator flow

```text
Existing Administrator
        |
        v
add_admin()
        |
        v
Require caller authorization
        |
        v
Verify existing admin membership
        |
        +---------------------+
        |                     |
        v                     v
    Authorized           Unauthorized
        |                     |
        v                     v
Register new admin       Reject operation
        |
        v
Whitelist updated
```

The new administrator's own authorization is not required when another administrator adds the address. The existing administrator authorizes the registration.

## 4. Removing Administrators

The `remove_admin` function allows an existing administrator to revoke another address's administrator privileges.

### Function signature

```rust
pub fn remove_admin(
    env: Env,
    caller: Address,
    old_admin: Address,
)
```

### Authorization

The caller must authorize the transaction:

```rust
caller.require_auth();
```

The contract verifies the caller's administrator membership:

```rust
if !Self::is_admin(env.clone(), caller.clone()) {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}
```

An unauthorized caller cannot remove administrator privileges.

### Revocation

Once authorization succeeds, the target administrator entry is removed:

```rust
env.storage()
    .instance()
    .remove(&DataKey::Admin(old_admin));
```

After removal, the target address is no longer recognized as an administrator unless it is subsequently registered again.

### Removing an administrator flow

```text
Existing Administrator
        |
        v
remove_admin()
        |
        v
Require caller authorization
        |
        v
Verify existing admin membership
        |
        +---------------------+
        |                     |
        v                     v
    Authorized           Unauthorized
        |                     |
        v                     v
Remove admin entry       Reject operation
        |
        v
Administrator access revoked
```

The current implementation does not include a special restriction preventing an administrator from removing their own address.

It also does not enforce a minimum administrator count or prevent the final administrator from being removed.

These are important operational considerations when managing the whitelist.

## 5. Checking Administrator Membership

The `is_admin` function provides a read-only membership check.

### Function signature

```rust
pub fn is_admin(
    env: Env,
    admin: Address,
) -> bool
```

### Implementation

```rust
pub fn is_admin(env: Env, admin: Address) -> bool {
    env.storage()
        .instance()
        .get(&DataKey::Admin(admin))
        .unwrap_or(false)
}
```

The function retrieves the administrator entry associated with the supplied address.

It returns:

| Storage result | Return value |
|---|---|
| Address is registered | `true` |
| Address is not registered | `false` |
| Administrator entry does not exist | `false` |

The default value is `false`, ensuring that an address without a registered whitelist entry is not treated as an administrator.

The function does not require caller authorization because it only reads administrator membership.

## 6. Admin-Only Resolution Enforcement

Administrator membership is checked before sensitive dispute-resolution functions execute.

The following resolution functions require an authorized administrator:

```rust
resolve_dispute_refund_sender()
resolve_dispute_split_funds()
resolve_dispute_pay_driver()
```

The resolution functions follow this pattern:

```rust
caller.require_auth();

if !Self::is_admin(env.clone(), caller.clone()) {
    panic_with_error!(&env, SwiftChainError::Unauthorized);
}
```

The contract therefore verifies both transaction authorization and whitelist membership before allowing a resolution decision.

### Protected operations

| Function | Administrator required |
|---|---|
| `resolve_dispute_refund_sender` | Yes |
| `resolve_dispute_split_funds` | Yes |
| `resolve_dispute_pay_driver` | Yes |
| `add_admin` | Yes |
| `remove_admin` | Yes |
| `set_identity_reputation_contract` | Yes |
| `is_admin` | No, read-only check |
| `get_dispute_time_limit` | No, read-only check |

## 7. Cross-Contract Authorization

Dispute administration and escrow administration are maintained separately.

The dispute contract has its own address-based administrator whitelist.

The escrow contract uses its own configured administrator address stored under:

```rust
StorageKey::Admin
```

When the dispute contract invokes an escrow resolution function, it forwards the administrator address.

The escrow contract performs an independent authorization check:

```rust
caller.require_auth();
require_admin(&env, &caller);
```

This means that registration in the dispute contract alone does not automatically grant access to administrator-only escrow functions.

For the current cross-contract resolution paths to succeed, the forwarded administrator must satisfy the authorization requirements of both contracts.

Administrator provisioning should therefore be coordinated across the dispute and escrow contracts.

## 8. Security Guarantees and Limitations

The administrator whitelist provides several security controls:

### 8.1 Explicit authorization

Sensitive operations require transaction authorization from the supplied caller address.

### 8.2 Role verification

The contract checks whether the caller is registered as an administrator before permitting privileged actions.

### 8.3 Revocable access

Existing administrators can remove other administrator entries through `remove_admin`.

### 8.4 Default-deny membership

An address without a registered whitelist entry returns `false` through `is_admin`.

### 8.5 Independent escrow protection

The escrow contract independently verifies administrator authorization before releasing or splitting disputed funds.

### Operational limitations

The current implementation does not enforce:

- A minimum number of administrators.
- A prohibition against self-removal.
- A separate approval requirement from the new administrator.
- A timelock for administrator additions or removals.
- Automatic synchronization between the dispute and escrow administrator configurations.

These are not guarantees provided by the existing implementation and should be considered separately if future governance or security enhancements are introduced.

## 9. Security Flow

```text
Contract Initialization
          |
          v
Register Initial Administrator
          |
          v
Administrator Whitelist
          |
          +--------------------------+
          |                          |
          v                          v
      add_admin()               remove_admin()
          |                          |
          v                          v
  Verify caller auth         Verify caller auth
          |                          |
          v                          v
  Verify admin status        Verify admin status
          |                          |
          v                          v
  Add authorized address     Remove authorized address
          |                          |
          +------------+-------------+
                       |
                       v
                is_admin()
                       |
                       v
             Resolution authorization
                       |
                       v
         Refund / Split / Driver payout
                       |
                       v
          Independent escrow admin check
```

## 10. Failure Conditions

| Condition | Expected result |
|---|---|
| Caller does not authorize transaction | Authorization failure |
| Caller is not a registered administrator | `Unauthorized` |
| Unregistered address calls `is_admin` | `false` |
| Administrator is successfully removed | Membership returns `false` |
| Resolution caller is not authorized | `Unauthorized` |
| Dispute administrator is not the escrow administrator | Escrow authorization failure |

## 11. Related Implementation References

- `contracts/dispute_resolution_contract/lib.rs`
- `contracts/escrow_contract/lib.rs`
- `contracts/shared_types/lib.rs`
- `docs/architecture/smart-contract-architecture.md`

## Summary

The administrator whitelist is a core security mechanism in the SwiftChain dispute resolution contract.

The `add_admin` and `remove_admin` functions control administrator membership, while `is_admin` provides the membership check used by privileged operations.

The resolution functions require both transaction authorization and administrator membership.

The escrow contract adds an independent authorization layer before executing financial settlement operations.

Together, these controls restrict sensitive dispute-resolution operations to authorized administrators while keeping dispute and escrow administration independently enforced.

## Role-Based Access Control (RBAC)

### Custom Roles Configuration

```javascript
import { setCustomRoles } from "gdb-p2p"

// Custom roles definition
const customRoles = {
  admin: { can: ["delete", "assignRole"], inherits: ["editor"] },
  editor: { can: ["edit", "write"], inherits: ["guest"] },
  guest: { can: ["read"] },

  // Override default roles with custom configurations.
  // This allows for granular control over permissions and role inheritance.
};

setCustomRoles(customRoles)
```

### Authentication Flow

1. The user initiates authentication via Metamask.
2. The system verifies the user's credentials and signs the transaction cryptographically.
3. Roles and permissions are fetched from the internal graph storage.
4. Access is granted based on the user's role and permissions.

> **Note**: Currently, this implementation is a proof of concept (PoC) where roles are managed locally. In the future, role verification will be performed through a smart contract to ensure decentralized and tamper-proof authorization.

### Example: Protected Operation with Permission Verification

The following example demonstrates how to use `executeWithPermission` to verify permissions via Metamask before performing a protected operation.

Role assignments with expiration are useful for temporary access control. This implementation ensures that roles automatically expire after the specified duration, enhancing security in decentralized applications.

```javascript
import { executeWithPermission } from "gdb-p2p"

// Connects with Metamask to sign and verify permissions before executing the function
const userAddress = await executeWithPermission(db, "write")

// Executes a protected operation
await db.remove("nodeIdToDelete")
```

### Example: Assigning a Role with Expiration

```javascript
import { assignRole } from "gdb-p2p"

// Assign 'admin' role with expiration in 30 days
await assignRole(
  db,
  "0xUserAddress...",
  "admin",
  Date.now() + 30 * 24 * 60 * 60 * 1000
)
```

> **Note**: The goal of this implementation is to avoid centralized servers entirely. All operations are executed client-side, ensuring decentralization. We are actively researching options to enhance security in distributed applications, including code obfuscation, smart contracts, and other decentralized solutions. For now, this remains a proof of concept.

## Usage Examples

You can find practical examples of how to use this library in the [examples](https://github.com/estebanrfp/gdb/tree/main/examples) folder.

### Features

The following capabilities are supported by the system:

- **Basic Query**: Learn how to perform simple queries in the system.
- **Distributed Storage**: Understand how to configure and manage a distributed database.

Some examples include:
- Querying nodes by ID or value.
- Setting up peer-to-peer synchronization across devices.
- Defining custom roles and permissions for secure access.

# RBAC API Reference

This section provides a detailed reference for the Role-Based Access Control (RBAC) API.

| Method                     | Description                                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `setCustomRoles(roles)`    | Defines custom roles and their associated permissions.                                                        |
| `executeWithPermission(actionFunction)` | Executes a function after verifying the user's permissions via Metamask.                                      |
| `assignRole(userAddress, role, expiration)` | Assigns a specific role to a user with an optional expiration time.                                           |
### **Events and Synchronization**

| Method/Event    | Description                                                                          |
| --------------- | ------------------------------------------------------------------------------------ |
| `on(callback)`  | Registers a listener for custom events (e.g., changes in the graph).                 |
| `off(callback)` | Unregisters a specific listener or all listeners.                                    |
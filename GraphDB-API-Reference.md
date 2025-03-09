### GraphDB API Reference

| Method                     | Description                                                                                                   |
| -------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `put(value, id)`           | Inserts or updates a node with the provided value. If `id` is not specified, it is automatically generated.  |
| `get(id)`                  | Retrieves a node by its ID. Returns `null` if the node does not exist.                                       |
| `find(value)`              | Searches for nodes that match the provided value. Returns the most recently found node.                      |
| `link(sourceId, targetId)` | Creates a relationship between two nodes identified by `sourceId` and `targetId`.                            |
| `map(callback)`            | Iterates over all nodes in the database. Executes `callback` for each node.                                  |
| `remove(id)`               | Deletes a node by its ID. Also removes references to this node in other nodes.                               |
| `update(id, newValue)`     | Updates the value of an existing node.                                                                        |
| `clear()`                  | Deletes all nodes and relationships from the database.                                                       |

### RBAC API Reference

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
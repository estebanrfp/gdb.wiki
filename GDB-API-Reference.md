This section provides a detailed reference for the GraphDB (gdb) API.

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

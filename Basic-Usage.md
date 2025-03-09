## Basic Usage

### Initialize Database

```javascript
import { GraphDB } from "gdb-p2p"

const db = new GraphDB("myDatabase")
await db.ready // Wait for initialization
```

### Operaciones CRUD

```javascript
// Insert / update node
const nodeId = await db.put({ name: "Alice", age: 30 })

// Get node by ID
const node = await db.get(nodeId)

// Search by value
const found = await db.find({ name: "Alice" })

// Create relationship between nodes
await db.link(nodeId, "targetNodeId")

// Delete node
await db.remove(nodeId)
```
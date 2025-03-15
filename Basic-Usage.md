## Basic Usage

### Initialize Database

```javascript
import { GraphDB } from "gdb-p2p";

// Initialize without a password
const db = new GraphDB("database");

// Initialize with a password (optional)
const secureDb = new GraphDB("secure-database", { password: "my-secret-pass" });
```

---

### CRUD Operations

#### Insert/Update a Node
The `put` method allows you to insert a new node or update an existing one if an `id` is provided. If no `id` is specified, a unique hash based on the value will be generated automatically.

```javascript
// Insert a new node
const nodeId = await db.put({ name: "Alice", age: 30 });

// Update an existing node
await db.put({ name: "Alice", age: 31 }, nodeId);
```

---

#### Get a Node by ID
The `get` method retrieves a specific node using its `id`.

```javascript
// Get a node by ID
const node = await db.get(nodeId);

console.log(node); // { id: "hash-id", value: { name: "Alice", age: 31 }, timestamp: 123456789 }
```

---

#### Search for a Node by Value
The `find` method searches for nodes whose value matches the provided one exactly.

```javascript
// Search for a node by value
const found = await db.find({ name: "Alice" });

console.log(found); // { id: "hash-id", value: { name: "Alice", age: 31 }, timestamp: 123456789 }
```

---

#### Create a Relationship Between Nodes
The `link` method creates a relationship between two existing nodes.

```javascript
// Create a relationship between two nodes
await db.link(nodeId, "targetNodeId");
```

---

#### Delete a Node
The `remove` method deletes a specific node and all its references in other relationships.

```javascript
// Delete a node
await db.remove(nodeId);
```

---

### Iterate Over All Nodes
The `map` method allows you to iterate over all nodes in the graph, with the option to listen for real-time updates.

```javascript

// Iterate vs no iterate
db.map((id, value), true, true) or db.map((nodes), true, false)

// Iterate over all nodes (without real-time updates)
await db.map((id, value) => {
  console.log(`ID: ${id}, Value: ${ value }`);
});

// Iterate over all nodes with real-time updates
await db.map(
  (id, value) => {
    console.log(`Update: ID: ${ id }, Value: ${ value }`);
  },
  true, true // Enable real-time mode
);

// Iterate over all nodes
await db.map(nodes => {
  console.log(nodes); // nodes.forEche
},  false, false);
```

---

### Clear the Database
The `clear` method removes all nodes and indexes from the database.

```javascript
// Clear the database
await db.clear();
```
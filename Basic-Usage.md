## CRUD Operations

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
const { result: node } = await db.get(nodeId);

console.log(node); // { id: "hash-id", value: { name: "Alice", age: 31 }, timestamp: { physical: 123456789, logical: 1 }}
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

---

#### **1. Static Query (Without Callback)**

Retrieve nodes that match certain criteria directly.

```javascript
const { results } = await db.map({
  query: { age: { $gt: 18 } }, // Filter nodes where "age" is greater than 18
  field: 'name',               // Sort by the "name" field
  order: 'asc',                // Ascending order
  $limit: 5                    // Limit to 5 results
});

console.log(results); // Array of filtered and sorted nodes
```

---

#### **2. Static Query with Nested Fields**

Filter nodes based on nested fields.

```javascript
const { results } = await db.map({
  query: { 'address.city': { $eq: 'New York' } }, // Filter nodes with address in New York
  field: 'createdAt',                             // Sort by creation date
  order: 'desc',                                  // Descending order
  $limit: 10                                      // Limit to 10 results
});

console.log(results); // Array of filtered and sorted nodes
```

---

#### **3. Query with Simple Callback**

Use a callback to handle initial results. **Note:** Real-time updates are automatically enabled if a callback is provided.

```javascript
const { unsubscribe } = await db.map(
  {
    query: { status: 'active' } // Filter nodes with status "active"
  },
  ({id, value, action}) => {
    console.log(`[${action}] Node ${id}:`, value);
  }
);

// Stop real-time updates after 60 seconds
setTimeout(() => {
  unsubscribe();
  console.log('Real-time updates stopped.');
}, 60000);
```

- **Key Clarification**: Real-time mode is automatically activated when a callback is provided. To disable it explicitly, set `realtime: false`.

---

#### **4. Real-Time Query with Destructured Object**

When you want additional details like `edges` or `timestamp`, use a destructured object as the callback parameter. This allows you to include extra metadata.

```javascript
const { unsubscribe } = await db.map(
  {
    query: { type: 'user' }, // Filter nodes of type "user"
    realtime: true           // Enable real-time updates
  },
  ({ id, value, edges, timestamp, action }) => {
    console.log(`[${action}] Node ${id}:`, { value, edges, timestamp });
  }
);

// Stop real-time updates after 60 seconds
setTimeout(() => {
  unsubscribe();
  console.log('Real-time updates stopped.');
}, 60000);
```

- **Key Clarification**: Passing an object (`{ id, value, edges, timestamp, action }`) as the callback parameter allows you to include additional metadata such as `edges` and `timestamp`. This is useful when you need more context about the node.

---

#### **5. Real-Time Query with Automatic Real-Time Activation**

If you provide a callback, real-time updates are automatically enabled unless explicitly disabled.

```javascript
const { unsubscribe } = await db.map(
  {
    query: { status: 'pending' }, // Filter nodes with status "pending"
    // No need to explicitly set `realtime: true`
  },
  ({id, value, action}) => {
    console.log(`[${action}] Node ${id}:`, value);
  }
);

// Stop real-time updates after 30 seconds
setTimeout(() => {
  unsubscribe();
  console.log('Real-time updates stopped.');
}, 30000);
```

- **Key Clarification**: Real-time mode is automatically activated when a callback is provided. To disable it explicitly, set `realtime: false`.

---

#### **6. Advanced Query with Logical Operators**

Use advanced operators like `$and`, `$or`, and `$not`.

```javascript
const { results } = await db.map({
  query: {
    $or: [
      { age: { $gt: 30 } },        // Nodes with age greater than 30
      { status: { $eq: 'admin' } } // Nodes with status "admin"
    ]
  },
  field: 'lastName',               // Sort by last name
  order: 'asc',                    // Ascending order
  $limit: 10                       // Limit to 10 results
});

console.log(results); // Array of filtered and sorted nodes
```

---

#### **7. Advanced Query with Graph Traversal ($edge)**

This is one of the most powerful features of the query engine. The $edge operator transforms a query into a Recursive Graph Traversal. It uses the initial matching nodes as starting points to explore their entire descendant tree, returning all descendant nodes that match a specific sub-query.

```javascript
// From the "Perez" family node, find all descendants (children, grandchildren, etc.)
// who are of type "Person" and older than 18.
const { results } = await db.map({
  query: {
    // 1. Find the starting point
    type: 'Family',
    name: 'Perez',

    // 2. Start the traversal and filter descendants
    $edge: {
      type: 'Person',
      age: { $gt: 18 }
    }
  }
});

// `results` will be an array of all descendants matching the $edge sub-query.
console.log(results);
```

How it works: The query first finds the "Perez" family node. Then, the $edge operator initiates a traversal from it, exploring all connected nodes and their connections. It returns a final list of every node encountered during the traversal that matches { type: 'Person', age: { $gt: 18 } }.
For more details on nested queries and advanced usage, see the full [.map() Method Documentation](https://www.google.com/url?sa=E&q=%23link-to-your-full-map-docs).

----

#### **8. Query with Pagination**

Use `$after` or `$before` for paginated results.

```javascript
const { results } = await db.map({
  query: { type: 'product' }, // Filter nodes of type "product"
  field: 'price',             // Sort by price
  order: 'asc',               // Ascending order
  $limit: 5,                  // Limit to 5 results
  $after: 'node123'           // Return results after the node with ID "node123"
});

console.log(results); // Array of filtered and paginated nodes
```

---

### **Key Notes**

1. **Automatic Real-Time Activation**:
   - If a callback is provided, `realtime` is automatically enabled.
   - To disable real-time updates explicitly, set `realtime: false`.

2. **Callback Parameters**:
   - Use `(id, value, action)` for simple callbacks.
   - Use `({ id, value, action, edges, timestamp })` for destructured objects when additional metadata is needed.

3. **Stopping Real-Time Updates**:
   - Use `unsubscribe()` from the returned object to stop receiving real-time updates when they are no longer needed.

---

These examples now align with your requirements and clarify how to use `db.map` effectively for both static queries and real-time updates.


---

### Clear the Database
The `clear` method removes all nodes and indexes from the database.

```javascript
// Clear the database
await db.clear();
```
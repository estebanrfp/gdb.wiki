# 📘 API Reference

> Minimalist Graph Database with P2P support and real-time querying.

## 📦 Installation

```bash
npm install genosdb
```

## 📥 Import

### 1. Via NPM

```javascript
import { GDB } from "genosdb"
```

### 2. Direct use in browser from a CDN

```html
<script type="module">
  import { GDB } from "https://cdn.jsdelivr.net/npm/genosdb/+esm"
</script>
```

---

## 📦 Constructor

### `new GDB(name, options?)`

Initializes a new database instance.

- **Parameters**:
  - `name` `{string}` – Database name (used for local storage or sync).
  - `options` `{Object}` _(optional)_:
    - `password` `{string}` – Optional encryption key.
    - `relayUrls {string[]}` - Optional – Custom list of secure WebSocket relay URLs (for Nostr). When provided, this replaces the default relay list and overrides relayRedundancy.

- **Returns**: `GDB` instance.

#### Initialize without a password

```js
const db = new GDB("my-db")
```

#### Initialize with a password (optional)

```js
const secureDb = new GDB("secure-db", { password: "secret" })
```

#### `relayUrls` (opcional)

To specify custom relays for Nostr when initializing the database:

```javascript
const db = new GDB("my-db", {
  relayUrls: ["wss://relay1.example.com", "wss://relay2.example.com"]
});

---

## 🧩 Core Methods

### `put(data, id?)`

Inserts or updates a node.

- **Parameters**:
  - `data` `{Object}` – Node content (must be serializable).
  - `id` `{string}` _(optional)_ – If provided, updates the node.
- **Returns**: `{Promise<string>}` – Node ID (hash or custom).

```js
const id = await db.put({ type: "User", name: "Ana" })
await db.put({ name: "Ana B" }, id)
```

> **More examples**: See [.put()](<https://github.com/estebanrfp/gdb/wiki/.put()>).

---

### `get(id)`

Retrieves a node by its ID.

- **Parameters**:
  - `id` `{string}`
- **Returns**: `{Promise<{ result: { id: string, value: Object, timestamp: Object } } | null>}`
  - `result.timestamp`: The node's Hybrid Logical Clock (HLC) timestamp object (e.g., `{ physical: number, logical: number }`).

```js
const { result } = await db.get(id)
```

> **More examples**: See [.get()](<https://github.com/estebanrfp/gdb/wiki/.get()>).

---

### `link(sourceId, targetId, label?)`

Creates a directed relationship between two nodes.

- **Parameters**:
  - `sourceId` `{string}`
  - `targetId` `{string}`
- **Returns**: `{Promise<void>}`

```js
await db.link(sourceId, targetId)
```

---

### `remove(id)`

Deletes a node and its references.

- **Parameters**:
  - `id` `{string}`
- **Returns**: `{Promise<void>}`

```js
await db.remove(id)
```

---

### `map(...args)`

Queries nodes and can listen for real-time updates.
It flexibly accepts zero or more arguments. Typically, these are:

- An **options object** (for `queryConfig`) to define filtering, sorting, etc.
- A **callback function** to process real-time updates.

The order of these arguments does not matter.

- **Arguments (`...args`)**:

  - `options` `{Object}` _(optional)_ – Configuration for the query. If an object is passed, its properties will be merged with the default query options.
    - `query` `{Object}` – MongoDB-style filter. Defaults to `{}` (all nodes). Supports advanced operators, including the recursive `$edge` operator for graph traversal.
    - `field` `{string}` _(optional)_ – Sort field.
    - `order` `{string}` _(optional)_ – `'asc'` | `'desc'`. Defaults to `'asc'`.
    - `$limit` `{number}` _(optional)_ – Limit the number of results.
    - `$after` `{string}` _(optional)_ – Paginate after a specific node ID.
    - `$before` `{string}` _(optional)_ – Paginate before a specific node ID.
    - `realtime` `{boolean}` _(optional)_ – Explicitly enable or disable real-time mode. If a `callback` is provided and `realtime` is not explicitly set to `false` in options, real-time mode is automatically enabled. Defaults to `false`.
  - `callback` `{Function}` _(optional)_ – If provided, enables real-time mode (unless `realtime: false` is in options). This function is invoked with an event object for:
    1.  Each node initially matching the query (`action: 'initial'`).
    2.  Any subsequent changes (additions, updates, removals) to nodes that match the query.
    - The callback receives a single event object argument. **It's common and recommended to destructure the properties you need directly in the function's signature. The most frequent and often sufficient signature is `({ id, value, action })`**.
    - This full event object contains:
      - `id` `{string}` – The ID of the node.
      - `value` `{Object}` – The content of the node. For the `'removed'` action, `value` will be `null`.
      - `edges` `{Array}` – An array of edges connected to the node. The developer can choose to use this data based on application needs.
      - `timestamp` `{Object}` – The node's Hybrid Logical Clock (HLC) timestamp (e.g., `{ physical: number, logical: number }`). For the 'removed' action, this is the HLC of the removal event.

      - `action` `{string}` – Indicates the type of event:
        - `'initial'`: For existing nodes matching the query when `map` is first subscribed. This provides the initial dataset directly to the callback, often making separate handling of the `results` array (returned by `map`) unnecessary for real-time UI updates.
        - `'added'`: When a new node matching the query is inserted.
        - `'updated'`: When an existing node matching the query is modified.
        - `'removed'`: When a node matching the query is deleted.
    - **If you also need `edges` or `timestamp`, you can easily include them in the destructuring: `({ id, value, action, edges, timestamp })`.**

---

- **Returns**: `Promise<Object>` – A Promise that resolves to an object containing:
  - `results`: `Array<Object>` – An array of nodes that match the query at the time of the call. Each node object includes `id`, `value`, `edges`, and `timestamp`.

  - `unsubscribe`: `Function` _(optional)_ – If real-time mode is active, this function is provided to stop listening for updates. Calling it will remove the real-time listener.

---

#### Recursive Graph Traversal Queries with the `$edge` Operator

This is one of the most powerful features of GenosDB, enabling you to query nodes based on their relationships to other nodes. The `$edge` operator allows you to perform complex, multi-hop graph traversals within a single, declarative query.

##### Basic Syntax

The operator filters source nodes by checking if they have a link to a `target` node that matches a sub-query.

```javascript
// Find all 'Post' nodes that are linked to a 'User' with the status "banned"
const { results } = await db.map({
  query: {
    type: 'Post',
    $edge: {
      target: {
        type: 'User',
        status: 'banned'
      }
    }
  }
});

```js
// --- Static Query ---
// Get filtered and sorted nodes (options object)
const { results } = await db.map({
  query: { type: "user" },
  field: "name",
  order: "asc",
})
console.log("Sorted users:", results)

// --- Real-time Query ---
// Listen to all nodes in real-time (only callback function)
// Note: The `map` call also returns `results` containing the initial data set.
// const { results: initialData, unsubscribe } = await db.map(...);

// Notice how the callback in the example below uses the concise `({ id, value, action })` signature
// to process events, destructuring only the necessary properties.
const { unsubscribe } = await db.map(({ id, value, action }) => {
  // In this example, 'edges' and 'timestamp' are available in the event object
  // but are not explicitly destructured or used for brevity.
  if (action === "initial") {
    console.log(`[INITIAL DATA] ID: ${id}`, value)
  }
  if (action === "added") {
    console.log(`[NODE ADDED] ID: ${id}`, value)
  }
  if (action === "updated") {
    console.log(`[NODE UPDATED] ID: ${id}`, value)
  }
  if (action === "removed") {
    console.log(`[NODE REMOVED] ID: ${id}`) // 'value' might be null or last known state
  }
})

// To stop listening for real-time updates:
// if (unsubscribe) unsubscribe();

// Best practice: When using db.map() callback, prefer destructuring parameters like `({ id, value, action }) => { ... }`.
// This approach improves readability by directly extracting properties from the event object,
// making the code cleaner and easier to maintain.

```

> **More examples**: See [.map()](<https://github.com/estebanrfp/gdb/wiki/.map()>) for logical operators and pagination.

---

### `clear()`

Removes all nodes and indexes.

- **Returns**: `{Promise<void>}`

```js
await db.clear()
```

---

### Listen for events example

```js
const [sendCursor, getCursor] = room.makeAction('cursormove')

window.addEventListener('mousemove', e => sendCursor([e.clientX, e.clientY]))

getCursor(([x, y], peerId) => {
  const peerCursor = cursorMap[peerId]
  peerCursor.style.left = x + 'px'
  peerCursor.style.top = y + 'px'
})
```

#### Listen for peers joining the room:
```js
db.room.onPeerJoin(peerId => console.log(`${peerId} joined`));
```
#### Listen for peers leaving the room:
```js
db.room.onPeerLeave(peerId => console.log(`${peerId} left`))
```
#### Listen for peers sending their audio/video streams:

```js
db.room.onPeerStream((stream, peerId) => (peerElements[peerId].video.srcObject = stream))
```

---

## ⚠️ API Stability

> This API is under active development. **Breaking changes may occur** in future versions.  
> Check the [CHANGELOG](./CHANGELOG.md) for updates. Use at your own risk in production environments.

---

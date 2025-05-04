# 📘 GraphDB – API Reference

> Minimalist Graph Database with P2P support and real-time querying.

---

## Installation

### 1. Via NPM

To install via NPM, run the following command:

```bash
npm install gdb-p2p
```

Then, you can import it in your JavaScript project:

```javascript
import { GraphDB } from "gdb-p2p"
```

### 2. Direct Use in Browser from a CDN

If you prefer to use it directly in the browser, you can import it via a CDN:

```html
<script type="module">
  import { GraphDB } from "https://cdn.jsdelivr.net/npm/gdb-p2p@0/+esm"
</script>
```

---

## 📥 Import

```js
import { GraphDB } from 'gdb-p2p';
```

---

## 📦 Constructor

### `new GraphDB(name, options?)`

Initializes a new database instance.

- **Parameters**:
  - `name` `{string}` – Database name (used for local storage or sync).
  - `options` `{Object}` *(optional)*:
    - `password` `{string}` – Optional encryption key.
- **Returns**: `GraphDB` instance.

```js
// Initialize a new database without a password
const db = new GraphDB('my-db');

// Initialize a new database with an encryption password
const secureDb = new GraphDB('secure-db', { password: 'secret' });
```

---

## 🧩 Core Methods

### `put(data, id?)`

Inserts or updates a node.

- **Parameters**:
  - `data` `{Object}` – Node content (must be serializable).
  - `id` `{string}` *(optional)* – If provided, updates the node.
- **Returns**: `{Promise<string>}` – Node ID (hash or custom).

```js
// Insert a new node with type 'User' and name 'Ana'
const id = await db.put({ type: 'User', name: 'Ana' });

// Update the existing node with ID `id` to have a new name
await db.put({ name: 'Ana B' }, id);
```

---

### `get(id)`

Retrieves a node by its ID.

- **Parameters**:
  - `id` `{string}` – Node ID.
- **Returns**: `{Promise<{ result: { id, value, timestamp } } | null>}`

```js
// Get the node by its ID
const { result } = await db.get(id);

// Log the retrieved node's value
console.log(result);
```

---

### `link(sourceId, targetId, label?)`

Creates a directed relationship between two nodes.

- **Parameters**:
  - `sourceId` `{string}` – ID of the source node.
  - `targetId` `{string}` – ID of the target node.
  - `label` `{string}` *(optional)* – Relationship label.
- **Returns**: `{Promise<void>}`

```js
// Create a relationship of type 'assigned' between 'user1' and 'project1'
await db.link('user1', 'project1', 'assigned');
```

---

### `remove(id)`

Deletes a node and its references.

- **Parameters**:
  - `id` `{string}` – Node ID.
- **Returns**: `{Promise<void>}`

```js
// Delete the node with the given ID
await db.remove(id);
```

---

### `map(queryConfig, callback?)`

Queries nodes statically or in real-time.

- **Parameters**:
  - `queryConfig` `{Object}`:
    - `query` `{Object}` – MongoDB-style filter.
    - `field` `{string}` *(optional)* – Sort field.
    - `order` `{string}` *(optional)* – `'asc'` | `'desc'`.
    - `$limit`, `$after`, `$before`, `realtime`: *(optional)* modifiers.
  - `callback` `{Function}` *(optional)* – Enables real-time mode.
- **Returns**:
  - Without callback: `{Promise<{ results: Array<{ id, value, timestamp }> }>`
  - With callback: `{Promise<{ unsubscribe: Function }>} `

```js
// Perform a static query to get users
const { results } = await db.map({ query: { type: 'user' } });

// Perform a real-time query with callback for updates
const { unsubscribe } = await db.map({ query: {} }, ({ id, value, action }) => {
  console.log(`[${action}]`, id, value);
});
```

---

### `clear()`

Removes all nodes and indexes.

- **Returns**: `{Promise<void>}`

```js
// Clear the entire database
await db.clear();
```

---

## ⚠️ API Stability

> This API is under active development. **Breaking changes may occur** in future versions.  
> Check the [CHANGELOG](./CHANGELOG.md) for updates. Use at your own risk in production environments.

---
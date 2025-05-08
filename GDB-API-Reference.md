# 📘 API Reference

> Minimalist Graph Database with P2P support and real-time querying.

## 📦 Installation

```bash
npm install gdb-p2p
```

## 📥 Import

### 1. Via NPM

```javascript
import { GraphDB } from "gdb-p2p"
```

### 2. Direct use in browser from a CDN

```html
<script type="module">
  import { GraphDB } from "https://cdn.jsdelivr.net/npm/gdb-p2p@0/+esm"
</script>
```

---

## 📦 Constructor

### `new GraphDB(name, options?)`

Initializes a new database instance.

- **Parameters**:
  - `name` `{string}` – Database name (used for local storage or sync).
  - `options` `{Object}` _(optional)_:
    - `password` `{string}` – Optional encryption key.
- **Returns**: `GraphDB` instance.

#### Initialize without a password

```js
const db = new GraphDB("my-db")
```

#### Initialize with a password (optional)

```js
const secureDb = new GraphDB("secure-db", { password: "secret" })
```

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
- **Returns**: `{Promise<{ result: { id, value, timestamp } } | null>}`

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

### `map(queryConfig, callback?)`

Queries nodes statically or in real-time.

- **Parameters**:
  - `queryConfig` `{Object}`:
    - `query` `{Object}` – MongoDB-style filter.
    - `field` `{string}` _(optional)_ – Sort field.
    - `order` `{string}` _(optional)_ – `'asc'` | `'desc'`.
    - `$limit`, `$after`, `$before`, `realtime`: _(optional)_ modifiers.
  - `callback` `{Function}` _(optional)_ – Enables real-time mode. If provided, this function is invoked for initial data matching the query and then for any subsequent changes to nodes that match the query.
    - The callback receives a single object argument: `{ id, value, action, timestamp? }`.
      - `id` `{string}` – The ID of the affected node.
      - `value` `{Object}` – The current content of the node. For the `'removed'` action, this might be the last known value or `null`.
      - `action` `{string}` – Indicates the type of event:
        - `'initial'`: For existing nodes matching the query when `map` is first subscribed.
        - `'added'`: When a new node matching the query is inserted (e.g., via `db.put()` with a new ID or no ID).
        - `'updated'`: When an existing node matching the query is modified (e.g., via `db.put()` with an existing ID).
        - `'removed'`: When a node matching the query is deleted (e.g., via `db.remove()`).
      - `timestamp` `{number}` _(optional)_ – The timestamp associated with the node's state or the event.
- **Returns**:
  - Without `callback`: `{Promise<{ results: Array<{ id, value, timestamp }> }>` – An array of matching nodes.
  - With `callback`: `{Promise<{ unsubscribe: Function }>} ` – An object with an `unsubscribe` function to stop real-time updates.

````js
// Static query
const { results } = await db.map({ query: { type: 'user' } });
console.log('Initial users:', results);

// Real-time query
const { unsubscribe } = await db.map(
  { query: { type: 'user' } },
  (event) => {
    const { id, value, action } = event;
    switch (action) {
      case 'initial':
        console.log(`[INITIAL DATA] ID: ${id}`, value);
        break;
      case 'added':
        console.log(`[NODE ADDED] ID: ${id}`, value);
        break;
      case 'updated':
        console.log(`[NODE UPDATED] ID: ${id}`, value);
        break;
      case 'removed':
        console.log(`[NODE REMOVED] ID: ${id}`);
        break;
      default:
        console.warn('Unknown action received:', action, id);
    }
  }
);

// To stop listening for real-time updates:
// unsubscribe();
````
> **More examples**: See [.map()](https://github.com/estebanrfp/gdb/wiki/.map()) for logical operators and pagination.
---

### `clear()`

Removes all nodes and indexes.

- **Returns**: `{Promise<void>}`

```js
await db.clear();
````

---

## ⚠️ API Stability

> This API is under active development. **Breaking changes may occur** in future versions.  
> Check the [CHANGELOG](./CHANGELOG.md) for updates. Use at your own risk in production environments.

---

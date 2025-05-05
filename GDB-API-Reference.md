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
  - `options` `{Object}` *(optional)*:
    - `password` `{string}` – Optional encryption key.
- **Returns**: `GraphDB` instance.

#### Initialize without a password
```js
const db = new GraphDB('my-db');
```

#### Initialize with a password (optional)
```js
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
const id = await db.put({ type: 'User', name: 'Ana' });
await db.put({ name: 'Ana B' }, id);
```
> **More examples**: See [.put()](https://github.com/estebanrfp/gdb/wiki/.put()).
---

### `get(id)`

Retrieves a node by its ID.

- **Parameters**:
  - `id` `{string}`
- **Returns**: `{Promise<{ result: { id, value, timestamp } } | null>}`

```js
const { result } = await db.get(id);
```
> **More examples**: See [.get()](https://github.com/estebanrfp/gdb/wiki/.get()).
---

### `link(sourceId, targetId, label?)`

Creates a directed relationship between two nodes.

- **Parameters**:
  - `sourceId` `{string}`
  - `targetId` `{string}`
- **Returns**: `{Promise<void>}`

```js
await db.link(sourceId, targetId);
```

---

### `remove(id)`

Deletes a node and its references.

- **Parameters**:
  - `id` `{string}`
- **Returns**: `{Promise<void>}`

```js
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
// Static query
const { results } = await db.map({ query: { type: 'user' } });

// Real-time query
const { unsubscribe } = await db.map({ query: {} }, ({ id, value, action }) => {
  console.log(`[${action}]`, id, value);
});
```
> **More examples**: See [.map()](https://github.com/estebanrfp/gdb/wiki/.map()) for logical operators and pagination.
---

### `clear()`

Removes all nodes and indexes.

- **Returns**: `{Promise<void>}`

```js
await db.clear();
```

---

## ⚠️ API Stability

> This API is under active development. **Breaking changes may occur** in future versions.  
> Check the [CHANGELOG](./CHANGELOG.md) for updates. Use at your own risk in production environments.

---


# 📘 GraphDB – API Reference

> Minimalist Graph Database with P2P support and real-time querying.

---

## 📦 Constructor

### `new GraphDB(name, options?)`

Initializes a new database instance.

- **Parameters**:
  - `name` `{string}` – Database name.
  - `options` `{Object}` *(optional)*:
    - `password` `{string}` – Optional encryption key.
- **Returns**: `GraphDB` instance.

```js
const db = new GraphDB('my-db');
const secureDb = new GraphDB('secure-db', { password: 'secret' });
```

---

## 🧩 Core Methods

### `put(data, id?)`

Inserts or updates a node.

- **Parameters**:
  - `data` `{Object}` – Node content.
  - `id` `{string}` *(optional)* – Node ID to update.
- **Returns**: `{Promise<string>}` – Node ID.

```js
const id = await db.put({ type: 'User', name: 'Ana' });
await db.put({ name: 'Ana B' }, id);
```

---

### `get(id)`

Retrieves a node by its ID.

- **Parameters**:
  - `id` `{string}`
- **Returns**: `{Promise<{ result: { id, value, timestamp } } | null>}`

```js
const { result } = await db.get(id);
```

---

### `link(sourceId, targetId)`

Creates a directed relationship between two nodes.

- **Parameters**:
  - `sourceId` `{string}`
  - `targetId` `{string}`
- **Returns**: `{Promise<void>}`

```js
await db.link(nodeId, "targetNodeId");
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
  - `queryConfig` `{Object}`
  - `callback` `{Function}` *(optional)* – Enables real-time mode.
- **Returns**:
  - Without callback: `{Promise<{ results: Array<{ id, value, timestamp }> }>`
  - With callback: `{Promise<{ unsubscribe: Function }>} `

```js
const { results } = await db.map({ query: { type: 'user' } });

const { unsubscribe } = await db.map(
  { query: { status: 'active' } },
  ({ id, value, action }) => {
    console.log(action, id, value);
  }
);
```

---

### `clear()`

Removes all nodes and indexes.

- **Returns**: `{Promise<void>}`

```js
await db.clear();
```

---

## ⚠️ API Stability

> This API is under active development. Breaking changes may occur.  
> Refer to the [CHANGELOG](./CHANGELOG.md) for updates.

---

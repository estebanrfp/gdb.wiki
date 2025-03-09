## Basic Usage

### Initialize Database

```javascript
import { GraphDB } from "gdb-p2p"

const db = new GraphDB("myDatabase")
await db.ready // Wait for initialization
```
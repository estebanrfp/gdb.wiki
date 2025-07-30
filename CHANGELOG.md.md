# Changelog

## [Unreleased]
### Added
- AIQuery module for basic support of AI queries.

### Changed
- Optimized query execution time.

## [0.5.2] - 2025-05-05
### Changed
- Improved OPFS Worker module.

## [0.0.31] - 2025-03-15
### Added
- New `put()` method for node creation.
- Link functionality for relationships between nodes.

### Fixed
- Fixed data deletion bug causing synchronization corruption with OPFS.

## [0.2.0] - 2025-07-30

### ⚠️ Breaking Change

- The database class has been renamed:
  - **Before**:
    ```js
    import { GraphDB } from "gdb-p2p"
    const db = new GraphDB("todoList")
    ```
  - **Now**:
    ```js
    import { GDB } from "gdb-p2p"
    const db = new GDB("todoList")
    ```

  Update your code accordingly to continue using the library.

- Package name update for upcoming release:
  - **From:** `gdb‑p2p@0.2.3`
  - **To:** `genosdb@0.2.4`
- Update your imports accordingly:
  ```diff
  - import { GDB } from "gdb‑p2p"
  + import { GDB } from "genosdb"
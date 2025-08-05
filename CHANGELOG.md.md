# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- AIQuery module for basic support of AI queries.

### Changed
- Optimized query execution time.


## [0.3.0] - 2025-08-05

### Changed
- Internal write operations now use a more descriptive `upsert` type instead of `insert`.
- Added backward compatibility to accept `insert` operations from older clients to ensure smooth network transition.

### Added
- Improved clarity and robustness in the internal write logic.

## [0.2.4] - 2025‑07‑30

### ⚠️ Breaking Change
- Package renamed from `gdb-p2p@0.2.3` to `genosdb@0.2.4`.
- Update imports accordingly:
  ```diff
  - import { GDB } from "gdb-p2p"
  + import { GDB } from "genosdb"
  ```

## [0.2.0] - 2025-07-30

### ⚠️ Breaking Change
- The database class has been renamed:
  ```js
  // Before
  import { GraphDB } from "gdb-p2p"
  const db = new GraphDB("todoList")

  // Now
  import { GDB } from "gdb-p2p"
  const db = new GDB("todoList")
  ```
## [0.0.31] - 2025-03-15

### Added
- New `put()` method for node creation.
- Link functionality for relationships between nodes.

### Fixed
- Fixed data deletion bug causing synchronization corruption with OPFS.

## [0.0.2] - 2025-05-05

### Changed
- Improved OPFS Worker module.

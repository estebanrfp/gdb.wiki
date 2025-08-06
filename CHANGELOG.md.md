# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.0] - 2025-08-06

### 🚀 Features & Major Enhancements

*   **Delta Synchronization Engine:** This version introduces a complete architectural overhaul of the P2P synchronization mechanism. GenosDB now uses a sliding-window Operation Log (Oplog) to exchange only the minimal set of required changes (deltas) between peers. This drastically improves network efficiency, reduces bandwidth consumption by up to 90%+, and makes real-time sync significantly faster, especially for large databases.
*   **Robust Full-State Sync Fallback:** A smart fallback system has been implemented. If a peer is too far out of sync to be updated via deltas (e.g., after being offline for a long time), the system automatically detects this and sends the full, current state of the graph. This guarantees eventual consistency under all circumstances.
*   **Compressed Delta Payloads:** All delta-sync network payloads are now compressed using `pako` (deflate) before transmission, further optimizing network performance and reducing latency.

### 🐛 Bug Fixes & Stability Improvements

*   **Resolved Cross-Session Sync Corruption:** Fixed a critical bug where a rejoining peer could accidentally overwrite a more recent database state due to incorrect timestamp management on initialization. The system is now fully resilient to this scenario.
*   **Eliminated Repetitive Sync Loops:** Corrected an issue where a peer could get stuck in a loop requesting deltas it had just received. `globalTimestamp` management is now more robust, ensuring a peer only requests data it genuinely lacks.
*   **Enforced Strict Conflict Resolution:** Conflict resolution logic (LWW-CRDT) is now rigorously applied to all remote write operations (`upsert`, `remove`, `link`), preventing outdated messages from causing data loss.

### Changed

*   **Internal Sync Protocol:** The internal `sync` message now initiates the new, more sophisticated delta-sync handshake protocol.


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

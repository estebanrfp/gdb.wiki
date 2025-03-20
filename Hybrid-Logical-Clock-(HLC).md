### Conflict Resolution System Documentation

![image](https://github.com/user-attachments/assets/0586162e-1800-4056-896b-865d89ae4df5)

#### Overview
The conflict resolution system in this distributed graph database is designed to handle concurrent updates across multiple nodes in a peer-to-peer (P2P) network. It ensures data consistency and integrity by resolving conflicts based on timestamps, using a **Last-Write-Wins (LWW)** strategy. This approach is simple, deterministic, and efficient, making it suitable for real-time synchronization in distributed systems.

---

#### Current Implementation: Last-Write-Wins (LWW)
The core of the conflict resolution mechanism is implemented in the `resolveConflict` method. This method compares the timestamps of the current node (`currentNode`) and the incoming change (`incomingChange`) to determine which value should prevail.

##### Key Features:
1. **Automatic Conflict Resolution**:
   - If the current node does not exist, the incoming change is applied automatically.
   - If the incoming change has a more recent timestamp than the current node, the incoming value is applied.
   - If the current node's timestamp is equal to or newer than the incoming change, the current node remains unchanged.

2. **Timestamp-Based Merging**:
   - The system relies on physical timestamps (`Date.now()`) to determine the order of changes.
   - This ensures that the most recent update always prevails, maintaining a consistent state across all nodes.

3. **Integration with Change Handlers**:
   - The `resolveConflict` method is integrated into the `receiveChanges` function, which processes incoming changes from the P2P network.
   - It is specifically applied to `update` operations, where conflicts are most likely to occur.

4. **Extensibility**:
   - The system supports custom conflict resolution hooks, allowing developers to implement more sophisticated strategies if needed.

![image](https://github.com/user-attachments/assets/25d04bc4-18bd-4275-b0fa-b6fa37b2b174)

##### Code Example:
```javascript
resolveConflict = (currentNode, incomingChange) => {
  // Apply the change if no current node exists
  if (!currentNode || !currentNode.timestamp) {
    return { resolved: true, value: incomingChange.newValue, timestamp: incomingChange.timestamp };
  }
  // Apply the change if the incoming timestamp is more recent
  if (currentNode.timestamp < incomingChange.timestamp) {
    return { resolved: true, value: incomingChange.newValue, timestamp: incomingChange.timestamp };
  }
  // Retain the current node if it is more recent or equal
  return { resolved: false };
};
```

---

#### Future Implementation: Hybrid Logical Clock (HLC)
To address potential issues with physical clock desynchronization and improve the precision of conflict resolution, the system will integrate a **Hybrid Logical Clock (HLC)**. The HLC combines physical timestamps with logical counters to provide a more robust and reliable ordering of events.

##### How HLC Works:
1. **Physical Component**:
   - Represents the real-world time, typically obtained from `Date.now()`.
   - Ensures that events are ordered based on their actual occurrence.

2. **Logical Component**:
   - A counter that increments for events occurring within the same physical timestamp.
   - Ensures causality and distinguishes between events that happen in the same millisecond.

3. **Timestamp Generation**:
   - Each event generates a hybrid timestamp consisting of:
     - `physical`: The current physical time.
     - `logical`: A counter incremented for events within the same millisecond.

##### Advantages of HLC:

1. **Improved Precision**:
   - Combines physical time with logical ordering, reducing the risk of errors caused by clock drift or desynchronization.

2. **Causal Consistency**:
   - Ensures that events are ordered based on their causal relationships, even if they occur in the same millisecond.

3. **Uniqueness**:
   - Each timestamp is guaranteed to be unique, as the logical counter ensures differentiation within the same physical time.

4. **Backward Compatibility**:
   - HLC can be seamlessly integrated into existing systems without requiring significant changes to the architecture.

5. **Scalability**:
   - Suitable for large-scale distributed systems where precise event ordering is critical.

##### Implementation Plan:
1. **HLC Class**:
   - Introduce the `HybridClock` class, which generates hybrid timestamps.
   - Example:
     ```javascript
     class HybridClock {
       constructor() {
         this.lastPhysical = 0;
         this.logical = 0;
       }

       now() {
         const physical = Date.now();
         if (physical > this.lastPhysical) {
           this.lastPhysical = physical;
           this.logical = 0;
         } else {
           this.logical++;
         }
         return { physical: this.lastPhysical, logical: this.logical };
       }
     }
     ```

2. **Integration with Conflict Resolution**:
   - Modify the `resolveConflict` method to compare hybrid timestamps instead of physical timestamps.
   - Example:
     ```javascript
     resolveConflict = (currentNode, incomingChange) => {
       const currentTimestamp = currentNode.timestamp || { physical: 0, logical: 0 };
       const incomingTimestamp = incomingChange.timestamp;

       if (incomingTimestamp.physical > currentTimestamp.physical) {
         return { resolved: true, value: incomingChange.value, timestamp: incomingTimestamp };
       }
       if (incomingTimestamp.physical === currentTimestamp.physical && incomingTimestamp.logical > currentTimestamp.logical) {
         return { resolved: true, value: incomingChange.value, timestamp: incomingTimestamp };
       }
       return { resolved: false };
     };
     ```

3. **Timestamp Propagation**:
   - Ensure that all changes include a hybrid timestamp generated by the local `HybridClock` instance.
   - Example:
     ```javascript
     const clock = new HybridClock();
     const change = {
       type: "update",
       id: "node123",
       value: "newValue",
       timestamp: clock.now()
     };
     ```

---

#### Benefits of Upgrading to HLC
1. **Enhanced Reliability**:
   - Reduces the likelihood of incorrect conflict resolution due to clock desynchronization.

2. **Better Support for Distributed Systems**:
   - Provides a more accurate representation of event ordering in environments with multiple nodes.

3. **Future-Proofing**:
   - Prepares the system for more advanced conflict resolution strategies, such as vector clocks or CRDT-based merging.

4. **Improved Debugging**:
   - Hybrid timestamps make it easier to trace the sequence of events during debugging and auditing.

---

#### Conclusion
The current conflict resolution system is effective for basic use cases, but integrating a Hybrid Logical Clock will significantly enhance its robustness and reliability. By combining physical and logical components, HLC ensures precise event ordering and causal consistency, making it an ideal choice for distributed graph databases. This upgrade will not only address existing limitations but also lay the foundation for future enhancements in the system.
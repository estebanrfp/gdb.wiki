[![image](https://i.imgur.com/eevUCT1.jpg)](https://i.imgur.com/eevUCT1.jpg)

# Security Implementation Proposal for GraphDB with RBAC

This document outlines the proposed security model for `GraphDB` when used in conjunction with the defined Role-Based Access Control (RBAC) system. The goal is to ensure the authenticity and integrity of operations within a P2P environment, preventing unauthorized modifications.

## Fundamental Principles

1.  **Zero Trust for Emitters:** The emitter client's code is not trusted to correctly execute local validations. Security is enforced by the receiver.
2.  **Cryptographic Authentication:** Every operation that modifies the graph's state must be cryptographically signed by the originating user.
3.  **Local Authorization by Receiver:** Each receiving node verifies the signature and then applies local RBAC rules (based on its copy of the graph) to authorize or reject the operation.
4.  **Role Integrity:** Role assignments are, themselves, operations protected by the same signature and RBAC mechanism.

## Key Components

1.  **User Identity and Public Keys:**
    *   Each `userHandle` must be associated with a cryptographic key pair (public/private), managed via WebAuthn or a Metamask-like wallet.
    *   The **public key** for each `userHandle` is stored in the graph as public data (e.g., in the `user:<userHandle>` node or an associated node). This key-to-userHandle association itself must be a protected operation.

2.  **RBAC Module:**
    *   **Role Definitions (`defaultRoles`):** Defines the hierarchy and base permissions (e.g., `admin`, `user`, `guest` and their capabilities like `write`, `delete`, `assignRole`). This logic resides in the application code, ideally consistent across honest nodes.
    *   **Permission Check (`can(role, operation)`):** A local function that determines if a role has a specific permission.
    *   **Role Assignment (`assignRole`):** This function becomes an operation type (`assignRole`) propagated across the network, signed by a user удовольствиеith the corresponding RBAC permission (e.g., `superadmin`).

3.  **Signed Operations:**
    *   All state-modifying operations (`put`, `remove`, `link`, and `assignRole` itself) must be packaged as follows before being sent (`db.sendData`):
        ```json
        {
          "userHandle": "identifier_of_the_emitting_user",
          "operation": {
            "type": "put", // or 'remove', 'link', 'assignRole', etc.
            "id": "id_of_the_affected_node", // if applicable
            // ...other fields specific to the operation (value, targetId, newRole, etc.)
            "timestamp": "hybrid_timestamp_of_the_operation"
          },
          "signature": "digital_signature_of_the_operation_by_userHandle"
        }
        ```
    *   The `signature` is generated using the `userHandle`'s private key over a canonical serialization of the `operation`.

## Verification Flow at the Receiver (`db.receiveChanges`)

When a `GraphDB` node receives a bundle of signed operations:

1.  **For each signed operation in the bundle:**
    a.  **Extract:** Emitter's `userHandle`, the `operation`, and the `signature`.
    b.  **Verify Authenticity (Signature):**
        i.  Retrieve the public key of the emitter `userHandle` from the receiver's local copy of the graph.
        ii. If the public key or `userHandle` is not found, reject.
        iii. Serialize the received `operation` canonically (identical to how the emitter did).
        iv. Verify the `signature` against the serialized `operation` and the retrieved public key.
        v.  If the signature is invalid, **reject the operation** and proceed to the next in the bundle.
    c.  **Verify Authorization (RBAC):**
        i.  With the `userHandle` (now authenticated by the signature), retrieve its `role` from the receiver's local copy of the graph.
        ii. If the role is not found, reject.
        iii. Map the `operation.type` to the corresponding RBAC action (e.g., 'put' -> 'write').
        iv. Use the local `can(emitter_role, rbac_action)` function to determine permission.
        v.  If `can()` returns `false`, **reject the operation** and proceed to the next.
    d.  **Apply Operation:**
        i.  If the signature is valid AND the emitter has permission according to RBAC, apply the `operation` to the receiver's local graph.
        ii. Utilize existing conflict resolution logic (LWW with `HybridClock`, `resolveConflict`) to integrate the change.

2.  **Persistence and Emission:**
    *   If valid changes were applied, save the graph to OPFS (`db.saveGraphToOPFS()`) and emit local events (`db.emit()`).

## Implementation Considerations

*   **Canonical Serialization:** It is crucial that the `operation` is serialized in the exact same way by the emitter (before signing) and the receiver (before verification). Consider JSON Canonicalization Scheme (JCS) or IPLD-based formats.
*   **Signature Verification Function:** Implement a robust function for verifying WebAuthn or Metamask signatures. Do not use placeholders.
*   **Public Key Propagation:** Define a secure mechanism (likely an `setPublicKey` operation signed by an administrator or the user themselves during a registration process) for public keys to be associated with `userHandle`s and propagated through the graph.
*   **Full Synchronization Operations (`sync`, `syncReceive`):** These require special consideration. A `syncReceive` that replaces the entire graph could bypass granular checks. Evaluate if these operations need higher-level signatures or if trust relies on P2P layer mechanisms (e.g., Trystero room password).
*   **Key/Permission Revocation:** Revocation is a challenge in decentralized systems and needs careful design (e.g., signed revocation lists, or permissions/roles having expiration times).

## Benefits

*   **Resilience to Client-Side Tampering:** An emitter cannot force unauthorized operations even if they modify their local code.
*   **Distributed Authority:** Each node enforces the rules; there is no central server.
*   **Integration with Existing RBAC:** Leverages the already designed RBAC logic, adding the necessary cryptographic verification layer.

This model transforms RBAC from a locally executed policy (and thus vulnerable at the emitter) to a policy enforced by each receiver on operations whose authenticity has been cryptographically verified.
[![image](https://i.imgur.com/QPxGQEF.png)](https://i.imgur.com/QPxGQEF.png)

**Overview of Implemented Security in GDB (Distributed Graph Database)**

The security architecture of GDB is designed to provide authentication, integrity, and access control within a distributed, peer-to-peer (P2P) graph database environment. It relies on a combination of Ethereum-based cryptographic identities, the WebAuthn standard for robust user authentication, and a Role-Based Access Control (RBAC) system for granular authorization of operations.

**Key Security Components:**

1.  **User Identity Management (`SoftwareWalletManager`):**
    *   **Ethereum Identities:** Each user operates with a cryptographic identity derived from an Ethereum key pair (public and private).
    *   **WebAuthn Protection:** Instead of traditional passwords, users' private keys are encrypted using secrets derived from WebAuthn interactions (e.g., biometric data, FIDO2 security keys). This eliminates the need for users to remember complex passwords and protects against phishing attacks.
    *   **Session Management:** The `SoftwareWalletManager` handles the creation of new identities, loading of existing identities (via WebAuthn or mnemonic recovery phrases), and session logout, ensuring sensitive cryptographic material (the private key) is only available in memory when the user is authenticated.

2.  **Software Security Manager (SSM):**
    *   **Outgoing Operation Signing:** When an authenticated user performs an operation that modifies the database (e.g., `put`, `remove`, `link`), the SSM uses the user's active private key to cryptographically sign the operation before it is sent to other peers on the P2P network. This signature ensures **authenticity** (proof of who originated the operation) and **integrity** (proof that the operation was not altered in transit).
    *   **Incoming Operation Verification:** When a peer receives an operation from another:
        *   The SSM verifies the attached cryptographic signature. If the signature is invalid or does not match the declared sender, the operation is rejected or marked as unverified.
        *   If the signature is valid, the SSM consults the RBAC system (using the current state of the GDB database) to determine if the sending user (authenticated by the signature) has the necessary permissions to perform the specific action on the affected data. If permission is denied, the operation is rejected.
    *   **"Anonymous Verifier" Mode:** Even if a peer does not have an active local user session (e.g., a browser instance that is only observing), its SSM is capable of verifying signed and permitted operations sent by other authenticated peers, thus consistently applying security rules across the network.
    *   **Local Encryption (Optional):** The SSM can provide functionalities for the authenticated user to encrypt sensitive data for their own use, employing a key derived from their Ethereum identity.

3.  **Role-Based Access Control (`rbac.js`):**
    *   **Role and Permission Definition:** A hierarchy of roles (e.g., `guest`, `user`, `manager`, `admin`, `superadmin`) is established, with specific permissions assigned to each (e.g., `read`, `write`, `delete`, `assignRole`).
    *   **Role Assignment:** Users (identified by their Ethereum address) are assigned roles, which are stored as data within GDB itself.
    *   **Authorization:** The `SoftwareSecurityManager` utilizes RBAC functions to query the role of the user who originated an operation and verify if that role grants the necessary permission for the requested action.
    *   **Security Lifecycle Management:** `rbac.js` orchestrates the initialization of the security context, user login (activating the `signer` in the SSM), logout (deactivating the `signer`), and provides the interface for administrative operations like role assignment.

**P2P Security Flow:**

1.  A user on **Peer A** (sender) logs in, activating their `signer` in its SSM.
2.  Peer A performs a write operation.
3.  Peer A's SSM signs the operation and sends it to the network.
4.  **Peer B** (receiver), regardless of whether it has an active local session, receives the operation.
5.  Peer B's SSM:
    a.  Verifies Peer A's signature.
    b.  If the signature is valid, queries GDB for Peer A's role.
    c.  Uses RBAC to determine if Peer A's role permits the operation.
    d.  If both checks pass, the operation is considered validated and applied to Peer B's local graph. Otherwise, it is rejected.
6.  Operations that cannot be verified (e.g., unsigned or with an invalid signature) are discarded to maintain system integrity.

**Security in Full State Synchronization (`syncReceive`):**

To mitigate the risk of invalid state propagation during full graph synchronization between peers, additional strategies are implemented:

*   **Origin Pre-validation:** Local permission checks are performed before a `put` operation modifies the sender node's OPFS, reducing the likelihood of invalid data being persisted and subsequently synchronized.
*   **Node Verification in `applyFullGraph`:** When a full graph is received, an attempt is made to verify the permissions of the `lastModifiedBy` (if this metadata is available in the graph's nodes) for nodes that are newer than the local version. Nodes failing this permission check may be skipped.
*   **(Optional) Trust in Sync Sender:** Acceptance of full graphs can be restricted to only sending peers that hold high-trust roles (e.g., `admin`).

**Conclusion:**

Security in GDB is multi-layered, combining the robustness of public-key cryptography and WebAuthn for user authentication with a flexible RBAC system for action authorization. Digital signatures ensure the authenticity and integrity of operations on the P2P network. Permission validations are applied to individual operations and, 최대한 (as much as possible/to the extent possible), to full state synchronization, aiming for a balance between security, performance, and the characteristics of a distributed, eventually consistent system.

**Live Demo / Testbed:**

You can see GDB with its security features in action at our live testbed environment:
[GraphDB - RBAC + Security (WebAuthn Example)](https://estebanrfp.github.io/gdb/examples/rbac.html)
*(Please note: WebAuthn features require HTTPS or localhost/127.0.0.1 for testing).*
# 🔐 RBAC API Reference (for GDB)

> Provides Role-Based Access Control (RBAC), identity management (WebAuthn, Mnemonic), and security features for GDB instances. This system enables fine-grained permission control over data operations in a distributed P2P environment.

## 📥 Import

```javascript
// Assuming rbac.js is built into a file like rbac.min.js or similar
import * as rbac from 'gdb-p2p/dist/rbac.min.js'; // Adjust path as needed
// Or, if you export individual functions you might use:
// import { createSecurityContext, assignRole, ... } from 'gdb-p2p/dist/rbac.min.js';
// from CDN 
// import * as rbac from 'https://cdn.jsdelivr.net/npm/gdb-p2p/dist/rbac.min.js/+esm'; 
```

---

## Methods

| Method                                                 | Signature                                                                                         | Description                                                                                                                                                              |
|--------------------------------------------------------|---------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Core Setup & Lifecycle**                             |                                                                                                   |                                                                                                                                                                          |
| `createSecurityContext`                                | `(db: GraphDB, superAdminsArray?: string[]): Promise<void>`                                       | Initializes the RBAC security layer for a GDB instance. Primary entry point.                                                                                             |
| `clearSecurity`                                        | `(): Promise<void>`                                                                               | Logs out user, deactivates local signing, clears volatile identity. SM reverts to verifier-only.                                                                         |
| `setSecurityStateChangeCallback`                       | `(callback: (securityState: object) => void \| null): void`                                       | Sets a callback for RBAC security state changes (login, logout, etc.).                                                                                                    |
| **Identity Management**                                |                                                                                                   |                                                                                                                                                                          |
| `startNewUserRegistration`                             | `(): Promise<{address: string, mnemonic: string, privateKey: string} \| null>`                     | Generates a new, volatile Ethereum identity (mnemonic, private key, address).                                                                                            |
| `protectCurrentIdentityWithWebAuthn`                   | `(ethPrivateKeyForProtection?: string): Promise<string \| null>`                                  | Secures an ETH private key with WebAuthn, encrypts it, and starts a session.                                                                                             |
| `loginCurrentUserWithWebAuthn`                         | `(): Promise<string \| null>`                                                                     | Authenticates a previously WebAuthn-registered user and starts a session.                                                                                                |
| `loginOrRecoverUserWithMnemonic`                       | `(mnemonic: string): Promise<{address: string, mnemonic: string, privateKey: string} \| null>`      | Loads/recovers an ETH identity from a mnemonic phrase and starts a session.                                                                                              |
| **Role Management & Permissions**                      |                                                                                                   |                                                                                                                                                                          |
| `setCustomRoles`                                       | `(customRoles: CustomRolesObject): void`                                                          | Defines or overrides the default role hierarchy and permissions.                                                                                                         |
| `assignRole`                                           | `(db: GraphDB, targetUserEthAddress: string, role: string, expiresAt?: string\|Date\|number): Promise<void>` | Assigns a role to a user (subject to caller's permissions).                                                                                                              |
| `executeWithPermission`                                | `(db: GraphDB, operationName: string, actionCallback: (activeUserEthAddress: string) => Promise<any> \| any): Promise<any>` | Executes `actionCallback` only if current user has `operationName` permission. Verifies via current session (WebAuthn/Mnemonic). |
| **Data Encryption (Current User)**                     |                                                                                                   |                                                                                                                                                                          |
| `encryptDataForCurrentUser`                            | `(data: any): Promise<string>`                                                                    | Encrypts JSON-serializable data using the current active user's identity.                                                                                                |
| `decryptDataForCurrentUser`                            | `(encryptedString: string): Promise<any>`                                                         | Decrypts data previously encrypted by `encryptDataForCurrentUser` for the active user.                                                                                   |
| **UI State & Helper Functions**                        |                                                                                                   |                                                                                                                                                                          |
| `getActiveEthAddress`                                  | `(): string \| null`                                                                              | Gets the ETH address of the currently logged-in user with signing capability.                                                                                            |
| `isSecurityActive`                                     | `(): boolean`                                                                                     | Checks if a local user session is active with signing capabilities.                                                                                                      |
| `isCurrentSessionProtectedByWebAuthn`                  | `(): boolean`                                                                                     | Checks if the current active session was established/protected via WebAuthn.                                                                                             |
| `hasExistingWebAuthnRegistration`                      | `(): boolean`                                                                                     | Checks if WebAuthn registration details exist in localStorage for this site.                                                                                             |
| `getMnemonicForDisplayAfterRegistrationOrRecovery`     | `(): string \| null`                                                                              | Retrieves a "fresh" mnemonic if available from recent generation/recovery (use with caution).                                                                            |

*Note: `CustomRolesObject` refers to an object structured like `{ roleName: { can: ['permission1'], inherits: ['otherRole'] } }`.*

---

## 📖 Overview & Core Concepts

The RBAC module for GDB integrates several key security aspects:

1.  **Identity Management**: Users are identified by Ethereum addresses. The system supports:
    *   **WebAuthn**: Secure, passwordless authentication using biometrics or hardware keys to protect/unseal a user's Ethereum private key.
    *   **Mnemonic Phrases**: Traditional BIP39 phrases for account creation and recovery.
2.  **Role-Based Access Control (RBAC)**:
    *   A configurable hierarchy of roles (e.g., `guest`, `user`, `admin`) defines what actions users can perform.
    *   Permissions are granular (e.g., `read`, `write`, `assignRole`).
    *   Role assignments are stored within GDB itself, making them part of the synchronized state.
3.  **P2P Operation Security**:
    *   Outgoing database operations are cryptographically signed by the active user.
    *   Incoming operations from peers are verified for signature validity and sender permissions before being applied.
4.  **Local Data Encryption**: Authenticated users can encrypt/decrypt data for their own use, tied to their identity.

The **`SoftwareWalletManager`** handles identity material (private keys, mnemonics) and WebAuthn interactions. The **`SoftwareSecurityManager`** (configured on the GDB instance by this RBAC module) enforces P2P security by signing/verifying operations and checking RBAC permissions.

---

## 🚀 Core Setup & Lifecycle

### `createSecurityContext(db, superAdminsArray?)`

Initializes the RBAC security layer for a given GDB instance. This is the **primary entry point** for using the RBAC module. It configures GDB to use a `SoftwareSecurityManager` (initially in a verifier-only mode if no user is logged in), attempts silent WebAuthn login if applicable, and prepares the system for secure operations.

- **Parameters**:
  - `db` `{GraphDB}` – An initialized instance of `GraphDB`.
  - `superAdminsArray` `{Array<string>}` _(optional)_ – An array of Ethereum addresses (strings) that should be considered super administrators. These addresses will have the `superadmin` role by default if their user node doesn't exist or has no role.
- **Returns**: `{Promise<void>}`

#### Example

```javascript
import { GraphDB } from "gdb-p2p"; // Assuming GDB is a named export
import * as rbac from './rbac.min.js'; // Adjust path

const db = new GraphDB("myAppDB");
const SUPERADMIN_ADDRESSES = ["0xYourSuperAdminEthAddress1"];

async function initializeApp() {
  await db.ready; // Ensure GDB is ready before setting up RBAC
  await rbac.createSecurityContext(db, SUPERADMIN_ADDRESSES);
  console.log("RBAC Security Context Initialized for GDB.");
  // UI can now be updated based on rbac.isSecurityActive(), rbac.getActiveEthAddress(), etc.
}

initializeApp();
```

---

### `clearSecurity()`

Logs out the current user. This deactivates local signing capability by removing the active `signer` from GDB's `SoftwareSecurityManager`. It also clears any volatile identity information (like a just-generated mnemonic) and removes WebAuthn session flags from local storage. GDB's `SoftwareSecurityManager` will revert to (or remain in) a verifier-only mode for incoming P2P operations.

- **Returns**: `{Promise<void>}`

#### Example

```javascript
await rbac.clearSecurity();
console.log("User logged out, local signing capabilities deactivated.");
// Update UI to reflect logged-out state
```

---

### `setSecurityStateChangeCallback(callback)`

Sets a callback function to be notified of changes in the RBAC security state. This is useful for dynamic UI updates reflecting login status, active user, etc.

- **Parameters**:
  - `callback` `{(securityState: Object) => void | null}` – A function that will be called with a `securityState` object, or `null` to remove the existing callback.
    - `securityState` `{Object}`:
      - `isActive` `{boolean}` – True if a local user session is active with signing capabilities.
      - `activeAddress` `{string | null}` – The Ethereum address of the currently active user (if any), or `null`.
      - `isWebAuthnProtected` `{boolean}` – True if the current active session was initiated or is protected by WebAuthn.
      - `hasVolatileIdentity` `{boolean}` – True if a new ETH identity has been generated (e.g., via `startNewUserRegistration`) and is held in memory but not yet secured by WebAuthn.
      - `hasWebAuthnHardwareRegistration` `{boolean}` – True if WebAuthn registration details are found in localStorage for this browser/domain, indicating a WebAuthn credential exists.
- **Returns**: `{void}`

#### Example

```javascript
rbac.setSecurityStateChangeCallback((securityState) => {
  console.log("RBAC Security State Changed:", securityState);
  // Example UI update:
  const statusDisplay = document.getElementById('statusDisplay');
  if (securityState.isActive) {
    statusDisplay.textContent = `Logged in as: ${securityState.activeAddress}`;
  } else {
    statusDisplay.textContent = "Logged out. WebAuthn available: " + securityState.hasWebAuthnHardwareRegistration;
  }
});
```

---

## 🆔 Identity Management

These methods manage user identities, supporting both WebAuthn and mnemonic-based approaches.

### `startNewUserRegistration()`

Generates a new, temporary Ethereum identity (address, private key, mnemonic). This identity is volatile (held in memory) and is intended for immediate use, typically followed by protection with WebAuthn or a direct mnemonic-based login. If a security session is already active, `clearSecurity()` will be called first.

- **Returns**: `{Promise<{address: string, mnemonic: string, privateKey: string} | null>}` – An object containing the new identity details (address, mnemonic, privateKey), or `null` if generation fails.

#### Example

```javascript
try {
  const newIdentity = await rbac.startNewUserRegistration();
  if (newIdentity) {
    console.log("New ETH Identity Generated (Volatile):");
    console.log("Address:", newIdentity.address);
    console.log("IMPORTANT - Save Mnemonic Phrase NOW:", newIdentity.mnemonic);
    // UI should strongly prompt user to securely save the mnemonic,
    // then offer to protect this new identity with WebAuthn.
  }
} catch (error) {
  console.error("Failed to generate new identity:", error);
}
```

---

### `protectCurrentIdentityWithWebAuthn(ethPrivateKeyForProtection?)`

Initiates the WebAuthn registration process to protect an Ethereum private key. The private key is encrypted using a WebAuthn-derived secret and stored in localStorage.
If `ethPrivateKeyForProtection` (a hex string) is provided, it uses that key. Otherwise, it attempts to use the private key from a `volatileIdentity` (previously generated by `startNewUserRegistration`). Upon successful WebAuthn registration, a local signing session is activated with this identity.

- **Parameters**:
  - `ethPrivateKeyForProtection` `{string}` _(optional)_ – The Ethereum private key (hex string) to protect. If omitted, uses the key from the current volatile identity, if one exists.
- **Returns**: `{Promise<string | null>}` – The Ethereum address of the protected identity if successful, otherwise `null`.

#### Example

```javascript
// Assuming newIdentity was obtained from startNewUserRegistration()
// const privateKey = newIdentity.privateKey;
// Or, if the user provided an existing private key they wish to protect with WebAuthn:
// const privateKey = "0xUserProvidedPrivateKeyHex...";

try {
  // const privateKeyToUse = ... get from newIdentity or user input ...
  const protectedAddress = await rbac.protectCurrentIdentityWithWebAuthn(privateKeyToUse);
  if (protectedAddress) {
    console.log(`Identity ${protectedAddress} successfully protected with WebAuthn and session started.`);
  } else {
    console.error("WebAuthn protection failed. Ensure browser support and HTTPS/localhost.");
  }
} catch (error) {
  console.error("Error during WebAuthn protection:", error);
}
```

---

### `loginCurrentUserWithWebAuthn()`

Initiates the WebAuthn authentication (assertion) process for a user previously registered with WebAuthn on this browser/domain. This requires user interaction with their WebAuthn authenticator (e.g., biometrics, security key). If successful, it decrypts the stored Ethereum private key and activates a local signing session.

- **Returns**: `{Promise<string | null>}` – The Ethereum address of the logged-in user if successful, otherwise `null`.

#### Example

```javascript
try {
  const loggedInAddress = await rbac.loginCurrentUserWithWebAuthn();
  if (loggedInAddress) {
    console.log(`Successfully logged in with WebAuthn as ${loggedInAddress}.`);
  } else {
    console.warn("WebAuthn login failed. Ensure an authenticator is registered and used correctly for this site.");
  }
} catch (error) {
  console.error("Error during WebAuthn login:", error);
}
```

---

### `loginOrRecoverUserWithMnemonic(mnemonic)`

Loads or recovers an Ethereum identity using a provided BIP39 mnemonic phrase. If successful, this identity becomes active for the current session with signing capabilities. The session established this way is **not** WebAuthn-protected by this call alone; `protectCurrentIdentityWithWebAuthn` would need to be called subsequently if WebAuthn protection is desired for this identity on this device.

- **Parameters**:
  - `mnemonic` `{string}` – The BIP39 mnemonic phrase.
- **Returns**: `{Promise<{address: string, mnemonic: string, privateKey: string} | null>}` – An object with the identity details if successful, otherwise `null`.

#### Example

```javascript
const mnemonicPhrase = "your twelve word secret recovery phrase goes here..."; // User provides this
try {
  const recoveredIdentity = await rbac.loginOrRecoverUserWithMnemonic(mnemonicPhrase);
  if (recoveredIdentity) {
    console.log(`Logged in/Recovered identity for ${recoveredIdentity.address}.`);
    // User can now optionally call protectCurrentIdentityWithWebAuthn()
    // using recoveredIdentity.privateKey if they wish to secure this identity with WebAuthn
    // for future logins on this device.
  } else {
    console.error("Failed to log in/recover with mnemonic. Please check the phrase.");
  }
} catch (error) {
  console.error("Error during mnemonic login/recovery:", error);
}
```

---

## 👑 Role Management & Permissions

### `setCustomRoles(customRoles)`

Defines or overrides the default role hierarchy and associated permissions. This allows for fine-grained, application-specific access control configurations.

- **Signature**: `(customRoles: CustomRolesObject): void`
- **Parameters**:
  - `customRoles` `{Object}` – An object defining the custom roles. The structure should be `{ roleName: { can: ['permission1', 'permission2'], inherits: ['anotherRoleName'] } }`.
- **Returns**: `{void}`

#### Custom Roles Configuration Example
```javascript
// import { setCustomRoles } from "gdb-p2p/rbac"; // Example import path

const myAppRoles = {
  viewer: { can: ['read'] },
  commenter: { can: ['addComment'], inherits: ['viewer'] },
  editor: { can: ['write', 'editPost'], inherits: ['commenter'] },
  moderator: { can: ['deleteComment', 'deletePost'], inherits: ['editor'] },
  siteAdmin: { can: ['assignRole', 'manageUsers'], inherits: ['moderator']}
};
rbac.setCustomRoles(myAppRoles); // Use the imported rbac object
console.log("Custom roles have been set.");
```
This allows for granular control over permissions and role inheritance, tailored to the application's needs.

---

### `assignRole(db, targetUserEthAddress, role, expiresAt?)`

Assigns a specified role to a target user's Ethereum address. This operation itself is subject to RBAC: the currently authenticated user must have the `assignRole` permission (or be a superadmin) to successfully execute this. Role assignments are stored as nodes within the GDB instance, making them part of the synchronized, distributed state. Role assignments with expiration are useful for temporary access control, ensuring roles automatically expire after the specified duration.

- **Signature**: `(db: GraphDB, targetUserEthAddress: string, role: string, expiresAt?: string | Date | number): Promise<void>`
- **Parameters**:
  - `db` `{GraphDB}` – The GDB instance where user role nodes are stored and managed.
  - `targetUserEthAddress` `{string}` – The Ethereum address of the user to whom the role will be assigned.
  - `role` `{string}` – The name of the role to assign (e.g., `'user'`, `'manager'`). Must be a role defined in the active role configuration.
  - `expiresAt` `{string | Date | number}` _(optional)_ – An ISO date string, JavaScript Date object, or a timestamp in milliseconds indicating when this role assignment should expire. If `null` or omitted, the role assignment does not expire.
- **Returns**: `{Promise<void>}` – The promise resolves on successful initiation of the role assignment (i.e., the `put` operation to GDB is sent). It throws an error if the current user lacks permission to assign roles, or if parameters are invalid.

#### Example: Assigning a Role with Expiration

```javascript
// Assuming 'db' is your GDB instance and the current user has 'assignRole' permission.
try {
  const targetUser = "0xTargetUserAddressToBeAssignedARole...";
  const newRole = "editor";
  const thirtyDaysFromNow = new Date(Date.now() + 30 * 24 * 60 * 60 * 1000); // Expires in 30 days

  await rbac.assignRole(db, targetUser, newRole, thirtyDaysFromNow);
  console.log(`Role '${newRole}' assignment request sent for ${targetUser}, expiring on ${thirtyDaysFromNow.toISOString()}.`);
} catch (error) {
  console.error(`Failed to assign role: ${error.message}`);
}
```

---

### `executeWithPermission(db, operationName, actionCallback)`

A utility function that first verifies if the currently authenticated user has the specified `operationName` permission (based on their role stored in GDB and current authentication method like WebAuthn or a mnemonic-based session via Metamask/ethers.js Wallet). If permission is granted, it then executes the provided `actionCallback` function. This is a recommended way to perform permission checks *before* attempting a potentially restricted GDB operation or other sensitive actions.

- **Signature**: `(db: GraphDB, operationName: string, actionCallback: (activeUserEthAddress: string) => Promise<any> | any): Promise<any>`
- **Parameters**:
  - `db` `{GraphDB}` – The GDB instance, used for retrieving the current user's role for permission checking.
  - `operationName` `{string}` – The name of the permission/action to check against the user's role (e.g., `'write'`, `'delete'`, `'publish'`).
  - `actionCallback` `{(activeUserEthAddress: string) => Promise<any> | any}` – An asynchronous or synchronous function to execute if the permission check passes. This callback receives the active user's Ethereum address as its first argument.
- **Returns**: `{Promise<any>}` – A promise that resolves with the return value of `actionCallback` if permission is granted. It rejects with an error if permission is denied, if no user is authenticated with signing capability, or if other issues occur during the permission check or callback execution.

#### Example: Protected Operation with Permission Verification

```javascript
// Attempt to delete a GDB node, but only if the current user has 'delete' permission.
const nodeIdToDelete = "some_node_id";
try {
  // Connects with current session (WebAuthn/Mnemonic) to sign and verify permissions before executing the function
  const deleteResult = await rbac.executeWithPermission(db, 'delete', async (currentUserAddress) => {
    console.log(`User ${currentUserAddress} has 'delete' permission. Proceeding to delete node ${nodeIdToDelete}.`);
    await db.remove(nodeIdToDelete); // The actual GDB operation, will be signed.
    return `Node ${nodeIdToDelete} delete operation sent.`;
  });
  console.log(deleteResult);
} catch (error) {
  console.error(`Operation to delete node ${nodeIdToDelete} failed: ${error.message}`);
}
```

---

## 🔒 Data Encryption (for Current User)

These functions leverage GDB's `SoftwareSecurityManager` (which must have an active `signer` from the current user's session) to encrypt and decrypt data. The encryption is tied to the user's Ethereum identity, ensuring only they can decrypt it.

### `encryptDataForCurrentUser(data)`

Encrypts the provided data using a symmetric key (AES-GCM) derived from the current active user's Ethereum private key.

- **Parameters**:
  - `data` `{any}` – The data to encrypt. It must be JSON-serializable.
- **Returns**: `{Promise<string>}` – A JSON string containing the encrypted payload, typically including an initialization vector (IV) and the ciphertext, ready for storage.

#### Example

```javascript
const mySensitiveInfo = { secretKey: "a_very_secret_api_key", accessLevel: "confidential" };
try {
  const encryptedPayloadString = await rbac.encryptDataForCurrentUser(mySensitiveInfo);
  console.log("Encrypted Payload:", encryptedPayloadString);
  // This encryptedPayloadString can now be safely stored, e.g., in a GDB node.
} catch (error) {
  console.error("Encryption failed (ensure user is logged in):", error.message);
}
```

---

### `decryptDataForCurrentUser(encryptedString)`

Decrypts a string that was previously encrypted using `encryptDataForCurrentUser` by the current active user.

- **Parameters**:
  - `encryptedString` `{string}` – The JSON string containing the encrypted payload (IV, ciphertext, type) obtained from `encryptDataForCurrentUser`.
- **Returns**: `{Promise<any>}` – The original, decrypted data.

#### Example

```javascript
// Assuming 'storedEncryptedPayload' holds the string from a previous encryption
try {
  const originalData = await rbac.decryptDataForCurrentUser(storedEncryptedPayload);
  console.log("Decrypted Data:", originalData);
  // Now you can use originalData.secretKey, originalData.accessLevel, etc.
} catch (error) {
  console.error("Decryption failed (ensure correct user is logged in or data is not corrupt):", error.message);
}
```

---

## ℹ️ UI State & Helper Functions

These are utility functions primarily intended for querying the current RBAC and identity state, often used for updating user interfaces.

### `getActiveEthAddress()`
- **Description**: Returns the Ethereum address of the currently logged-in user who has an active signing session.
- **Returns**: `{string | null}` – The Ethereum address, or `null` if no session with signing capability is active.

### `isSecurityActive()`
- **Description**: Checks if there is an active local user session with signing capabilities (i.e., GDB's `SoftwareSecurityManager` has an active `signer`).
- **Returns**: `{boolean}` – `true` if signing is active, `false` otherwise.

### `isCurrentSessionProtectedByWebAuthn()`
- **Description**: Indicates if the current active signing session was established or is protected using WebAuthn.
- **Returns**: `{boolean}` – `true` if the session is WebAuthn-based, `false` otherwise (e.g., mnemonic-based).

### `hasExistingWebAuthnRegistration()`
- **Description**: Checks if WebAuthn registration details are found in the browser's `localStorage` for the current website/domain, suggesting a user has previously registered a WebAuthn authenticator.
- **Returns**: `{boolean}` – `true` if registration details exist, `false` otherwise.

### `getMnemonicForDisplayAfterRegistrationOrRecovery()`
- **Description**: Retrieves the mnemonic phrase if a new identity was just generated (via `startNewUserRegistration`) or an identity was just recovered/loaded via mnemonic (via `loginOrRecoverUserWithMnemonic`), AND the session is not yet (or not solely) a WebAuthn-protected one. This is for displaying a "fresh" mnemonic that's still in volatile memory. Returns `null` if the session is purely WebAuthn-based from the start, or no such volatile mnemonic is available.
- **Returns**: `{string | null}` – The mnemonic phrase or `null`.
- **Caution**: Displaying mnemonic phrases should be done with extreme care, warning users about the security risks.

---

## 📝 Notes on Decentralization and PoC Status

> The current RBAC implementation, particularly role management, operates by storing role assignments within GDB itself. While GDB is a P2P database, the authority for assigning roles ultimately relies on the permissions defined (e.g., `superadmin` having `assignRole`).
>
> The goal is to create a fully client-side, decentralized system. All operations are executed client-side. Future research and development may explore:
> - Verifying role assignments or complex permissions via smart contracts for a higher degree of decentralized trust and tamper-resistance.
> - Advanced cryptographic techniques for P2P group-based permissions.
>
> For now, the system functions as a robust proof-of-concept for P2P applications requiring sophisticated access control.

---

## ⚠️ API Stability

> This RBAC API is under active development alongside GDB. **Breaking changes may occur** in future versions.
> Always consult the project's `CHANGELOG` or release notes for updates before upgrading. Use with consideration in production environments.

## Usage Examples

You can find practical examples of how to use this library in the [examples](https://github.com/estebanrfp/gdb/wiki/EXAMPLES.md) document.

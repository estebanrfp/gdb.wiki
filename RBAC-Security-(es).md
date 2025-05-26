[![image](https://i.imgur.com/QPxGQEF.png)](https://i.imgur.com/QPxGQEF.png)

**Seguridad Implementada en GDB (Base de datos de gráficos distribuidos)**

La arquitectura de seguridad de GDB está diseñada para proporcionar autenticación, integridad y control de acceso en un entorno de base de datos gráfica distribuida y peer-to-peer (P2P). Se basa en una combinación de identidades criptográficas basadas en Ethereum, el estándar WebAuthn para una autenticación robusta del usuario, y un sistema de Control de Acceso Basado en Roles (RBAC) para la autorización granular de operaciones.

**Componentes Clave de la Seguridad:**

1.  **Gestión de Identidad del Usuario (`SoftwareWalletManager`):**
    *   **Identidades Ethereum:** Cada usuario opera con una identidad criptográfica derivada de un par de claves Ethereum (pública y privada).
    *   **Protección con WebAuthn:** Las claves privadas de los usuarios, en lugar de protegerse con contraseñas tradicionales, se cifran utilizando secretos derivados de interacciones WebAuthn (ej. datos biométricos, llaves de seguridad FIDO2). Esto elimina la necesidad de que los usuarios recuerden contraseñas complejas y protege contra ataques de phishing.
    *   **Gestión de Sesión:** El `SoftwareWalletManager` maneja la creación de nuevas identidades, la carga de identidades existentes (vía WebAuthn o frases mnemónicas de recuperación) y el cierre de sesión, asegurando que el material criptográfico sensible (clave privada) solo esté disponible en memoria cuando el usuario está autenticado.

2.  **Gestor de Seguridad del Software (`SoftwareSecurityManager` - SSM):**
    *   **Firma de Operaciones Salientes:** Cuando un usuario autenticado realiza una operación que modifica la base de datos (ej. `put`, `remove`, `link`), el SSM utiliza la clave privada activa del usuario para firmar criptográficamente la operación antes de que se envíe a otros peers en la red P2P. Esta firma asegura la **autenticidad** (prueba de quién originó la operación) y la **integridad** (prueba de que la operación no fue alterada en tránsito).
    *   **Verificación de Operaciones Entrantes:** Cuando un peer recibe una operación de otro:
        *   El SSM verifica la firma criptográfica adjunta. Si la firma es inválida o no coincide con el remitente declarado, la operación es rechazada o marcada como no verificada.
        *   Si la firma es válida, el SSM consulta el sistema RBAC (utilizando el estado actual de la base de datos GDB) para determinar si el usuario remitente (autenticado por la firma) tiene los permisos necesarios para realizar la acción específica sobre los datos afectados. Si no tiene permiso, la operación es rechazada.
    *   **Modo de "Verificador Anónimo":** Incluso si un peer no tiene una sesión de usuario local activa (ej. un navegador que solo observa), su SSM es capaz de verificar las operaciones firmadas y permitidas enviadas por otros peers autenticados, aplicando así las reglas de seguridad de manera consistente en toda la red.
    *   **Cifrado Local (Opcional):** El SSM puede proporcionar funcionalidades para que el usuario autenticado cifre datos sensibles para su propio uso, utilizando una clave derivada de su identidad Ethereum.

3.  **Control de Acceso Basado en Roles (`rbac.js`):**
    *   **Definición de Roles y Permisos:** Se establece una jerarquía de roles (ej. `guest`, `user`, `manager`, `admin`, `superadmin`) con permisos específicos asignados a cada uno (ej. `read`, `write`, `delete`, `assignRole`).
    *   **Asignación de Roles:** Los usuarios (identificados por su dirección Ethereum) tienen roles asignados que se almacenan como datos dentro de la propia GDB.
    *   **Autorización:** El `SoftwareSecurityManager` utiliza las funciones de RBAC para consultar el rol del usuario que originó una operación y verificar si ese rol le concede el permiso necesario para la acción solicitada.
    *   **Gestión del Ciclo de Vida de Seguridad:** `rbac.js` orquesta la inicialización del contexto de seguridad, el inicio de sesión (activando el `signer` en el SSM), el cierre de sesión (desactivando el `signer`), y proporciona la interfaz para operaciones administrativas como la asignación de roles.

**Flujo de Seguridad P2P:**

1.  Un usuario en el **Peer A** (emisor) inicia sesión, activando su `signer` en el SSM.
2.  El Peer A realiza una operación de escritura.
3.  El SSM del Peer A firma la operación y la envía a la red.
4.  El **Peer B** (receptor), independientemente de si tiene una sesión local activa, recibe la operación.
5.  El SSM del Peer B:
    a.  Verifica la firma del Peer A.
    b.  Si la firma es válida, consulta GDB para obtener el rol del Peer A.
    c.  Utiliza RBAC para determinar si el rol del Peer A permite la operación.
    d.  Si ambas verificaciones son exitosas, la operación se considera validada y se aplica al grafo local del Peer B. De lo contrario, se rechaza.
6.  Las operaciones que no pueden ser verificadas (ej. sin firma o con firma inválida) son descartadas para mantener la integridad del sistema.

**Seguridad en la Sincronización de Estado Completo (`syncReceive`):**

Para mitigar el riesgo de que un estado no válido se propague durante la sincronización completa del grafo entre peers, se implementan estrategias adicionales:

*   **Pre-validación en el Origen:** Se realizan verificaciones de permisos locales antes de que una operación `put` modifique el OPFS del nodo emisor, reduciendo la probabilidad de que datos inválidos se persistan y luego se sincronicen.
*   **Verificación de Nodos en `applyFullGraph`:** Cuando se recibe un grafo completo, se intenta verificar los permisos del `lastModifiedBy` (si esta metadata está disponible en los nodos del grafo) para los nodos que son más recientes que la versión local. Los nodos que no pasan esta verificación de permisos pueden ser omitidos.
*   **(Opcional) Confianza en el Remitente del Sync:** Se puede restringir la aceptación de grafos completos solo a peers emisores que tengan roles de alta confianza (ej. `admin`).

**Conclusión:**

La seguridad en GDB es multicapa, combinando la robustez de la criptografía de clave pública y WebAuthn para la autenticación del usuario, con un sistema RBAC flexible para la autorización de acciones. Las firmas digitales aseguran la autenticidad e integridad de las operaciones en la red P2P, y las validaciones de permisos se aplican tanto a operaciones individuales como, en la medida de lo posible, a la sincronización de estado completo, buscando un equilibrio entre seguridad, rendimiento y las características de un sistema distribuido convergente.

You can see GDB with its security features in action at our live testbed environment:
[GraphDB - RBAC + Security (WebAuthn Example)](https://estebanrfp.github.io/gdb/examples/rbac.html)
*(Please note: WebAuthn features require HTTPS or localhost/127.0.0.1 for testing).*
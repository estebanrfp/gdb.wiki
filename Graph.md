graph TD
    %% Define Subgraphs for Clarity
    subgraph Cliente Web
        Browser[🌐 Navegador Web]
    end

    subgraph "Instancia Servidor 1 (Peer A)"
        direction TB
        subgraph "Proceso Node.js A"
            Express_A[📡 Express Server A\n(Sirve HTML/SSE)]
            GDB_A[⚙️ Core GraphDB A\n- Lógica Grafo\n- Resolve Conflicto (LWW)\n- Lógica Sync P2P]
            Clock_A[🕒 HybridClock A\n(Genera/Actualiza Timestamps)]
        end
        FS_A[(💾 Almacenamiento Local A\n_graph.msgpack\n_timestamp.json)]

        %% Internal Connections A
        GDB_A -- Usa --> Clock_A
        GDB_A -- Guarda/Carga --> FS_A
        Clock_A -- Se actualiza con --> FS_A
        GDB_A -- Envía eventos SSE --> Express_A
        Express_A -- Comunica con --> Browser
        GDB_A -- Envía/Recibe Datos --> P2PNetwork[🕸️ Red P2P (Trystero/WebRTC)]

    end

    subgraph "Instancia Servidor 2 (Peer B)"
        direction TB
         subgraph "Proceso Node.js B"
            Express_B[📡 Express Server B]
            GDB_B[⚙️ Core GraphDB B\n- Lógica Grafo\n- Resolve Conflicto (LWW)\n- Lógica Sync P2P]
            Clock_B[🕒 HybridClock B\n(Genera/Actualiza Timestamps)]
        end
        FS_B[(💾 Almacenamiento Local B\n_graph.msgpack\n_timestamp.json)]

        %% Internal Connections B
        GDB_B -- Usa --> Clock_B
        GDB_B -- Guarda/Carga --> FS_B
        Clock_B -- Se actualiza con --> FS_B
        %% GDB_B -- Envía eventos SSE --> Express_B %% (Podría tener su propio cliente)
        GDB_B -- Envía/Recibe Datos --> P2PNetwork

    end

    %% Peer N (Implied)
    subgraph "Otras Instancias (Peer N...)"
        OtherPeers((...))
        OtherPeers -- Envía/Recibe Datos --> P2PNetwork
    end

    %% External Connections
    Browser -- Petición HTTP --> Express_A

    %% Style Nodes
    style Browser fill:#ffeedd,stroke:#333
    style Express_A fill:#e0e0ff,stroke:#333
    style Express_B fill:#e0e0ff,stroke:#333
    style GDB_A fill:#ddeeff,stroke:#333,stroke-width:2px
    style GDB_B fill:#ddeeff,stroke:#333,stroke-width:2px
    style Clock_A fill:#fff0b3,stroke:#333
    style Clock_B fill:#fff0b3,stroke:#333
    style FS_A fill:#ffffcc,stroke:#333
    style FS_B fill:#ffffcc,stroke:#333
    style P2PNetwork fill:#d4fada,stroke:#333,stroke-width:2px
    style OtherPeers fill:#eee,stroke:#666

    %% Link P2P explicitly (though arrows to P2PNetwork imply connection)
    %% GDB_A <--> P2PNetwork
    %% GDB_B <--> P2PNetwork
    %% OtherPeers <--> P2PNetwork
    linkStyle default interpolate basis
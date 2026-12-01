# System Architecture

CUCM AI Health Monitor follows a modular, layered client-server architecture hosted on a Windows controller/jump server (`10.106.44.24:8020`) with outbound read-only connectivity to Cisco CUCM clusters (e.g., `10.197.206.141`) and AI inference providers.

```mermaid
flowchart TB
    User["VoiceOps / NOC Engineer Browser<br/>http://10.106.44.24:8020"]

    subgraph AppHost["Application Host (0.0.0.0:8020)"]
        UI["Frontend Dashboard<br/>HTML5 / CSS3 / Vanilla JS"]
        API["FastAPI Application<br/>backend/main.py"]
        Agents["Hybrid AI Assistant<br/>backend/agents/"]
        Tools["16 Read-Only CUCM Tools<br/>backend/tools/"]
        Collectors["Health Collectors & Analyzers<br/>backend/collectors/ & backend/analyzers/"]
        Devices["DeviceManager & CredentialManager<br/>Fernet Vault (data/devices/)"]
        Reports["Report Generator<br/>HTML / PDF / CSV / JSON"]
        Store["Snapshot Store & Logs<br/>data/ & logs/"]
    end

    subgraph CUCM["Cisco CUCM Cluster (e.g. 10.197.206.141)"]
        AXL["AXL SOAP / SQL<br/>HTTPS :8443/axl/"]
        RIS["RISPort70 Serviceability<br/>HTTPS :8443/.../RISService70"]
        PM["PerfMon Service2<br/>HTTPS :8443/.../PerfmonService"]
        SSH["CUCM Admin CLI<br/>SSH :22"]
    end

    subgraph LLM["Hierarchical LLM Gateway"]
        Gem["1. Google Gemini API<br/>(HTTPS :443)"]
        OR["2. OpenRouter API<br/>(HTTPS :443)"]
        Ol["3. Remote Ollama<br/>10.106.44.12:11434"]
    end

    User -->|"HTTP :8020"| UI
    UI -->|"REST /api/*"| API
    API --> Collectors
    API --> Agents
    API --> Devices
    API --> Reports
    Collectors -->|"Netmiko/Paramiko/AXL"| SSH
    Collectors --> AXL
    Agents --> Tools
    Tools --> AXL
    Tools --> RIS
    Tools --> PM
    Tools --> SSH
    Agents -->|"Failover Gateway"| Gem
    Gem -.->|"On Error"| OR
    OR -.->|"On Error"| Ol
    Collectors --> Store
    Reports --> Store
```

## Architectural Principles

1. **Read-Only by Construction:** Every CUCM transport enforces read-only policies (CLI command allowlists, `SELECT`-only SQL templates, read-only SOAP operations).
2. **Per-Server Isolation:** `DeviceManager` resolves target hosts dynamically by explicit `server_id`, IP/hostname mention in chat, or the configured default server.
3. **Graceful Degradation:** If PerfMon returns zero-delta counters, CPU collection falls back to Netmiko SSH; if all LLM providers fail, `ResponseFormatter` delivers deterministic Python answers from live tool output.
4. **Zero-Secret Leakage:** Fernet-encrypted credentials are never serialized to API responses, chat evidence, or logs.

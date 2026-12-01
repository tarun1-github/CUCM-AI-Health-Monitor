# Component Diagram

```mermaid
flowchart TB
    subgraph Frontend["frontend/"]
        HTML["index.html"]
        CSS["dashboard.css"]
        JS["dashboard.js"]
    end

    subgraph API["backend/api/routes/"]
        H["health.py"]
        D["devices.py"]
        R["reports.py"]
        A["assistant.py"]
    end

    subgraph Domain["Core Services"]
        COL["collectors/ + analyzers/"]
        DEV["devices/ (Fernet Vault)"]
        REP["reports/ (PDF/HTML/CSV/JSON)"]
        AGT["agents/ + ai/ + tools/"]
    end

    subgraph Integrations["Connectivity & Integrations"]
        AXL["cucm_axl/ (SOAP, SQL, RISPort70)"]
        PM["cucm_perfmon/"]
        SSH["netmiko_client.py / ssh_client.py"]
    end

    Frontend --> API
    H --> COL
    D --> DEV
    R --> REP
    A --> AGT
    COL --> AXL
    COL --> SSH
    AGT --> AXL
    AGT --> PM
    AGT --> SSH
```

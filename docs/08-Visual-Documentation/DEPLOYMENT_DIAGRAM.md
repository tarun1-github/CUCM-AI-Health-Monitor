# Deployment Diagram

```mermaid
flowchart TB
    subgraph WinHost["Windows Server / Host (10.106.44.24)"]
        Task["Windows Scheduled Task<br/>CUCM-AI-HealthMonitor (AtStartup)"]
        PS["scripts/run.ps1"]
        Venv[".venv/Scripts/python.exe<br/>uvicorn backend.main:app --host 0.0.0.0 --port 8020"]
        FS["Local Storage<br/>.env, config/, data/devices/, data/raw/, reports/, logs/"]
        Task --> PS --> Venv
        Venv --> FS
    end

    subgraph Targets["Managed CUCM Nodes"]
        PUB["10.197.206.141<br/>CUCM 15.0.1.12900-234"]
    end

    Venv -->|"HTTPS :8443 & SSH :22"| PUB
```

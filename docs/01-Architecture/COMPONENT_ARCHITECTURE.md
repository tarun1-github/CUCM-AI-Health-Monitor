# Component Architecture

## Core Component Map

```mermaid
flowchart LR
    subgraph WebUI["Frontend (Vanilla JS)"]
        KPI["KPI & Health Cards"]
        DevModal["Device Manager Modal"]
        Chat["Floating AI Assistant"]
    end

    subgraph FastAPI["FastAPI Routers"]
        R_H["/api/health/*"]
        R_D["/api/devices/*"]
        R_R["/api/reports/*"]
        R_A["/api/assistant/*"]
    end

    subgraph Engine["Core Engines"]
        HealthOrch["cucm_health.py + HealthAnalyzer"]
        DevMgr["DeviceManager + CredentialManager"]
        RepGen["ReportGenerator"]
        Agent["CUCMAssistantAgent"]
    end

    subgraph Clients["CUCM Clients"]
        Netmiko["CUCMNetmikoClient / CUCMSSHClient"]
        AXL["CUCMAXLClient + Soap/SQL"]
        RIS["RisPort70Client"]
        PM["CUCMPerfMonClient"]
    end

    KPI --> R_H --> HealthOrch
    DevModal --> R_D --> DevMgr
    KPI --> R_R --> RepGen
    Chat --> R_A --> Agent

    HealthOrch --> Netmiko
    HealthOrch --> AXL
    Agent --> AXL
    Agent --> RIS
    Agent --> PM
    Agent --> Netmiko
```

## Key Component Responsibilities

- **`CUCMHealthCollector` (`backend/collectors/cucm_health.py`):** Coordinates `SystemHealthCollector`, `CPUMemoryCollector`, `DiskHealthCollector`, `ServiceHealthCollector`, and `NetworkHealthCollector`, plus AXL cluster node discovery.
- **`HealthAnalyzer` (`backend/analyzers/health_analyzer.py`):** Evaluates metrics via `ThresholdEngine`, detects anomalies via `IssueDetector`, computes weighted health score (`0–100`), and tracks section coverage (`9/9` sections).
- **`DeviceManager` (`backend/devices/device_manager.py`):** Thread-safe registry (`DeviceRegistry`) and encrypted vault (`CredentialManager`) with `resolve_target()` for IP/hostname/server_id matching.
- **`AXLToolRegistry` (`backend/integrations/cucm_axl/tool_registry.py`):** Central registry enforcing `read_only=True` and classifying exceptions into `AUTHENTICATION_FAILED`, `CONNECTION_FAILED`, or `QUERY_FAILED`.
- **`CUCMAssistantAgent` (`backend/agents/cucm_agent.py`):** Orchestrates intent routing, target resolution, tool execution, LLM interpretation, fallback formatting, and `CUCMExecutionEvidence` assembly.

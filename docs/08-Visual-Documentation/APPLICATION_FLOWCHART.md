# Application Flowchart

```mermaid
flowchart TD
    Start["Operator Opens http://10.106.44.24:8020"] --> Action{"Choose Workflow"}

    Action -->|"Health Check"| H1["POST /api/health/full"]
    H1 --> H2["Background Task: 5 SSH Collectors + AXL Cluster"]
    H2 --> H3["HealthAnalyzer: Thresholds, Issues, Score, Coverage"]
    H3 --> H4["Save Snapshot + Update KPI Cards"]
    H4 --> H5["Export HTML / PDF / CSV / JSON"]

    Action -->|"AI Assistant"| A1["POST /api/assistant/chat"]
    A1 --> A2{"IntentRouter (auto/general/cucm)"}
    A2 -->|"GENERAL_AI"| A3["LLMGatewayClient"]
    A2 -->|"CUCM_OPERATION / HYBRID"| A4["DeviceManager.resolve_target()"]
    A4 --> A5["AXLToolRegistry.execute()"]
    A5 --> A6{"CUCM Retrieval OK?"}
    A6 -->|"Yes"| A7["LLM Interpret + CUCMExecutionEvidence"]
    A6 -->|"No"| A8["Return Explicit Auth/Conn/Query Failure"]
    A7 --> A9["Render Dual Badges + Evidence Panels"]
```

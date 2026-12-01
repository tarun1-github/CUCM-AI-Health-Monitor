# Data Flow Architecture

CUCM AI Health Monitor has two primary runtime data flows: **Health Monitoring Snapshots** and **Live AI Assistant Queries**.

## 1. Health Monitoring Data Flow

```mermaid
sequenceDiagram
    participant UI as Dashboard UI
    participant API as /api/health/full
    participant Col as Collectors (SSH/AXL)
    participant Ana as HealthAnalyzer
    participant Store as SnapshotStore
    participant Rep as ReportGenerator

    UI->>API: POST /api/health/full
    API-->>UI: 202 / task_id
    API->>Col: Run 5 SSH collectors + AXL cluster query
    Col-->>API: Raw metrics & command outputs
    API->>Ana: analyze(snapshot)
    Ana-->>API: Weighted score, coverage %, issues
    API->>Store: Save raw JSON + consolidated snapshot
    UI->>API: GET /api/health/tasks/{task_id}
    API-->>UI: Completed snapshot + KPIs
    UI->>Rep: POST /api/reports/export/pdf
    Rep-->>UI: Generated report file
```

## 2. Live AI Assistant Data Flow

1. **Request:** User sends `POST /api/assistant/chat` with `message`, `mode` (`auto` | `general` | `cucm`), `session_id`, and optional `server_id`.
2. **Intent Routing:** `IntentRouter.route()` classifies the request as `GENERAL_AI`, `CUCM_OPERATION`, `HYBRID`, or `CLARIFICATION_REQUIRED`.
3. **Target Resolution:** `DeviceManager.resolve_target()` extracts any explicit IP/hostname from the question or falls back to `server_id` / default server.
4. **Live Retrieval (Stage 1):** `AXLToolRegistry.execute()` runs the selected tool (AXL SOAP, AXL SQL, RISPort70, PerfMon, or SSH) and records `cucm_retrieval_status` (`DATA_RETRIEVED` vs. failure states).
5. **LLM Interpretation (Stage 2):** `ResponseFormatter` passes the structured tool output to `LLMGatewayClient` (`Gemini -> OpenRouter -> Ollama`) to generate a natural-language answer, recording `llm_generation_status`.
6. **Provenance Assembly:** `CUCMAssistantAgent` builds `CUCMExecutionEvidence` (`target`, `retrieval`, `llm`, and secret-redacted `raw_response`) and returns `ChatMessage`.

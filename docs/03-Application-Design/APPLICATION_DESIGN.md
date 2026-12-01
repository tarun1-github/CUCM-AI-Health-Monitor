# Application Design

CUCM AI Health Monitor is designed around two decoupled workflows served by a single FastAPI application (`backend/main.py`):

1. **Snapshot-Driven Health Monitoring:** Asynchronous collection of 9 health sections, deterministic weighted scoring (`HealthAnalyzer`), issue detection (`IssueDetector`), consolidated JSON persistence (`SnapshotStore`), and multi-format reporting (`ReportGenerator`).
2. **Real-Time AI Operational Assistant:** Interactive chat interface (`CUCMAssistantAgent`) with `auto`/`general`/`cucm` modes, dynamic server targeting (`DeviceManager`), 16 read-only tools (`AXLToolRegistry`), hierarchical LLM gateway (`LLMGatewayClient`), and two-stage execution provenance (`CUCMExecutionEvidence`).

## Design Tenets

- **Stateless HTTP API + Persistent Local Artifacts:** No external SQL database is required for the monitor itself; device profiles, encrypted credentials, raw snapshots, and exported reports are stored cleanly under `data/` and `reports/`.
- **Single-Responsibility Modules:** Collectors only parse CLI/AXL outputs; analyzers only evaluate thresholds and scores; routes only handle HTTP validation and dependency injection.
- **Deterministic Fallback:** Core health scoring and AI assistant tool formatting work even when `LLM_PROVIDER=none` or all external LLM APIs are unreachable.

# Backend Design

The Python 3.11+ FastAPI backend (`backend/`) is organized into focused packages:

- **`backend/api/`:**
  - `dependencies.py`: Singleton providers for `SnapshotStore`, `TaskManager`, and `HealthAnalyzer`.
  - `routes/health.py`: Health check triggers (`/run`, `/full`), task polling/cancellation, section views, and `/summarize`.
  - `routes/devices.py`: Multi-server CRUD, default/enable/disable toggles, and per-protocol connectivity tests.
  - `routes/reports.py`: Report generation (`/export/{fmt}`) and file download (`/download/{filename}`).
  - `routes/assistant.py`: Chat endpoint, tool listing/execution, LLM status/test/configuration, and session history.
- **`backend/collectors/`:**
  - `system_health.py`, `cpu_memory.py`, `disk_health.py`, `service_health.py`, `network_health.py`, and orchestrator `cucm_health.py`.
- **`backend/analyzers/`:**
  - `threshold_engine.py`: Classifies CPU, Memory, Disk, Load Average, and Services (`HEALTHY`, `WARNING`, `CRITICAL`, `UNKNOWN`).
  - `issue_detector.py`: Generates prioritized findings and remediation guidance.
  - `health_analyzer.py`: Computes weighted score (`cpu: 0.20, memory: 0.20, disk: 0.20, services: 0.25, network: 0.15`), section completion (`9/9`), and data coverage %.
- **`backend/reports/`:**
  - `report_generator.py` delegating to `html_report.py`, `pdf_report.py` (ReportLab), `csv_report.py`, and `json_report.py`.

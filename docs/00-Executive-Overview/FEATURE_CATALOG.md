# Feature Catalog

## 1. Remote CUCM Health Monitoring

- **9-Section Health Pipeline:** Connectivity, System, CPU, Memory, Disk, Services, Network, Cluster, and AI Summary.
- **Background Full Health Task:** Asynchronous execution via `POST /api/health/full` with polling (`GET /api/health/tasks/{task_id}`) and cancellation (`POST /api/health/tasks/{task_id}/cancel`).
- **Consolidated Snapshot Store:** Preserves untouched sections across partial runs and re-analyzes legacy snapshots automatically.
- **Configurable Thresholds & Weights:** Defined in `config/settings.yaml` for CPU, Memory, Disk, Load Average, and Critical/Important/Optional CUCM services.

## 2. Dynamic Multi-Server Device Management

- **Server Registry (`backend/devices/`):** Add, edit, enable/disable, delete, and set default CUCM Publisher/Subscriber nodes via `/api/devices`.
- **Encrypted Credential Vault:** Per-server AXL and CLI passwords stored in `data/devices/credentials.enc` using `cryptography.fernet.Fernet` (`.fernet.key`), or referenced via `env:axl` / `env:cli`.
- **SSRF Protection:** Blocks loopback (`127.0.0.1`, `localhost`, `::1`), link-local, multicast, and unspecified addresses.
- **Per-Protocol Connectivity Tests:** Dedicated endpoints to test SSH (`/test-ssh`), AXL (`/test-axl`), RISPort70 (`/test-risport`), and PerfMon (`/test-perfmon`).

## 3. Hybrid CUCM AI Assistant

- **Three Operating Modes:**
  - `auto` (Default): Routes general questions to LLM, CUCM questions to live tools + LLM, and hybrid questions to both.
  - `general`: Pure general-purpose GenAI assistant (programming, networking, Cisco concepts, etc.).
  - `cucm`: Strict CUCM operational mode using the 16 registered read-only tools.
- **16 Registered CUCM Tools:** Spanning AXL SOAP, AXL SQL (`SELECT`-only), RISPort70 (`selectCmDevice`), PerfMon (`perfmonCollectCounterData`), and Netmiko/Paramiko SSH.
- **Hierarchical LLM Gateway:** `Gemini (gemini-3.1-flash-lite) -> OpenRouter (free model list) -> Remote Ollama (http://10.106.44.12:11434)` with automatic failover and key redaction.
- **Two-Stage Execution Provenance:** Independent `cucm_retrieval_status` and `llm_generation_status`, collapsible `"View CUCM Execution Evidence"` and `"View Raw CUCM Response"` panels, and reliable HTTP/HTTPS clipboard copy (`copyAssistantResponse`).

## 4. Reporting & Deployment

- **Export Formats:** HTML (`html_report.py`), PDF (`pdf_report.py` via ReportLab), CSV (`csv_report.py`), and JSON (`json_report.py`).
- **Permanent Windows Serviceability:** `scripts/install_scheduled_task.ps1` registers the `CUCM-AI-HealthMonitor` Windows Scheduled Task running `scripts/run.ps1` at startup.

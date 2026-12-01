# Application Architecture

The application is structured as a single FastAPI ASGI service (`backend/main.py`) that serves both the static frontend assets (`/assets`, `/`) and four modular REST API routers under `/api/`.

## Layered Backend Structure

| Layer | Directory | Responsibility |
|---|---|---|
| **Presentation / Web** | `frontend/` | Glassmorphism dashboard (`index.html`, `dashboard.css`, `dashboard.js`) and floating AI Assistant widget. |
| **API / Transport** | `backend/api/` | FastAPI routers (`health.py`, `devices.py`, `reports.py`, `assistant.py`) and shared dependencies (`dependencies.py`). |
| **AI & Orchestration** | `backend/agents/`, `backend/ai/` | `CUCMAssistantAgent`, `IntentRouter`, `ResponseFormatter`, `ConversationManager`, `LLMGatewayClient`, `LLMProviderManager`. |
| **Tooling Layer** | `backend/tools/` | 16 registered read-only tools wrapping AXL, SQL, RISPort70, PerfMon, and SSH. |
| **Collector & Analyzer** | `backend/collectors/`, `backend/analyzers/` | Modular health collectors (`system`, `cpu_memory`, `disk`, `service`, `network`, `cucm_health`) and scoring/issue engines. |
| **Integration & Connectivity** | `backend/connectivity/`, `backend/integrations/` | `CUCMAXLClient`, `CUCMNetmikoClient`, `CUCMSSHClient`, `RisPort70Client`, `CUCMPerfMonClient`, `AXLSoapExecutor`, `ApprovedSQLExecutor`. |
| **Device & Security** | `backend/devices/`, `backend/utils/` | `DeviceManager`, `CredentialManager` (Fernet), `CUCMServerProfile` (SSRF check), `validators.py`, `config_loader.py`, `logger.py`. |
| **Reporting** | `backend/reports/` | `ReportGenerator` coordinating HTML, PDF (ReportLab), CSV, and JSON exports. |

## Startup & Lifecycle

1. `scripts/run.ps1` reads `APP_HOST`, `APP_PORT`, and `DASHBOARD_PUBLIC_URL` from `.env` (defaulting to `0.0.0.0:8020`).
2. Uvicorn starts `backend.main:app`.
3. `FastAPI` mounts `/assets` from `frontend/assets`, registers the four routers, and exposes `/api/ping` and `/`.
4. `DeviceManager` initializes `data/devices/servers.json` (seeding the default server from `.env` if empty) and `CredentialManager` manages `data/devices/.fernet.key` and `credentials.enc`.
5. `get_axl_tool_registry()` lazily registers all 16 read-only tools on first assistant or tool API access.

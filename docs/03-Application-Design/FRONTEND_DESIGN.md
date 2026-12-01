# Frontend Design

The frontend (`frontend/`) is a zero-build glassmorphism single-page dashboard served directly by FastAPI:

- **`frontend/index.html`:** Semantic layout containing top KPI cards (Overall Health Score, Health Check Completion, CPU, Memory, Disk, Services, Network, Cluster), server selector, export controls, Device Manager modal, and floating CUCM AI Assistant widget.
- **`frontend/assets/css/dashboard.css`:** Dark glassmorphism theme, status badges (`badge-healthy`, `badge-warning`, `badge-critical`, `badge-unknown`), responsive grids, and collapsible `<details>` evidence styles.
- **`frontend/assets/js/dashboard.js`:**
  - **Health Polling:** Triggers `POST /api/health/full` and polls `GET /api/health/tasks/{task_id}` until completion, updating all KPI cards and tables.
  - **Device Management:** Opens server management modal, saves encrypted credentials, and triggers per-protocol tests (`test-ssh`, `test-axl`, `test-risport`, `test-perfmon`).
  - **Floating AI Assistant:** Supports `AUTO`, `GENERAL AI`, and `CUCM` mode buttons, server selector, LLM settings panel, two independent badges (`cucmStatusBadge` and `aiStatusBadge`), collapsible `"View CUCM Execution Evidence"` and `"View Raw CUCM Response"` panels, and HTTP-safe `copyAssistantResponse()` with `isSecureContext` check and `textarea`/`execCommand('copy')` fallback.

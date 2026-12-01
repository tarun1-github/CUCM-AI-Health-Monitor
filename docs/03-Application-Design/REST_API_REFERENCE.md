# REST API Reference

Interactive OpenAPI documentation is available at `/docs` (Swagger UI) and `/redoc`.

## Core & Health (`/api/health/*`)

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/ping` | Liveness check (`status`, `app`, `env`). |
| `GET` | `/api/health/commands` | List approved read-only CLI commands. |
| `GET` | `/api/health/config-summary` | Non-secret configuration & thresholds summary. |
| `POST` | `/api/health/run` | Run synchronous health check. |
| `POST` | `/api/health/full` | Start background 9-section full health task. |
| `GET` | `/api/health/tasks/{task_id}` | Poll background task progress and results. |
| `POST` | `/api/health/tasks/{task_id}/cancel` | Cancel running health task. |
| `POST` | `/api/health/summarize` | Generate AI summary for latest/current snapshot. |
| `GET` | `/api/health/latest` | Retrieve latest consolidated health snapshot. |
| `GET` | `/api/health/system`, `/services`, `/network`, `/cluster`, `/history` | Section-specific metrics and snapshot history. |

## Devices (`/api/devices/*`)

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/devices` | List registered CUCM server profiles (secret-free). |
| `POST` | `/api/devices` | Register new CUCM server with encrypted credentials. |
| `PUT` | `/api/devices/{server_id}` | Update server profile or credentials. |
| `DELETE` | `/api/devices/{server_id}` | Delete server profile and vault secrets. |
| `POST` | `/api/devices/{server_id}/default` | Set server as default target. |
| `POST` | `/api/devices/{server_id}/enable` / `disable` | Toggle server availability. |
| `POST` | `/api/devices/{server_id}/test-ssh` / `test-axl` / `test-risport` / `test-perfmon` | Test individual protocol connectivity. |
| `POST` | `/api/devices/test-connectivity` | Ad-hoc connectivity test. |

## Reports (`/api/reports/*`)

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/reports/export/{fmt}` | Export report (`html`, `pdf`, `csv`, `json`). |
| `GET` | `/api/reports/download/{filename}` | Download generated report artifact. |

## AI Assistant (`/api/assistant/*`)

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/assistant/chat` | Send chat message (`message`, `mode`, `session_id`, `server_id`). |
| `GET` | `/api/assistant/status` | Active LLM gateway, failover status, and provider health. |
| `POST` | `/api/assistant/test-connection`, `/test-inference`, `/test-provider` | Verify LLM provider connectivity and inference. |
| `POST` | `/api/assistant/configure`, `/refresh` | Update/reload runtime LLM provider settings. |
| `GET` | `/api/assistant/tools` | List all 16 registered read-only CUCM tools. |
| `POST` | `/api/assistant/tools/execute` | Directly execute a registered tool with parameters. |
| `GET` / `DELETE` | `/api/assistant/history` | Retrieve or clear session chat history. |
| `POST` | `/api/assistant/new-chat` | Start a fresh chat session. |

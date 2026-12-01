# Monitoring and Logging

## Application Logs (`logs/`)

All logs are managed by `backend/utils/logger.py`:

- `logs/app.log`: General FastAPI startup, routing, and task lifecycle events.
- `logs/axl.log`: AXL SOAP, AXL SQL, and RISPort70 execution logs.
- `logs/ssh.log`: Netmiko and Paramiko connection/session logs.
- `logs/collector.log`: Health collector execution and parsing logs.
- `logs/ai.log`: LLM Gateway provider attempts, failovers, and latencies.
- `logs/commands.log`: Read-only CLI command executions.
- `logs/errors.log`: Unhandled exceptions and protocol failures.

## Health & AI Status Endpoints

- `GET /api/ping`: Basic HTTP liveness.
- `GET /api/assistant/status`: Live LLM provider health, active model, and last connection/inference test results.

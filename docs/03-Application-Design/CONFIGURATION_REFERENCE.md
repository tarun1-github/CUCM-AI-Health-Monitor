# Configuration Reference

Configuration is loaded from `.env` (via `pydantic-settings` in `backend/utils/config_loader.py`) and YAML files under `config/`.

## Environment Variables (`.env.example`)

| Group | Variables | Defaults / Notes |
|---|---|---|
| **Application** | `APP_ENV`, `LOG_LEVEL`, `APP_HOST`, `APP_PORT`, `DASHBOARD_PUBLIC_URL` | `0.0.0.0:8020`, `http://10.106.44.24:8020` |
| **CUCM AXL** | `CUCM_HOST`, `CUCM_PORT`, `CUCM_USERNAME`, `CUCM_PASSWORD`, `CUCM_VERIFY_SSL`, `CUCM_AXL_VERSION` | `10.197.206.141`, `8443`, `15.0`, `false` |
| **CUCM SSH** | `CUCM_CLI_USERNAME`, `CUCM_CLI_PASSWORD`, `CUCM_SSH_PORT`, `CUCM_SSH_TIMEOUT`, `CUCM_COMMAND_TIMEOUT`, `CUCM_PROMPT_TIMEOUT`, `CUCM_SSH_KNOWN_HOSTS`, `CUCM_SSH_HOST_KEY_FINGERPRINT`, `CUCM_SSH_STRICT_HOST_KEY` | Port `22`, timeouts `30/60/15`, strict host key `true` |
| **AI / LLM** | `LLM_PROVIDER`, `LLM_MODEL`, `LLM_TIMEOUT`, `LLM_MAX_RETRIES`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `OPENROUTER_API_KEY`, `OPENROUTER_MODELS`, `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `OPENAI_API_KEY`, `OPENAI_MODEL` | `gateway`, `gemini-3.1-flash-lite`, Ollama `http://10.106.44.12:11434` (`llama3.2:3b`) |

## YAML Configuration (`config/settings.yaml` & `config/commands.yaml`)

- **`thresholds`:** `cpu_utilization` (`80/90`), `memory_utilization` (`85/95`), `disk_utilization` (`80/90`), `load_average_1m` (`4.0/8.0`).
- **`scoring_weights`:** `cpu: 0.20`, `memory: 0.20`, `disk: 0.20`, `services: 0.25`, `network: 0.15`.
- **`critical_services`, `important_services`, `optional_services`:** Categorized CUCM service lists for weighted service health evaluation.
- **`connectivity`:** `prefer_transport: "netmiko"`, `fallback_transport: "paramiko"`, `axl_timeout_seconds: 30`, `max_command_retries: 1`.
- **`reporting`:** `output_dir: "reports"`, `raw_data_dir: "data/raw"`, `processed_data_dir: "data/processed"`, `max_history_entries: 50`.

# Configuration Guide

1. **Environment Secrets (`.env`):**
   - Set `CUCM_HOST`, `CUCM_USERNAME`, `CUCM_PASSWORD`, `CUCM_CLI_USERNAME`, `CUCM_CLI_PASSWORD`.
   - Set `LLM_PROVIDER=gateway`, `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, and `OLLAMA_BASE_URL=http://10.106.44.12:11434`.
2. **Thresholds & Scoring (`config/settings.yaml`):**
   - Adjust `thresholds` (`cpu_utilization`, `memory_utilization`, `disk_utilization`, `load_average_1m`).
   - Adjust `scoring_weights` (must sum to `1.0`: `0.20 + 0.20 + 0.20 + 0.25 + 0.15`).
   - Customize `critical_services`, `important_services`, and `optional_services`.
3. **CLI Allowlist (`config/commands.yaml`):**
   - Enable or disable read-only CUCM CLI commands.
4. **Multi-Server Profiles (UI Device Manager or `/api/devices`):**
   - Add additional CUCM Publisher/Subscriber nodes; passwords are encrypted in `data/devices/credentials.enc`.

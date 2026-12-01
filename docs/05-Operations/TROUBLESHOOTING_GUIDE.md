# Troubleshooting Guide

| Symptom | Likely Cause | Resolution |
|---|---|---|
| `httpx` or CUCM requests time out | Corporate HTTP proxy intercepting LAN IP (`10.197.206.141` or `10.106.44.24`) | App clients use `trust_env=False`; ensure external test scripts also set `trust_env=False`. |
| Copy button doesn't copy on `http://10.106.44.24:8020` | `navigator.clipboard` is undefined in non-HTTPS contexts | Hard-refresh browser (`Ctrl+F5`) to load `dashboard.js` with `copyAssistantResponse()` `execCommand('copy')` fallback. |
| PerfMon CPU falls back to SSH | CUCM `PerfmonService2` returned un-sampled zero-delta counters | Expected behavior; verify `source` shows `SSH (Netmiko)` fallback. |
| RISPort70 returns `0` devices | Either no phones registered since RIS restart, or `node_name` filter mismatch | Cross-check with AXL `listPhone`; verify `registration_tools.py` ignores IP `node_name` post-filtering. |
| `AUTHENTICATION_FAILED` on AXL/RISPort70 | Wrong AXL password or missing Standard AXL API Access role | Test via `POST /api/devices/{server_id}/test-axl` and update credentials in Device Manager. |
| LLM shows `PYTHON FALLBACK` | Gemini quota/network error and OpenRouter/Ollama unreachable | Check `GET /api/assistant/status` and `logs/ai.log`. |

# Authentication and Credentials

## Outbound Authentication to CUCM

- **AXL / RISPort70 / PerfMon2 (`8443/HTTPS`):** HTTP Basic Authentication using per-server `axl_username` and `axl_credential_ref` (decrypted at runtime by `CredentialManager`). Requires a CUCM Application/End User with `Standard AXL API Access` and `Standard RealtimeAndTraceCollection` roles.
- **SSH CLI (`22/SSH`):** Username/password authentication using `cli_username` and `cli_credential_ref` against the CUCM OS Administration `admin:` CLI.

## Outbound Authentication to LLM Providers

- **Google Gemini:** `GEMINI_API_KEY`
- **OpenRouter:** `OPENROUTER_API_KEY` (Bearer token)
- **Remote Ollama (`10.106.44.12:11434`):** Unauthenticated internal LAN HTTP endpoint
- **OpenAI (Optional):** `OPENAI_API_KEY` (Bearer token)

## Dashboard Access

- Currently served over internal LAN HTTP (`0.0.0.0:8020` / `http://10.106.44.24:8020`) without built-in web user login; network-level ACLs or a reverse proxy should restrict access to authorized VoiceOps engineers.

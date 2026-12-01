# Secrets Management

## Storage Mechanisms

1. **`.env` (Git-ignored):** Stores `CUCM_PASSWORD`, `CUCM_CLI_PASSWORD`, `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, and `OPENAI_API_KEY` via `pydantic-settings` `SecretStr`.
2. **Fernet Vault (`data/devices/` — Git-ignored):**
   - `data/devices/.fernet.key`: Auto-generated 32-byte URL-safe base64 Fernet key.
   - `data/devices/credentials.enc`: Encrypted JSON map of `credential_ref -> password`.
   - `data/devices/servers.json`: Stores only non-secret `CUCMServerProfile` metadata and `axl_credential_ref` / `cli_credential_ref` pointers (never plaintext passwords).

## Git Hygiene

`.gitignore` explicitly excludes `.env`, `*.pem`, `*.key`, `known_hosts_local`, `data/devices/`, `data/raw/*.json`, `data/processed/*.json`, and `data/snapshots/`.

# SSH & Netmiko Integration

Remote CUCM OS Administration CLI access is implemented in `backend/connectivity/netmiko_client.py` (primary) and `backend/connectivity/ssh_client.py` (Paramiko fallback).

## Netmiko CUCM Handling

- **Custom Device Class:** Cisco CUCM's OS Admin CLI presents an `admin:` prompt and does not use Cisco IOS `enable` or `configure terminal` modes. `CUCMNetmikoClient` overrides IOS config-mode handling and detects the `admin:` prompt cleanly.
- **Timeouts (`.env`):** `CUCM_SSH_TIMEOUT=30`, `CUCM_COMMAND_TIMEOUT=60`, `CUCM_PROMPT_TIMEOUT=15`.
- **Host Key Policy:** Configurable via `CUCM_SSH_STRICT_HOST_KEY`, `CUCM_SSH_KNOWN_HOSTS`, and `CUCM_SSH_HOST_KEY_FINGERPRINT` (per-server override available on `CUCMServerProfile.strict_host_key`).

## Read-Only Command Allowlist

Every command executed over SSH is validated by `validate_readonly_command()` (`backend/utils/validators.py`) against `config/commands.yaml` and `_FORBIDDEN_PATTERNS` (blocking `set`, `restart`, `reboot`, `shutdown`, `delete`, `unset`, `stop`, `start`, `update`, `insert`, `drop`, `alter`, `create`, `utils system restart`, `utils service start/stop/restart`, etc.).

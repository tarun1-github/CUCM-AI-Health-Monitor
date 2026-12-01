# Security Architecture

CUCM AI Health Monitor applies defense-in-depth across input validation, transport security, credential storage, and read-only enforcement.

## Security Controls

1. **Read-Only Policy Enforcement (`backend/utils/validators.py`):**
   - `validate_readonly_command()` restricts SSH commands to `config/commands.yaml` and blocks mutating keywords (`set`, `restart`, `reboot`, `shutdown`, `delete`, `start`, `stop`, `insert`, `update`, `drop`, `alter`).
   - `validate_readonly_sql()` restricts AXL SQL to `SELECT` statements.
   - `AXLSoapExecutor.READ_ONLY_OPERATIONS` allowlists 11 read-only AXL SOAP operations.
   - `AXLToolRegistry.register()` rejects any tool with `read_only=False`.
2. **SSRF Protection (`backend/devices/device_profile.py`):**
   - `validate_cucm_host()` blocks loopback (`127.0.0.1`, `localhost`, `::1`), link-local, multicast, and unspecified IP addresses.
3. **Encrypted Credential Vault (`backend/devices/credential_manager.py`):**
   - Fernet symmetric encryption (`cryptography.fernet.Fernet`) for per-server AXL and CLI passwords.
4. **Output & Log Redaction:**
   - `CUCMExecutionEvidence.raw_response` strips `password`, `authorization`, `api_key`, and `secret` keys; `LLMGatewayClient._sanitize()` masks API keys in error strings.

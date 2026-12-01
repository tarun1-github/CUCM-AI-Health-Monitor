# Security Risk Assessment

| Risk | Severity | Existing Mitigation | Recommended Hardening |
|---|---|---|---|
| **Plain HTTP Dashboard (`:8020`)** | Medium | LAN-only deployment; HTTP-safe clipboard fallback | Place behind HTTPS reverse proxy (Nginx/IIS/Traefik) with TLS 1.2+ |
| **No Dashboard User Auth** | Medium | Read-only operations only | Add SSO/reverse-proxy auth or RBAC if exposed beyond trusted ops VLAN |
| **Self-Signed CUCM Certs (`verify_ssl=false`)** | Low–Medium | Configurable per server profile | Import CUCM Tomcat CA cert and set `verify_ssl=true` in production |
| **SQL Injection in AXL SQL** | Low | `ApprovedSQLExecutor` static templates + `sanitize_sql_param()` + `validate_readonly_sql()` | Keep ad-hoc SQL disabled in production |
| **Mutating CLI Execution** | Low | `validate_readonly_command()` + `config/commands.yaml` allowlist | Use a dedicated read-only CUCM CLI user account |
| **Credential Exposure in Logs/API** | Low | Fernet vault + `SecretStr` + key redaction in `cucm_agent.py` and `gateway.py` | Restrict OS filesystem ACLs on `.env` and `data/devices/` |

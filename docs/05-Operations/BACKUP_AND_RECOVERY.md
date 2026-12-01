# Backup and Recovery

## Critical Files to Back Up

| Artifact | Path | Purpose |
|---|---|---|
| **Environment Config** | `.env` | App ports, default CUCM & LLM API keys |
| **YAML Config** | `config/settings.yaml`, `config/commands.yaml` | Thresholds, weights, service tiers, CLI allowlist |
| **Device Profiles** | `data/devices/servers.json` | Registered CUCM servers |
| **Credential Vault & Key** | `data/devices/credentials.enc`, `data/devices/.fernet.key` | Encrypted per-server passwords (**must be backed up together**) |
| **Snapshots & Reports** | `data/raw/`, `data/processed/`, `reports/` | Historical telemetry and exported reports |

## Recovery Procedure

1. Restore the repository, `.env`, `config/`, and `data/devices/` (including `.fernet.key` and `credentials.enc`).
2. Recreate `.venv` using `scripts/setup.ps1` if moving hosts.
3. Start the server via `scripts/run.ps1` or `CUCM-AI-HealthMonitor` Scheduled Task.

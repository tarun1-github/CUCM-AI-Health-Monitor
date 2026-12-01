# Disaster Recovery

Because CUCM AI Health Monitor is a **read-only monitoring and diagnostic control plane**, an outage of the monitoring host does **not** impact CUCM call processing or cluster availability.

## Recovery Objectives & Rebuild Steps

- **RTO (Rebuild on fresh Windows host):** ~10–15 minutes.
- **Steps:**
  1. Clone `https://github.com/tarun1-github/CUCM-AI-HealthMonitor.git`.
  2. Run `scripts/setup.ps1` to provision `.venv`.
  3. Restore `.env` and `data/devices/` (or re-register CUCM servers via `/api/devices`).
  4. Run `scripts/install_scheduled_task.ps1` as Administrator.
  5. Validate with `pytest` (`scripts/test.ps1`) and `/api/ping`.

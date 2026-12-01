# Operations Runbook

## Daily / Routine Operations

1. **Dashboard Health Check:** Open `http://10.106.44.24:8020`, select target CUCM server, and click **Run Full Health Check** (`POST /api/health/full`).
2. **Verify Coverage & Score:** Confirm `9 / 9 sections` completion and review any `WARNING` or `CRITICAL` services/metrics.
3. **Export Reports:** Generate PDF/HTML/CSV/JSON reports via the Export buttons (`POST /api/reports/export/{fmt}`).
4. **AI Assistant Queries:** Use `AUTO` or `CUCM` mode for live CPU, service, SIP trunk, and RISPort70 phone registration checks.
5. **Service Restart (Windows):**
   ```powershell
   Stop-ScheduledTask -TaskName "CUCM-AI-HealthMonitor"
   Start-ScheduledTask -TaskName "CUCM-AI-HealthMonitor"
   ```

# Deployment Guide

## Production / Permanent Windows Deployment

Use `scripts/install_scheduled_task.ps1` in an **elevated (Administrator) PowerShell** window to register a permanent Windows Scheduled Task:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\install_scheduled_task.ps1
```

### Task Configuration

- **Task Name:** `CUCM-AI-HealthMonitor`
- **Trigger:** `AtStartup`
- **Action:** `powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File "E:\VoiceOpsAI\CUCM-AI-HealthMonitor\scripts\run.ps1"`
- **Execution Time Limit:** Unlimited (`TimeSpan.Zero`)
- **Restart Policy:** Up to `5` restarts on failure, `1` minute interval
- **Multiple Instances:** `IgnoreNew`
- **Listening Socket:** `0.0.0.0:8020` (Public LAN URL: `http://10.106.44.24:8020`)

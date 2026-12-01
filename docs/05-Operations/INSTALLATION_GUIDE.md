# Installation Guide

## Prerequisites

- **OS:** Windows Server / Windows 10/11 (or Linux with Python 3.11+).
- **Python:** Python `3.11` or newer (tested on Python `3.13.15`).
- **Network:** Reachability to CUCM nodes (`8443/TCP`, `22/TCP`) and optional LLM endpoints.

## Setup Steps

1. Clone the repository into `E:\VoiceOpsAI\CUCM-AI-HealthMonitor`.
2. Create and activate the virtual environment:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1
   ```
   Or manually:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\pip.exe install -r requirements.txt
   ```
3. Copy `.env.example` to `.env` and populate local CUCM and LLM credentials.
4. Start the server:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\run.ps1
   ```
5. Verify liveness at `http://10.106.44.24:8020/api/ping`.

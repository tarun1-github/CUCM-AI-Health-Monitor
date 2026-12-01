# Project Overview

**CUCM AI Health Monitor** (`cucm-ai-health-monitor` v1.0.0) is an enterprise-grade, AI-powered Cisco Unified Communications Manager (CUCM) remote health monitoring, real-time diagnostics, and operational assistant platform built with Python, FastAPI, and a glassmorphism web dashboard.

## Purpose

Network and Voice Operations engineers managing Cisco CUCM clusters (such as CUCM `15.0.1.12900-234`) often switch between multiple interfaces—CUCM OS Administration CLI, Real-Time Monitoring Tool (RTMT), Serviceability pages, and AXL SQL queries—to assess cluster health and troubleshoot incidents. CUCM AI Health Monitor unifies these workflows into a single read-only control plane with:

- **Automated 9-Section Health Monitoring:** Connectivity, System, CPU, Memory, Disk, Services, Network, Cluster, and AI Summary.
- **Weighted Health Scoring & Coverage Engine:** Deterministic `0–100` scoring across CPU (`20%`), Memory (`20%`), Disk (`20%`), Services (`25%`), and Network (`15%`), plus explicit data coverage and completion tracking.
- **Hybrid General-Purpose + Live CUCM AI Assistant:** Supports `AUTO`, `GENERAL AI`, and `CUCM` operating modes with a floating chat widget, backed by a hierarchical multi-LLM gateway (`Gemini -> OpenRouter -> Remote Ollama`) and 16 registered read-only CUCM tools.
- **Dynamic Multi-Server Management:** Register, enable/disable, set default, and test multiple CUCM Publisher/Subscriber nodes with Fernet-encrypted credential storage and SSRF protection.
- **Verifiable Execution Provenance:** Separates `CUCM Data Retrieval` status from `LLM Response Generation` status, attaching `CUCMExecutionEvidence` and secret-redacted `raw_response` payloads to every CUCM query.
- **Multi-Format Reporting:** Export diagnostic snapshots to **HTML**, **PDF** (ReportLab), **JSON**, and **CSV**.

## Target Audience

| Audience | Primary Use Cases |
|---|---|
| **Voice / UC Operations Engineers** | Daily health checks, live CPU/service/registration checks, and natural-language troubleshooting. |
| **CUCM Administrators** | Multi-node cluster inventory, AXL SQL/SOAP inspection, and RISPort70 phone registration verification. |
| **SRE / NOC Teams** | Threshold alerting, historical snapshot trends, and automated HTML/PDF executive reporting. |
| **Security & Architecture Reviewers** | Read-only policy enforcement, Fernet credential vaulting, and SSRF/SQL/CLI guardrails. |

## Runtime Entrypoint

- **Server:** Uvicorn ASGI serving `backend.main:app` on `0.0.0.0:8020` (LAN dashboard: `http://10.106.44.24:8020`).
- **API Docs:** OpenAPI/Swagger UI at `/docs` and ReDoc at `/redoc`.

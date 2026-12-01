# Architecture Decisions

| ID | Decision | Rationale | Trade-offs |
|---|---|---|---|
| **ADR-001** | **FastAPI + Vanilla JS Dashboard** | Zero-build frontend deployment (`index.html`, `dashboard.css`, `dashboard.js`) served directly by FastAPI `FileResponse`/`StaticFiles`. | No frontend bundler/framework overhead; DOM updates are managed directly in `dashboard.js`. |
| **ADR-002** | **Strict Read-Only Enforcement** | Production CUCM clusters cannot risk accidental CLI `restart`/`set` or SQL `UPDATE`/`DELETE`. Enforced at validator, SQL template, and tool-registry layers. | Cannot perform remediation actions from the dashboard; strictly diagnostic. |
| **ADR-003** | **Hierarchical LLM Gateway** | Ensures high availability by failing over from `Gemini` -> `OpenRouter` -> `Remote Ollama` (`10.106.44.12:11434`) without crashing on rate limits or quota errors. | Adds latency if primary provider times out before secondary succeeds. |
| **ADR-004** | **Two-Stage Execution Provenance** | Separates `cucm_retrieval_status` from `llm_generation_status` and attaches `raw_response` so engineers can verify live CUCM data independently of LLM phrasing. | Slightly larger JSON payload per chat message. |
| **ADR-005** | **Fernet-Encrypted Local Credential Vault** | Per-server passwords are encrypted at rest in `data/devices/credentials.enc` using `data/devices/.fernet.key`, keeping `servers.json` secret-free. | Requires backing up `.fernet.key` alongside `credentials.enc`. |
| **ADR-006** | **PerfMon with Netmiko SSH Fallback for Live CPU** | CUCM PerfMon `perfmonCollectCounterData` can return un-sampled zero-delta counters on single-shot calls; falling back to SSH `show status` / `utils` ensures accurate live CPU readings. | SSH fallback adds ~15–25s latency compared to sub-second PerfMon calls. |
| **ADR-007** | **HTTP-Safe Clipboard Fallback (`copyAssistantResponse`)** | LAN deployments (`http://10.106.44.24:8020`) are non-secure contexts where `navigator.clipboard` is undefined; explicit `isSecureContext` check + `textarea`/`execCommand('copy')` fallback guarantees copy functionality. | Uses legacy `execCommand('copy')` when served over plain HTTP. |

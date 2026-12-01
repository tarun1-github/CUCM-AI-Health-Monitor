# Test Coverage

Current automated suite: **`88 passed`** across 17 test modules in `tests/`:

| Test File | Scope |
|---|---|
| `test_ai.py` | Deterministic fallback summaries & LLM JSON parsing |
| `test_analyzer.py` | Warning/critical threshold classification & unknown metrics |
| `test_axl.py` | AXL `getCCMVersion`, 401 auth failure, SOAP Fault, non-SELECT SQL block |
| `test_collectors.py` | System, CPU/Memory, Disk, Network, Service parsers & CUCM 15 formats |
| `test_copy_button.py` | HTTP-safe clipboard copy & `execCommand` fallback |
| `test_gateway_and_remote_ollama.py` | `Gemini -> OpenRouter -> Ollama` failover & model iteration |
| `test_netmiko.py` | CUCM `admin:` prompt detection, allowlist, host key params |
| `test_phase3_axl_and_assistant.py` | Toolkit loader, SQL sanitization, RISPort70, assistant routes |
| `test_phase3_consolidated_and_tasks.py` | Consolidated `SnapshotStore`, timeouts, background task API |
| `test_phase4_llm_and_floating_ui.py` | Provider manager diagnostics & floating chat UI |
| `test_phase5_hybrid_assistant.py` | `AUTO`/`GENERAL`/`CUCM` modes, hybrid routing, clarification |
| `test_phase6_multi_server_and_live_cpu.py` | SSRF validation, Fernet credentials, PerfMon + SSH CPU fallback, `/api/devices` |
| `test_phase6b_verified_evidence.py` | Two-stage CUCM/LLM provenance, zero-record vs. failure, UI badges |
| `test_phase6c_axl_risport_validation.py` | 18 tests for AXL, RISPort70 `StateInfo`/filters/XML, cross-validation, timeouts |
| `test_reports.py` | HTML, PDF, CSV, and JSON report generation |
| `test_score_coverage_completion_fix.py` | 9/9 section completion, weighted score, legacy snapshot re-analysis |
| `test_ssh.py` | Production SSL/host-key enforcement & Paramiko read-only validator |

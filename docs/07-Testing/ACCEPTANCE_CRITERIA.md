# Acceptance Criteria

A release or change is accepted when all of the following criteria hold:

1. **Full Unit Suite Passes:** `pytest -v` completes with zero failures (`88 passed`).
2. **Read-Only Policy Intact:** No mutating CLI commands or non-`SELECT` SQL queries are permitted; `AXLToolRegistry` enforces `read_only=True`.
3. **No Secret Leakage:** `.env` and `data/devices/` remain excluded by `.gitignore`; API responses and `CUCMExecutionEvidence.raw_response` contain no passwords or API keys.
4. **Two-Stage Provenance Verified:** CUCM queries populate `cucm_retrieval_status`, `llm_generation_status`, and `evidence` accurately—never masking `401`/SOAP Fault/timeout as `0` records.
5. **Health Scoring Accurate:** Completed 9-section runs reflect actual collected metrics, weighted score (`0–100`), and `9/9` section completion without hardcoded overrides.

# AI Guardrails and Limitations

## Implemented Guardrails

- **No Autonomous Write Actions:** `AXLToolRegistry` rejects any tool with `read_only=False`; `ApprovedSQLExecutor` allows only pre-registered `SELECT` templates; `validate_readonly_command()` blocks mutating CLI verbs.
- **Independent Provenance Verification:** Even when an LLM generates the natural-language answer, `CUCMExecutionEvidence` records `cucm_retrieval_status`, `query_outcome`, `records_returned`, `endpoint`, and `raw_response` so operators can verify the raw source truth.
- **Secret Redaction:** API keys and passwords are stripped from `raw_response` and sanitized in `LLMGatewayClient` error logs.
- **No Fabricated Live Data:** When CUCM returns `0` records (`SUCCESS_WITH_ZERO_RECORDS`), the agent reports `0`; when CUCM fails (`AUTHENTICATION_FAILED`, `CONNECTION_FAILED`, `QUERY_FAILED`), the error is surfaced explicitly rather than converted to zero records.

## Known Limitations

- **Single-Shot PerfMon Counters:** CUCM `PerfmonService2` may return zero-delta CPU counters on single-shot queries, triggering a ~15–25s Netmiko SSH fallback.
- **In-Memory Conversation History:** `ConversationManager` stores chat sessions in memory; restarting the Uvicorn process clears active chat history.
- **RISDB Window:** RISPort70 `selectCmDevice` only reports devices present in CUCM's real-time RIS database since the last RIS subsystem start (never-registered phones appear in AXL `listPhone`, not RISPort70).

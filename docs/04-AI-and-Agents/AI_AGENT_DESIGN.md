# AI Agent Design

`CUCMAssistantAgent` (`backend/agents/cucm_agent.py`) implements a hybrid General-Purpose + Cisco CUCM operational assistant.

## Operating Modes

| Mode | Behavior |
|---|---|
| `auto` (Default) | Routes general IT/networking/coding questions directly to the LLM (`GENERAL_AI`), CUCM operational queries to live CUCM tools + LLM (`LLM_GENERATED`), and hybrid questions to both (`HYBRID`). |
| `general` | Pure general-purpose GenAI assistant without triggering CUCM tools. |
| `cucm` | Strictly routes to registered read-only CUCM tools and interprets live output. |

## Execution Pipeline

1. **Intent Routing (`IntentRouter`):** Produces `RoutedIntent(intent_type, tool_name, params, reason, used_llm)`.
2. **Target Resolution (`DeviceManager`):** Resolves explicit `server_id`, IP/hostname in prompt, or default CUCM server.
3. **Tool Execution (`AXLToolRegistry`):** Executes the selected read-only tool and sets `cucm_retrieval_status` (`DATA_RETRIEVED`, `AUTHENTICATION_FAILED`, `CONNECTION_FAILED`, `QUERY_FAILED`, or `NOT_EXECUTED`).
4. **Response Generation (`ResponseFormatter`):** Passes live structured tool results to `LLMGatewayClient`; falls back to deterministic Python formatting if LLM fails.
5. **Provenance (`CUCMExecutionEvidence`):** Records target metadata, retrieval outcome, LLM provider/model, latencies (`llm_latency_ms`, `tool_latency_ms`, `total_latency_ms`), and secret-redacted `raw_response`.

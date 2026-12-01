# AI Agent Architecture

The AI Assistant (`backend/agents/`) is built as a deterministic-first, provenance-tracked hybrid agent rather than an unconstrained autonomous loop.

## Core Modules

- **`CUCMAssistantAgent` (`cucm_agent.py`):** Top-level orchestrator (`ask()`). Manages conversation history, mode handling, two-stage execution status, and `CUCMExecutionEvidence`.
- **`IntentRouter` (`intent_router.py`):** Deterministic pattern matching + LLM-assisted classification across `auto`, `general`, and `cucm` modes. Includes disambiguation (e.g., asking for clarification on ambiguous terms like `"CSS"` when needed, while treating general networking/IT questions appropriately in `auto`/`general`).
- **`ResponseFormatter` (`response_formatter.py`):** Formats tool results into natural language via `LLMGatewayClient` (`LLM_GENERATED` / `HYBRID`) or falls back to deterministic Python templates (`PYTHON_FALLBACK` / `TOOL_ONLY`) if all LLM providers are unavailable.
- **`ConversationManager` (`conversation_manager.py`):** In-memory per-session message history and context tracking (`last_device_name`, `last_node_name`, `last_server_id`), plus Pydantic models `ChatMessage`, `CUCMExecutionEvidence`, `LLMProvenance`, `ToolProvenance`, and `TimingProvenance`.

## Two-Stage Execution Model

```mermaid
stateDiagram-v2
    [*] --> IntentRouting
    IntentRouting --> GeneralAI: mode=general or non-CUCM query
    IntentRouting --> CUCMRetrieval: CUCM_OPERATION or HYBRID

    CUCMRetrieval --> DATA_RETRIEVED: Tool succeeded (records >= 0)
    CUCMRetrieval --> AUTHENTICATION_FAILED: HTTP 401/403 or SSH Auth error
    CUCMRetrieval --> CONNECTION_FAILED: Timeout / TCP error
    CUCMRetrieval --> QUERY_FAILED: SOAP Fault / SQL error / Invalid XML

    DATA_RETRIEVED --> LLMGeneration
    LLMGeneration --> LLM_GENERATED: Gateway succeeded
    LLMGeneration --> PYTHON_FALLBACK: Gateway failed (data still returned)
    GeneralAI --> LLM_GENERATED: Gateway succeeded
```

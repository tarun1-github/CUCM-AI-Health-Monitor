# LLM Provider Architecture

`LLMGatewayClient` (`backend/ai/gateway.py`) and `LLMProviderManager` (`backend/ai/provider_manager.py`) provide deterministic hierarchical failover across cloud and on-premise LLMs.

## Failover Chain

```mermaid
flowchart LR
    Req["Agent / Summarizer Request"] --> Gem["1. Google Gemini<br/>(gemini-3.1-flash-lite)"]
    Gem -->|"Success"| Out["Return Response + Provenance"]
    Gem -->|"Timeout / Quota / Error"| OR["2. OpenRouter<br/>(liquid/lfm-2.5-2.6b:free,<br/>google/gemma-4-26b-a4b-it:free,<br/>qwen/qwen3.8-27b:free)"]
    OR -->|"Success"| Out
    OR -->|"All Models Failed"| Ol["3. Remote Ollama<br/>(http://10.106.44.12:11434,<br/>llama3.2:3b)"]
    Ol -->|"Success"| Out
    Ol -->|"Error"| Fallback["Deterministic Python Fallback"]
```

## Supported Clients (`backend/ai/`)

- `gemini_client.py`: Google Gemini REST client.
- `openrouter_client.py`: OpenRouter multi-model iteration client.
- `ollama_client.py`: Remote Ollama client (`http://10.106.44.12:11434`).
- `openai_client.py`: Optional OpenAI client (`gpt-4o-mini`).
- `llm_factory.py`: Factory instantiating the configured provider (`gateway`, `gemini`, `openrouter`, `ollama`, `openai`, or `none`).

Every gateway response records `provider`, `model`, `fallback_used`, `original_failure`, and `failover_history`, while `_sanitize()` redacts API keys (`AIzaSy...`, `sk-or-v1-...`, `sk-...`) from all error messages.

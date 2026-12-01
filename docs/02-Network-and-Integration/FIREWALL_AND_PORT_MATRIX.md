# Firewall and Port Matrix

| Source | Destination | Port / Protocol | Service / Purpose | Direction |
|---|---|---|---|---|
| Operator Browser | App Host (`10.106.44.24`) | `8020 / TCP` (HTTP) | Dashboard UI & REST API | Inbound |
| App Host | CUCM Publisher/Subscriber (`10.197.206.141`) | `8443 / TCP` (HTTPS) | AXL SOAP/SQL (`/axl/`), RISPort70 (`/realtimeservice2/services/RISService70`), PerfMon (`/perfmonservice2/services/PerfmonService`) | Outbound |
| App Host | CUCM Publisher/Subscriber (`10.197.206.141`) | `22 / TCP` (SSH) | Netmiko / Paramiko read-only CUCM Admin CLI | Outbound |
| App Host | Remote Ollama (`10.106.44.12`) | `11434 / TCP` (HTTP) | Fallback LLM inference (`/api/tags`, `/api/generate` or `/api/chat`) | Outbound |
| App Host | Google Gemini (`generativelanguage.googleapis.com`) | `443 / TCP` (HTTPS) | Primary LLM inference | Outbound |
| App Host | OpenRouter (`openrouter.ai`) | `443 / TCP` (HTTPS) | Secondary LLM inference | Outbound |

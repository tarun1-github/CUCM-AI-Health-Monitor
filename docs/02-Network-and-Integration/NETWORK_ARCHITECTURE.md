# Network Architecture

CUCM AI Health Monitor operates on an internal management/operations LAN (`10.106.44.24:8020`) and communicates with Cisco CUCM clusters (e.g., `10.197.206.141`) over encrypted HTTPS (`8443`) and SSH (`22`), as well as an optional on-prem Ollama inference server (`10.106.44.12:11434`) and cloud LLM APIs (`443`).

## Network Zones & Proxy Bypass

- **Application Host (`10.106.44.24`):** Listens on `0.0.0.0:8020` (HTTP) for operator browsers on the corporate/lab LAN.
- **CUCM Target Subnet (`10.197.206.141`):** Reached directly with `trust_env=False` in `httpx.Client` for AXL, RISPort70, and PerfMon so corporate HTTP/HTTPS proxy environment variables never hijack internal lab/CUCM traffic.
- **Local/LAN Ollama (`10.106.44.12:11434`):** Reached directly via HTTP (`trust_env=False` recommended when on internal LAN).
- **Cloud LLM Providers:** `generativelanguage.googleapis.com` (Gemini) and `openrouter.ai` (OpenRouter) over HTTPS `443`.

# Technology Stack

| Layer | Technology / Library | Version / Notes |
|---|---|---|
| **Language** | Python | `>=3.11` (tested on `3.13.15`) |
| **Web Framework** | FastAPI + Uvicorn | `fastapi>=0.115.0`, `uvicorn[standard]>=0.32.0` |
| **Data Validation** | Pydantic v2 + `pydantic-settings` | `pydantic>=2.9.0`, `pydantic-settings>=2.6.0` |
| **HTTP / SOAP Clients** | `httpx`, `requests`, `xml.etree.ElementTree` | `httpx>=0.27.0`, `requests>=2.32.0` |
| **SSH / CLI** | `netmiko`, `paramiko` | `netmiko>=4.4.0`, `paramiko>=3.5.0` |
| **Security / Crypto** | `cryptography` (Fernet) | Installed in `.venv` (`cryptography-50.0.2`) |
| **Reporting** | `reportlab`, `jinja2`, `pandas`, `numpy` | PDF, HTML, CSV, JSON |
| **Frontend** | HTML5, CSS3 (Glassmorphism), Vanilla ES6 JS | Zero-build static assets |
| **Testing** | `pytest`, `pytest-mock`, `pytest-asyncio` | `88 passed` |
| **LLM Providers** | Google Gemini, OpenRouter, Remote Ollama | Hierarchical `LLMGatewayClient` |

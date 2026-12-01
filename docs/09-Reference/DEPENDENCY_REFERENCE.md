# Dependency Reference

Declared in `requirements.txt`:

| Package | Constraint | Purpose |
|---|---|---|
| `fastapi` | `>=0.115.0` | REST API framework & OpenAPI schema |
| `uvicorn[standard]` | `>=0.32.0` | ASGI server |
| `paramiko` | `>=3.5.0` | SSHv2 transport & fallback CLI client |
| `netmiko` | `>=4.4.0` | Primary CUCM `admin:` CLI SSH automation |
| `httpx` | `>=0.27.0` | Async/sync HTTPS client for AXL, RISPort70, PerfMon, LLMs |
| `requests` | `>=2.32.0` | HTTP client support |
| `pydantic` | `>=2.9.0` | Strict data models & validators |
| `pydantic-settings` | `>=2.6.0` | `.env` configuration & `SecretStr` |
| `pyyaml` | `>=6.0.2` | `config/settings.yaml` & `config/commands.yaml` |
| `python-dotenv` | `>=1.0.1` | Environment loading |
| `pandas` / `numpy` | `>=2.2.3` / `>=2.1.0` | Data tabulation & analysis |
| `rich` / `tabulate` | `>=13.9.0` / `>=0.9.0` | Console & table formatting |
| `reportlab` | `>=4.2.5` | PDF diagnostic report generation |
| `jinja2` | `>=3.1.4` | HTML report templating |
| `pytest`, `pytest-mock`, `pytest-asyncio` | `>=8.3.0`, `>=3.14.0`, `>=0.24.0` | Automated unit & async test suite |
| `cryptography` *(transitive/venv)* | `Fernet` | Encrypted credential vault (`credentials.enc`) |

# Test Strategy

Testing combines **mocked unit/API tests** (`pytest` + `pytest-asyncio` + `httpx.MockTransport` + `FastAPI TestClient`) with **live CUCM integration validation** against registered lab nodes (`10.197.206.141`, CUCM `15.0.1.12900-234`).

## Execution Commands

```powershell
# Run full automated test suite
.\.venv\Scripts\python.exe -m pytest -v

# Or via script
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\test.ps1
```

- **Configuration:** `pyproject.toml` sets `testpaths = ["tests"]`, `pythonpath = ["."]`, and `asyncio_mode = "auto"`.
- **Isolation:** Unit tests never require live CUCM or internet access; all SOAP, SSH, and LLM HTTP calls are mocked deterministically.

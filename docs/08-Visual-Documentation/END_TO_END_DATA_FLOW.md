# End-to-End Data Flow

```mermaid
flowchart LR
    Input["1. User Request / Scheduled Poll"] --> Route["2. FastAPI Router<br/>(/api/health or /api/assistant)"]
    Route --> Resolve["3. DeviceManager<br/>Resolve IP + Decrypt Fernet Secret"]
    Resolve --> Collect["4. Read-Only Transport<br/>(AXL / RISPort70 / PerfMon / Netmiko)"]
    Collect --> Validate["5. Analyze & Normalize<br/>(HealthAnalyzer or Evidence Builder)"]
    Validate --> AI["6. LLM Gateway<br/>(Gemini -> OpenRouter -> Ollama / Fallback)"]
    AI --> Persist["7. Persist & Render<br/>(SnapshotStore / Reports / Dual UI Badges)"]
```

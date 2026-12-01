# System Mindmap

```mermaid
flowchart LR
    Root["CUCM AI Health Monitor"]
    Root --> H["Health Monitoring"]
    Root --> AI["Hybrid AI Assistant"]
    Root --> Dev["Multi-Server Device Mgr"]
    Root --> Rep["Reporting Engine"]
    Root --> Sec["Security & Guardrails"]

    H --> H1["9 Health Sections"]
    H --> H2["Weighted Score (0-100)"]
    H --> H3["Consolidated SnapshotStore"]

    AI --> AI1["Modes: AUTO / GENERAL / CUCM"]
    AI --> AI2["16 Read-Only CUCM Tools"]
    AI --> AI3["Gateway: Gemini -> OpenRouter -> Ollama"]
    AI --> AI4["Two-Stage Execution Evidence"]

    Dev --> D1["Fernet Vault (credentials.enc)"]
    Dev --> D2["SSRF Host Validation"]
    Dev --> D3["Per-Protocol Tests (SSH/AXL/RIS/PM)"]

    Rep --> R1["PDF (ReportLab)"]
    Rep --> R2["HTML (Jinja2)"]
    Rep --> R3["CSV & JSON"]

    Sec --> S1["CLI Allowlist"]
    Sec --> S2["SELECT-Only SQL"]
    Sec --> S3["Key Redaction"]
```

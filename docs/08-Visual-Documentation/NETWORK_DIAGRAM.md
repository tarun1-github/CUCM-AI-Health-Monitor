# Network Diagram

```mermaid
flowchart LR
    Browser["Operator Browser<br/>LAN"] -->|"HTTP :8020"| Host["App Host<br/>10.106.44.24:8020<br/>(Uvicorn + FastAPI)"]

    Host -->|"HTTPS :8443 (trust_env=False)<br/>AXL / RISPort70 / PerfMon2"| CUCM["CUCM Cluster<br/>10.197.206.141<br/>(UCM15-HQ-PUB)"]
    Host -->|"SSH :22<br/>Netmiko / Paramiko"| CUCM

    Host -->|"HTTPS :443"| Gemini["Google Gemini API"]
    Host -->|"HTTPS :443"| OR["OpenRouter API"]
    Host -->|"HTTP :11434"| Ollama["Remote Ollama<br/>10.106.44.12:11434"]
```

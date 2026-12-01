# Glossary

| Term | Definition |
|---|---|
| **AXL** | Administrative XML — Cisco CUCM's HTTPS/SOAP API (`/axl/`) for configuration and Informix SQL queries. |
| **CUCM** | Cisco Unified Communications Manager (tested on `15.0.1.12900-234`). |
| **RISPort70** | Real-Time Information Server SOAP API (`/realtimeservice2/services/RISService70`) providing live device registration state (`selectCmDevice`). |
| **PerfMon2** | CUCM Performance Monitoring SOAP API (`/perfmonservice2/services/PerfmonService`) for real-time OS/app counters. |
| **Netmiko / Paramiko** | Python SSH libraries used to execute read-only commands on CUCM's `admin:` CLI. |
| **Fernet** | Symmetric authenticated cryptography (`cryptography.fernet`) used to encrypt `data/devices/credentials.enc`. |
| **SSRF** | Server-Side Request Forgery — mitigated by `validate_cucm_host()`. |
| **CSS** | Calling Search Space — CUCM call-routing privilege list (distinct from web Cascading Style Sheets). |
| **SIP Trunk** | Session Initiation Protocol trunk (`typeclass='Trunk'` + `typedeviceprotocol='SIP'`). |
| **CTI Route Point** | Virtual device used by CTI applications (e.g., UCCX) to route calls. |

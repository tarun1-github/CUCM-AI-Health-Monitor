# Connectivity Matrix

Each registered CUCM server profile (`CUCMServerProfile`) supports four independent, testable protocols, all exposed via `/api/devices/{server_id}/test-*`:

| Protocol | Endpoint / Transport | Auth Method | Primary Consumers | Test Endpoint |
|---|---|---|---|---|
| **SSH (Netmiko / Paramiko)** | `host:22` | CLI Username + Password | Health Collectors (`system`, `cpu_memory`, `disk`, `service`, `network`), `cucm_live_*` tools | `POST /api/devices/{server_id}/test-ssh` |
| **AXL SOAP / SQL** | `https://host:8443/axl/` | HTTP Basic Auth | `AXLSoapExecutor`, `ApprovedSQLExecutor`, `cucm_get_cluster_nodes`, `cucm_list_sip_trunks`, etc. | `POST /api/devices/{server_id}/test-axl` |
| **RISPort70** | `https://host:8443/realtimeservice2/services/RISService70` | HTTP Basic Auth | `RisPort70Client`, `cucm_get_phone_registration`, `cucm_list_unregistered_phones`, `cucm_list_phones_by_node` | `POST /api/devices/{server_id}/test-risport` |
| **PerfMon2** | `https://host:8443/perfmonservice2/services/PerfmonService` | HTTP Basic Auth | `CUCMPerfMonClient`, `cucm_live_cpu_utilization` (with SSH fallback) | `POST /api/devices/{server_id}/test-perfmon` |

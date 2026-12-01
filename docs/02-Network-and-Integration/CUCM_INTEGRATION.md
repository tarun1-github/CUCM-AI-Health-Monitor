# CUCM Integration Overview

CUCM AI Health Monitor integrates with Cisco Unified Communications Manager (`15.0.1.12900-234` and compatible versions) using four official, read-only interfaces without installing any agent on CUCM nodes.

## Interface Separation

1. **AXL (`https://<host>:8443/axl/`):** Configuration & Informix database queries (`executeSQLQuery` and read-only SOAP operations like `getCCMVersion`, `listPhone`, `listSipTrunk`, `listDevicePool`, `listProcessNode`).
2. **RISPort70 (`https://<host>:8443/realtimeservice2/services/RISService70`):** Real-time device registration state (`selectCmDevice`) from CUCM's in-memory RIS database.
3. **PerfMon2 (`https://<host>:8443/perfmonservice2/services/PerfmonService`):** Real-time performance counters (`perfmonCollectCounterData` for `Processor` / `Memory`).
4. **CUCM OS Admin CLI (`SSH :22`):** Read-only `show ...` and `utils ...` commands executed via Netmiko (`prefer_transport: "netmiko"`) or Paramiko fallback (`fallback_transport: "paramiko"`).

## Multi-Server Target Resolution

`DeviceManager.resolve_target(query_text, explicit_server_id=None)` resolves the target CUCM node in priority order:
1. Explicit `server_id` parameter (from UI server selector or API payload).
2. IPv4 address or server name/hostname extracted from the user's natural-language prompt.
3. Configured default enabled server (`is_default=True` in `data/devices/servers.json`).

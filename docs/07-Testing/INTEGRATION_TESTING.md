# Integration Testing

Live integration testing is performed against CUCM `10.197.206.141` (`15.0.1.12900-234`) and the running dashboard (`http://10.106.44.24:8020`).

## Verified Live Integration Matrix

1. **AXL SOAP (`8443`):** `getCCMVersion` (`15.0.1.12900(234)`), `listProcessNode` (4), `listPhone` (12), `listCtiRoutePoint` (0), `listSipTrunk` (2), `listDevicePool` (3).
2. **AXL SQL (`executeSQLQuery`):** `cluster_nodes` (3), `sip_trunks` (2), `device_pools` (3), `cti_route_points` (0), `phones_inventory` (14 including 2 templates), `numplan` DNs (46).
3. **RISPort70 (`selectCmDevice`):** Verified without node filter, with IP node filter (`10.197.206.141`), and with hostname filter (`UCM15-HQ-PUB`), returning `TotalDevicesFound=1` (`RIAN`, `10.106.44.89`, `Registered`) and `StateInfo` for 3 nodes.
4. **Live CPU (`PerfMon -> SSH Fallback`):** `POST /api/assistant/chat` (`"Check CPU utilization of CUCM 10.197.206.141."`) verified fallback from zero-delta PerfMon to Netmiko SSH (`37.0%`, `HEALTHY`).
5. **LLM Gateway:** Verified live Gemini (`gemini-3.1-flash-lite`) interpretation with `CUCMExecutionEvidence`.

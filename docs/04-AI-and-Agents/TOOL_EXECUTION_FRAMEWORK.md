# Tool Execution Framework

All 16 CUCM operational tools are registered in `AXLToolRegistry` (`backend/integrations/cucm_axl/tool_registry.py`), which enforces `read_only=True` at registration time.

## Registered Tools (16 Total)

| Tool Name | Source API | Purpose |
|---|---|---|
| `cucm_get_phone` | `AXL + RISPort70` | Device config + live registration status for a phone |
| `cucm_find_phone_by_dn` | `AXL SQL` | Find phones associated with a directory number |
| `cucm_list_device_pools` | `AXL SQL` | List configured Device Pools, CMGs, and regions |
| `cucm_get_line` | `AXL SQL` | Retrieve DN configuration, partition, and CSS |
| `cucm_list_cti_route_points` | `AXL SQL` | List CTI Route Points and associated DNs |
| `cucm_list_sip_trunks` | `AXL SQL` | List configured SIP Trunks (`Trunk` + `SIP`) |
| `cucm_get_cluster_nodes` | `AXL` | List Publisher/Subscriber nodes and CUCM version |
| `cucm_get_phone_registration` | `RISPort70` | Real-time registered/unregistered phone counts & rows |
| `cucm_list_unregistered_phones` | `RISPort70` | List non-registered phones in RISDB |
| `cucm_list_phones_by_node` | `RISPort70` | List phones registered to a specific CUCM node |
| `cucm_approved_sql_query` | `AXL SQL` | Execute one of 8 approved `SELECT` templates |
| `cucm_live_cpu_utilization` | `PerfMon / SSH` | Live CPU % via PerfMon with Netmiko SSH fallback |
| `cucm_live_system_status` | `CUCM SSH` | Live OS version, uptime, hardware, and load average |
| `cucm_live_services` | `CUCM SSH` | Live `utils service list` running/stopped services |
| `cucm_live_network_status` | `CUCM SSH` | Live `eth0` IP, mask, gateway, DNS, and link status |
| `cucm_live_memory_disk` | `CUCM SSH` | Live memory and disk utilization |

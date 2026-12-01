# PerfMon Integration

`CUCMPerfMonClient` (`backend/integrations/cucm_perfmon/client.py`) queries Cisco CUCM's `PerfmonService2` SOAP interface for real-time OS performance counters.

- **Endpoint:** `https://<host>:<port>/perfmonservice2/services/PerfmonService`
- **SOAP Operation:** `perfmonCollectCounterData` (`SOAPAction: "perfmonCollectCounterData"`)
- **Parameters:** `<soap:Host>` and `<soap:Object>` (`Processor`, `Memory`, etc.)
- **Authentication:** HTTP Basic Auth (`AXLConfig.username` / `AXLConfig.password`) with `trust_env=False`.
- **Zero-Delta Fallback Behavior:** Single-shot `perfmonCollectCounterData` calls on CUCM can return un-sampled zero-delta counters (`0%` across all CPU counters). `cucm_live_cpu_utilization` (`backend/tools/live_health_tools.py`) detects un-sampled zero-delta PerfMon responses and automatically falls back to Netmiko SSH (`show status` / CPU utilization) while recording the exact fallback reason in `source`.

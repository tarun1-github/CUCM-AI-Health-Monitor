# AXL and RISPort70 Integration

## AXL SOAP & SQL (`backend/integrations/cucm_axl/`)

- **Client:** `CUCMAXLClient` (`backend/connectivity/axl_client.py`) and `CUCMToolkitAXLClient` (`backend/integrations/cucm_axl/client.py`).
- **Endpoint:** `https://<host>:<port>/axl/` with `SOAPAction: "CUCM:DB ver=<axl_version> <operation>"` (default `15.0`).
- **Read-Only SOAP Allowlist (`AXLSoapExecutor.READ_ONLY_OPERATIONS`):**
  `getCCMVersion`, `getPhone`, `listPhone`, `getLine`, `listLine`, `listCtiRoutePoint`, `getCtiRoutePoint`, `listSipTrunk`, `getSipTrunk`, `listDevicePool`, `listProcessNode`.
- **Approved Informix SQL Templates (`ApprovedSQLExecutor`):**
  `cluster_nodes`, `phone_by_name`, `phones_by_dn`, `phones_inventory`, `cti_route_points`, `sip_trunks`, `device_pools`, `line_by_pattern`.
  All parameters pass through `sanitize_sql_param()` and `validate_readonly_sql()`.
- **Evidence Tracking:** `execute_template_with_evidence()` distinguishes `SUCCESS_WITH_RECORDS` from `SUCCESS_WITH_ZERO_RECORDS` and never converts HTTP 401/403, SOAP Faults, or malformed XML into zero records.

## RISPort70 (`backend/integrations/cucm_axl/risport_client.py`)

- **Endpoint:** `https://<host>:<port>/realtimeservice2/services/RISService70`
- **Operation:** `selectCmDevice` (`xmlns:soap="http://schemas.cisco.com/ast/soap"`)
- **Parsed Fields:** `TotalDevicesFound`, `StateInfo` (per-node `SubsystemStartTime`, `StateId`, `TotalItemsFound`, `TotalItemsReturned`), `CmNodes` (`ReturnCode`, `Name`), and `CmDevices` (`Name`, `Status`, `IPAddress`, `Model`, `Description`, `DirNumber`/`LinesStatus`, `ActiveLoadID`, `StatusReason`).
- **IP vs. Hostname Node Filter:** `registration_tools.py` skips local hostname equality filtering when `node_name` is an IPv4 address (since CUCM returns `CmNodes/Name` as the node hostname, e.g., `UCM15-HQ-PUB`).

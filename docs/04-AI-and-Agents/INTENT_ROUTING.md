# Intent Routing

`IntentRouter` (`backend/agents/intent_router.py`) prevents false-positive CUCM tool execution (such as interpreting `"What is CSS?"` as a directory number lookup) while ensuring live CUCM queries always hit real-time tools.

## Intent Types

- `GENERAL_AI`: General knowledge, Python/PowerShell/Linux, networking concepts, Cisco theory.
- `CUCM_OPERATION`: Live CUCM queries mapped to one of the 16 registered tools (e.g., phone registration, SIP trunks, cluster nodes, live CPU, live services).
- `HYBRID`: Combines general architectural/troubleshooting knowledge with live CUCM data.
- `CLARIFICATION_REQUIRED`: Prompts the user when an ambiguous CUCM abbreviation or missing required parameter needs disambiguation.

## Live-First Routing Rules

- Live operational questions (e.g., *"Check CPU utilization of CUCM 10.197.206.141"*, *"How many phones are registered?"*, *"Check running services"*) are routed directly to live tools (`cucm_live_cpu_utilization`, `cucm_get_phone_registration`, `cucm_live_services`) rather than answered from static LLM memory.
- Context retention (`last_device_name`, `last_node_name`) supports natural follow-up questions within a session.

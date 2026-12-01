# Database and Data Models

CUCM AI Health Monitor does not use a local relational database; it uses **Pydantic v2 models** serialized to structured JSON files (`data/devices/`, `data/raw/`, `data/processed/`) and queries CUCM's remote **Informix** database read-only via AXL `executeSQLQuery`.

## Core Pydantic Models

- **`backend/models/health.py`:** Health snapshot schemas covering `Connectivity`, `System`, `CPU`, `Memory`, `Disk`, `Services`, `Network`, `Cluster`, `AI Summary`, weighted `overall_score`, `coverage_pct`, and `completion_pct`.
- **`backend/devices/device_profile.py`:** `CUCMServerProfile` (`server_id`, `name`, `host`, `cucm_version`, `role`, `axl_port`, `ssh_port`, `axl_username`, `axl_credential_ref`, `cli_username`, `cli_credential_ref`, `verify_ssl`, `strict_host_key`, `timeout`, `enabled`, `is_default`).
- **`backend/agents/conversation_manager.py`:**
  - `ChatMessage`: Includes `selected_mode`, `intent_type`, `execution_mode`, `cucm_retrieval_status`, `llm_generation_status`, `llm` (`LLMProvenance`), `tool` (`ToolProvenance`), `timing` (`TimingProvenance`), and `evidence` (`CUCMExecutionEvidence`).
  - `CUCMExecutionEvidence`: Contains `target`, `retrieval` (source, tool, auth status, query status/outcome, endpoint, records returned, timestamps), `llm`, and secret-redacted `raw_response`.
- **`backend/models/report.py`:** Report metadata and export request/response models.

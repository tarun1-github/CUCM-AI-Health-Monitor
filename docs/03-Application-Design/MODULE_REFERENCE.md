# Module Reference

| Package / File | Primary Classes / Functions | Role |
|---|---|---|
| `backend/main.py` | `app`, `ping()`, `serve_dashboard()` | FastAPI entrypoint & static asset mount |
| `backend/agents/cucm_agent.py` | `CUCMAssistantAgent.ask()` | Hybrid AI + CUCM orchestration & evidence |
| `backend/agents/intent_router.py` | `IntentRouter`, `RoutedIntent` | Mode-aware intent & tool parameter routing |
| `backend/agents/response_formatter.py` | `ResponseFormatter` | LLM formatting & deterministic Python fallback |
| `backend/agents/conversation_manager.py` | `ConversationManager`, `ChatMessage`, `CUCMExecutionEvidence` | Session state & provenance schemas |
| `backend/ai/gateway.py` | `LLMGatewayClient` | `Gemini -> OpenRouter -> Ollama` failover |
| `backend/ai/provider_manager.py` | `LLMProviderManager`, `get_llm_provider_manager()` | Runtime provider selection & health checks |
| `backend/analyzers/health_analyzer.py` | `HealthAnalyzer` | Weighted score, section completion, coverage |
| `backend/analyzers/threshold_engine.py` | `ThresholdEngine` | Metric threshold evaluation |
| `backend/analyzers/issue_detector.py` | `IssueDetector` | Anomaly & warning/critical issue generation |
| `backend/collectors/cucm_health.py` | `CUCMHealthCollector` | 9-section remote CUCM collector orchestrator |
| `backend/connectivity/axl_client.py` | `CUCMAXLClient`, `AXLConfig` | AXL HTTPS SOAP transport |
| `backend/connectivity/netmiko_client.py` | `CUCMNetmikoClient` | Netmiko CUCM `admin:` CLI transport |
| `backend/connectivity/ssh_client.py` | `CUCMSSHClient` | Paramiko fallback SSH client |
| `backend/devices/device_manager.py` | `CUCMDeviceManager`, `get_device_manager()` | Multi-server registry & target resolution |
| `backend/devices/credential_manager.py` | `CredentialManager` | Fernet encrypted secret vault |
| `backend/integrations/cucm_axl/risport_client.py` | `RisPort70Client` | RISPort70 `selectCmDevice` SOAP client |
| `backend/integrations/cucm_axl/sql_executor.py` | `ApprovedSQLExecutor` | Read-only Informix SQL template executor |
| `backend/integrations/cucm_axl/soap_executor.py` | `AXLSoapExecutor` | Read-only AXL SOAP operation executor |
| `backend/integrations/cucm_perfmon/client.py` | `CUCMPerfMonClient` | PerfmonService2 counter client |
| `backend/tools/*.py` | `register_all_cucm_tools()` | 16 read-only CUCM tool handlers |

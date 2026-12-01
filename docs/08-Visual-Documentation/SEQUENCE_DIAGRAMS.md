# Sequence Diagrams

## Live CUCM AI Assistant Query (e.g., `"How many phones are registered?"`)

```mermaid
sequenceDiagram
    participant U as Operator UI
    participant A as CUCMAssistantAgent
    participant R as IntentRouter
    participant D as DeviceManager
    participant T as RisPort70Client
    participant G as LLMGatewayClient

    U->>A: POST /api/assistant/chat (mode=auto)
    A->>R: route(question, tools, mode=auto)
    R-->>A: CUCM_OPERATION (cucm_get_phone_registration)
    A->>D: resolve_target()
    D-->>A: 10.197.206.141 + decrypted AXL creds
    A->>T: selectCmDevice(DeviceClass=Phone, Status=Any)
    T-->>A: TotalDevicesFound=1, StateInfo, rows=[RIAN]
    A->>G: Interpret structured RISPort70 JSON
    G-->>A: "There is 1 phone registered." (gemini)
    A-->>U: ChatMessage (cucm_retrieval_status=DATA_RETRIEVED, evidence)
```

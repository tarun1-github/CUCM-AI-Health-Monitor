# Prompt Engineering

Prompt templates are centralized in `backend/ai/prompt_templates.py` and used by `report_summarizer.py`, `intent_router.py`, and `response_formatter.py`.

## Design Principles

1. **Strict Grounding on Tool Output:** When interpreting CUCM tool results, the prompt instructs the LLM to report *only* the observed counts, hostnames, IPs, and statuses from the structured JSON payload—never inventing devices, trunks, or percentages.
2. **Concise Operational Tone:** Responses are formatted for VoiceOps/NOC engineers with clear counts, health status, and actionable next steps.
3. **Structured JSON for Health Summaries:** `report_summarizer.py` requests structured executive summaries (`summary`, `highlights`, `recommendations`) for the 9th health section (`AI Summary`).
4. **Mode-Specific System Prompts:** `general` mode enables broad technical/programming assistance; `cucm` and `auto` operational paths enforce CUCM tool-grounded synthesis.

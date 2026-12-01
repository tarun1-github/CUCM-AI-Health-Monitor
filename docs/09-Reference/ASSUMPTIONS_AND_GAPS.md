# Assumptions and Gaps

## Assumptions

1. **CUCM Reachability:** The monitoring host can reach target CUCM nodes directly on `8443/TCP` (HTTPS) and `22/TCP` (SSH) without an intercepting HTTP proxy (`trust_env=False`).
2. **CUCM Permissions:** Configured AXL user has `Standard AXL API Access` and `Standard RealtimeAndTraceCollection` roles; CLI user has OS Admin read access.
3. **Trusted LAN:** The dashboard (`http://10.106.44.24:8020`) is accessed from an internal operations network.

## Known Gaps & Future Enhancements

- **No Built-in Web RBAC / TLS Termination:** Rely on reverse proxy (HTTPS + SSO/Auth) if exposed beyond internal ops LAN.
- **In-Memory Chat Sessions:** `ConversationManager` does not persist chat history across server restarts.
- **PerfMon Sampling:** Single-shot PerfMon CPU queries can return zero-delta counters, requiring SSH fallback (~15–25s).
- **Live Browser E2E Tests:** UI behavior is covered by unit/regex tests (`test_copy_button.py`, `test_phase6b_verified_evidence.py`) rather than Playwright/Selenium browser automation.

# Network Security

- **TLS / SSL Verification:** CUCM HTTPS (`8443`) supports configurable `CUCM_VERIFY_SSL` (`verify_ssl` per server profile). In lab environments with self-signed CUCM Tomcat certificates, `verify_ssl=false` is supported; production deployments should set `verify_ssl=true` with trusted CA certs.
- **SSH Host Key Verification:** Controlled by `CUCM_SSH_STRICT_HOST_KEY`, `CUCM_SSH_KNOWN_HOSTS`, and `CUCM_SSH_HOST_KEY_FINGERPRINT` (`test_ssh.py::test_production_enforces_ssl_and_host_key`).
- **Proxy Isolation:** Outbound CUCM HTTP clients (`CUCMAXLClient`, `RisPort70Client`, `CUCMPerfMonClient`) set `trust_env=False` so system proxy settings cannot intercept or inspect internal CUCM credentials.
- **SSRF Mitigation:** `validate_cucm_host()` prevents targeting `127.0.0.1`, `localhost`, `::1`, or link-local metadata endpoints (`169.254.x.x`).

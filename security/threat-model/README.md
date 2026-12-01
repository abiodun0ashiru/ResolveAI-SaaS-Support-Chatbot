# Threat model

Current trust boundaries: browser to loopback server, server to external model API, server to local JSON and SQLite. Use synthetic data only.

| Risk | Current control | Planned control |
|---|---|---|
| Prompt injection | Basic regex screening | Restricted tools, independent policy, adversarial evaluations |
| Sensitive data | Limited regex redaction | Data minimization, stronger detection, safe logging and retention |
| Unauthorized access | Loopback binding only | OIDC, RBAC, tenant authorization |
| Hallucinations | Retrieved context and instructions | Evidence validation, abstention and reviewed evaluations |
| Resource abuse | Basic request size limits | Rate limits, quotas and timeouts |
| Secret leakage | Shell environment variables | Secret manager, scanning, rotation |
| Poisoned documents | Static sample JSON | Approved ingestion, provenance and versioning |

No compliance certification or production security claims are made. Do not publish credentials or customer records.

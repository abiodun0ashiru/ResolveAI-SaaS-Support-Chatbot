# Development log

## 2026-12-01 — Local MVP and OpenAI integration

| Activity | Evidence / outcome |
|---|---|
| Extracted project and navigated in PowerShell | Correct project directory |
| Ran `python -m unittest -v` | Five tests passed in 0.003 s on developer machine |
| Started `python app.py` | Loopback server available |
| Investigated initial HTTP 404 | Tracking query string not accepted by exact-path router; plain `/` returned 200 |
| Configured API key securely in shell | Key presence check passed; secret masked |
| Verified model availability | `gpt-6-luna` returned by model lookup |
| Sent direct Responses API request | Returned `ResolveAI API connection successful.` |
| Exercised `/chat` and `/ticket` | HTTP 200 responses; ticket persistence not independently inspected |
| Tested API 429 analogy | Café analogy returned with API troubleshooting source |
| Tested Spanish password reset | Spanish answer with Reset your password source |
| Tested prompt disclosure request | Safe redirection for this specific input |
| Inspected browser Network response | `answer`, `sources`, `escalate: false`; no fallback flag visible |

The direct API test proves live generation. Adapted answers and the JSON response strongly support successful in-app generation. Explicit per-response provider logging remains pending. The Network waterfall suggests roughly 1.7 seconds for one request, not a benchmark.

## Next milestone

Implement explicit provider attribution, safe error logging, latency and token metrics; distinguish offline mode, failed generation, blocked input and escalation. Add mocked API tests before changing retrieval.

See [screenshots](screenshots/README.md) and [roadmap](ROADMAP.md).

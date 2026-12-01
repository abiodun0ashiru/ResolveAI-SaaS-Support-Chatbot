# Architecture

## Current
Root `app.py` serves `index.html`, retrieves from `knowledge.json`, optionally calls OpenAI Responses API, and writes local tickets to SQLite. `test_app.py` covers five baseline cases. Requests are independent; no session memory. Sources are retrieved article titles, not verified citations.

## Target (planned)
```mermaid
flowchart TD
 C[Customer] --> UI[Next.js UI]
 UI --> API[FastAPI / OIDC / RBAC]
 API --> P[Policy and orchestration]
 P --> R[Hybrid retrieval and reranking]
 R --> DB[(PostgreSQL / pgvector)]
 P --> L[Model gateway]
 P --> T[Authorized ticket service]
 P --> V[Output validation and escalation]
 V --> UI
 API --> O[Redacted telemetry]
 O --> W[Wazuh / Grafana / Langfuse]
```

Use a modular monolith first. Separate services only when scaling or isolation requires it. Enforce authorization before retrieval and tool execution; never rely on model instructions alone. Ingest approved documents with version, tenant, access level and source metadata. Evaluate chunk sizes and retrieval before selecting defaults.

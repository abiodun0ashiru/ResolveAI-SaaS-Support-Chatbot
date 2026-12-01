# ResolveAI | AI-powered SaaS customer support

**Status:** Local MVP validated · Advanced RAG and production hardening planned

ResolveAI is a portfolio engineering project that combines customer support automation, AI integration, technical troubleshooting and cybersecurity. It uses fictional SaaS data and demonstrates a practical path from a local prototype to a secure, observable support platform.

## Demonstrated capabilities

- Local Python HTTP server and browser chat interface.
- Keyword-based retrieval of approved sample articles and OpenAI Responses API generation (GPT-6 Luna verified in the developer's environment).
- Contextual technical explanations and Spanish password-reset instructions.
- Basic regex-based prompt screening, limited sensitive-data redaction and escalation recommendations.
- Local SQLite ticket creation endpoint; no external agent delivery.
- Five passing initial unit tests and successful HTTP endpoint requests.

![Functional chatbot testing](documentation/screenshots/02-ai-chatbot-functional-testing.png)

## Current architecture

```mermaid
flowchart TD
 U[Browser] --> A[Python HTTP server]
 A --> S[Basic input screening]
 S --> R[Keyword retrieval / JSON knowledge base]
 R --> M[OpenAI Responses API]
 R --> F[Local article fallback]
 M --> O[JSON response]
 F --> O
 A --> T[SQLite local tickets]
 O --> U
```

## Quick start (Windows PowerShell)

Requires Python 3.11+; the MVP uses the standard library only. From the repository root:

```powershell
python -m unittest -v
python app.py
```

Open `http://127.0.0.1:8000` manually. Keep the terminal running. Offline mode needs no API key. Stop with Ctrl+C before changing configuration.

Optional live generation (API usage may cost money):

```powershell
$secret = Read-Host "OpenAI API key" -AsSecureString
$env:OPENAI_API_KEY = [System.Net.NetworkCredential]::new("", $secret).Password
$env:OPENAI_MODEL = "gpt-6-luna"
python app.py
```

Use a Responses-compatible model available to your API project. Environment variables last for the current shell. Never commit credentials. `.env.example` is a reference, not automatically loaded.

## Engineering lifecycle

| Phase | Status | Deliverable |
|---|---|---|
| Design | Initial design documented | Scope, architecture, threat model, targets |
| Develop & build | Local MVP validated | Provider logging, FastAPI, hybrid RAG, UI, auth next |
| Deploy | Local only | Docker, CI/CD, staging and cloud planned |
| Scale | Planned | Tenant isolation, queues, caching, load testing |
| Optimize | Planned | Retrieval evaluation, latency and cost tuning |
| Maintain | Planned | Monitoring, Wazuh, governance and feedback |

## Documentation

- [Development log and evidence](documentation/DEVELOPMENT_LOG.md)
- [Architecture: current and target](documentation/architecture/README.md)
- [Roadmap and acceptance criteria](documentation/ROADMAP.md)
- [Screenshot gallery](documentation/screenshots/README.md)
- [Deployment guide](documentation/deployment/README.md)
- [Security and threat model](security/threat-model/README.md)
- [Evaluation plan](evaluations/README.md)
- [Technology decisions and references](documentation/TECHNOLOGY.md)

## Limitations

This is a local demonstration, not a production service. No authentication, tenant isolation, vector retrieval, validated claim-level citations, persistent conversation context, comprehensive PII detection, live agent integration or production observability. Regex screening is not robust prompt injection prevention. Do not expose the server publicly or enter real customer data. The API provider is not yet explicitly recorded per response. Targets are not measured achievements.

## Project inspiration

Engineering lifecycle adapted from *The AI Engineering Bible* by Thomas R. Caldwell (user-supplied excerpts, pp. 390, 392–396, 398–407). Implementation choices are independently adapted for a small, security-conscious portfolio project. See the technology decisions document.

# Engineering roadmap

All unchecked items are planned, not implemented. Suggested sequencing; dates are not commitments.

## 1. Design
- [x] Define fictional SaaS scope and initial architecture.
- [x] Identify baseline security risks and performance targets.
- [ ] Define support policies, access model, retention and evaluation dataset.

## 2. Develop & build
- [x] Local server, browser UI, JSON knowledge base and lexical retrieval.
- [x] Initial unit tests and direct OpenAI generation verification.
- [x] Functional multilingual, analogy and basic injection screening tests.
- [ ] Provider attribution, safe structured logs, latency and token metrics.
- [ ] Expand synthetic documentation, FAQs and tickets; approve, clean, deduplicate and version.
- [ ] FastAPI/Pydantic backend; Next.js/React/TypeScript frontend with safe rendering and feedback.
- [ ] PostgreSQL/pgvector, structure-aware chunking, embeddings, hybrid retrieval and reranking.
- [ ] Validate citations, abstention, structured outputs and authorized ticket workflows.
- [ ] OIDC authentication, RBAC and tenant-aware authorization.
- [ ] Regression, adversarial, integration and load tests.

## 3. Deploy
- [ ] Docker Compose, dependency locking, CI security checks and staging.
- [ ] TLS, managed secrets, backups and cloud deployment (AWS ECS/RDS candidate).
- [ ] Approval gates and rollback procedure.

## 4. Scale
- [ ] Tenant isolation tests, rate limits, quotas, async ingestion and tenant-safe caching.
- [ ] Load testing, horizontal scaling and recovery drills; Kubernetes only if justified.

## 5. Optimize
- [ ] Tune retrieval and reranking against held-out data.
- [ ] Evaluate smaller models, context budgets, latency and cost.
- [ ] Fairness and accessibility tests; fine-tune only if evidence justifies it.

## 6. Maintain
- [ ] OpenTelemetry, Langfuse, Prometheus/Grafana and Wazuh event integration.
- [ ] Drift detection, human-reviewed feedback, version control and rollback.
- [ ] Incident response, dependency updates, retention and security audits.

## Proposed acceptance targets (not measured)

| Metric | Target / measurement |
|---|---|
| Tier-1 resolution | >=70% of eligible cases confirmed resolved without human help |
| Answer accuracy | >=95% on reviewed held-out questions |
| Customer satisfaction | >=4.5/5 with sample size reported |
| First-token latency | <=3 seconds under defined load, after streaming is implemented |
| Availability | 99.9% production objective, measured over a defined window |
| Cross-tenant disclosure | Zero in adversarial authorization tests; not a guarantee |

Release gates: passing tests, reviewed security findings, verified rollback, measured quality and documented limitations.

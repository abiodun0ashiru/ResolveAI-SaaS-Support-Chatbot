# Technology decisions and references

The supplied book excerpts outline design, development, deployment automation, scaling, optimization and maintenance. We retain that lifecycle while adapting the implementation to a local-first portfolio.

| Earlier approach | Project decision |
|---|---|
| GPT-4/GPT-3.5, LLaMA 2 | Configurable model gateway; GPT-6 Luna verified in current demo; evaluate alternatives |
| ada-002 embeddings | Evaluate text-embedding-3-small or local BGE embeddings |
| Fixed word chunks | Structure-aware chunks tuned using retrieval tests |
| Vector-only retrieval | Hybrid keyword/vector retrieval with reranking |
| Chain-of-thought prompting | Evidence-grounded instructions and structured outputs |
| Automatic periodic retraining | Reviewed knowledge updates and evaluation-gated releases |
| Kubernetes immediately | Local Python, then Docker Compose, managed containers if needed |
| BLEU/ROUGE alone | Retrieval recall, groundedness, human review and adversarial tests |
| Input sanitization alone | Independent authorization, restricted tools and output validation |

Candidate tools are not installed merely by being listed. Verify current model IDs, package versions and compatibility before implementation.

Official references: [OpenAI](https://platform.openai.com/docs/), [FastAPI](https://fastapi.tiangolo.com/), [pgvector](https://github.com/pgvector/pgvector), [Next.js](https://nextjs.org/docs), [Docker](https://docs.docker.com/), [GitHub Actions](https://docs.github.com/en/actions), [OWASP GenAI](https://genai.owasp.org/), [Wazuh](https://documentation.wazuh.com/), [OpenTelemetry](https://opentelemetry.io/docs/), [Langfuse](https://langfuse.com/docs).

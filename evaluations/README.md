# Evaluation plan

Baseline: five unit tests for login retrieval, unknown queries, security escalation, injection screening and email redaction. Manual tests: Spanish response, API analogy, prompt disclosure rejection and JSON inspection.

Planned: curated held-out questions, expected source IDs, unanswerable cases, authorization tests, retrieval recall@k/MRR, groundedness, escalation precision/recall, latency percentiles and cost per resolved case. Use human review and model-based evaluation together. Report sample size, model version and test conditions. Never treat a single successful prompt as proof of security.

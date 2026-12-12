# Complete Workflow

> Blueprint v0.1 — proposed design, subject to review.

1. Register application and configure telemetry.
2. Collect logs, metrics and traces; redact secrets.
3. Detect failures and correlate evidence.
4. Group occurrences and compute fingerprint.
5. Retrieve related incidents.
6. Generate ranked root-cause hypotheses with evidence.
7. Attempt reproduction using pinned source and sanitized fixtures.
8. Generate candidate patch only when sufficient evidence exists.
9. Run original failing test and regression tests.
10. Record engineer approval or rejection.
11. Update verified knowledge and prevention recommendations.

Failure paths: ingestion retries; insufficient evidence; reproduction unsuccessful; tests failed; approval rejected. Never label an unverified hypothesis as confirmed.

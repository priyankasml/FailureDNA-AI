# Database Design

> Blueprint v0.1 — proposed design, subject to review.

Proposed entities: users, workspaces, memberships, applications, ingestion_credentials (hashed), incidents, occurrences, evidence_refs, fingerprints, hypotheses, reproduction_runs, repair_candidates, test_runs, approvals, audit_events. Each application belongs to a workspace; incidents have many occurrences and evidence references. Store fingerprint algorithm version and normalized signature. Keep raw telemetry separately when volume warrants. Enforce workspace scope, retention and indexes. Final SQL migrations follow requirements validation.

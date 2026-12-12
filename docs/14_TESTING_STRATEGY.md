# Testing Strategy

> Blueprint v0.1 — proposed design, subject to review.

Unit tests: normalization, hashing, detection and authorization. Integration tests: telemetry ingestion, database persistence, deduplication and job retries. End-to-end: trigger actual failure, detect, investigate, reproduce supported bug, test patch and review. Include negative cases: similar symptoms with different causes, missing evidence, failed reproduction, rejected patch and unauthorized access. Separate evaluation scenarios from development examples. Report test failures and limitations.

# Api Design

> Blueprint v0.1 — proposed design, subject to review.

Proposed versioned endpoints: POST /api/v1/applications; POST /api/v1/events (initial custom ingestion; standard OTLP integration separately); GET /api/v1/incidents; GET /api/v1/incidents/{id}; POST /api/v1/incidents/{id}/investigations; POST /api/v1/incidents/{id}/reproductions; POST /api/v1/repairs/{id}/reviews. Long jobs return job IDs and status endpoints. Use scoped authentication, pagination, validation, rate limits and idempotency. Define OpenAPI schemas during implementation.

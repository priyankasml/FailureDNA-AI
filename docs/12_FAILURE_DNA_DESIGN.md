# Failure Dna Design

> Blueprint v0.1 — proposed design, subject to review.

Extract exception class, normalized message, service and relevant stack frames. Remove volatile IDs and timestamps without removing meaningful error codes. Serialize canonical fields and compute SHA-256; retain algorithm version and canonical signature. Scope exact grouping by application. Semantic embeddings retrieve related patterns using cosine similarity; tune thresholds on labeled examples. Similarity is not proof of common root cause. Store evidence, hypotheses, confirmed causes, reproduction outcomes, patches, tests and approvals as Failure DNA. Cross-application retrieval requires explicit permission and sanitized records.

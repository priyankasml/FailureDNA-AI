# System Architecture

> Blueprint v0.1 — proposed design, subject to review.

```mermaid
flowchart TD
 A[Instrumented applications] --> B[Telemetry collector]
 B --> C[Ingestion and storage]
 C --> D[Detection and grouping]
 D --> E[Incident database]
 E --> F[Fingerprint and retrieval]
 F --> G[Evidence based RCA]
 G --> H[Isolated reproduction worker]
 H --> I[Patch and test worker]
 I --> J[Engineer review]
 J --> E
 E --> K[Dashboard API]
 K --> L[React dashboard]
```
Start with a modular backend, not unnecessary microservices. Introduce durable background jobs before expensive investigations. Separate telemetry, metadata and sandbox execution trust boundaries. Architecture is provisional.

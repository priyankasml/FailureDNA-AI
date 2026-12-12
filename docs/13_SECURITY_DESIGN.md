# Security Design

> Blueprint v0.1 — proposed design, subject to review.

Threats include credential leakage, cross-tenant access, malicious telemetry, prompt injection and untrusted source execution. Use scoped credentials, TLS for remote traffic, secret redaction, least privilege, audit trails and retention controls. Treat logs and source as untrusted data, not AI instructions. Sandbox workers must have no production credentials, no host Docker socket, restricted network and resource limits. Docker alone is not a sufficient boundary for arbitrary hostile code; restrict initial reproduction to trusted test applications. No automatic production deployment.

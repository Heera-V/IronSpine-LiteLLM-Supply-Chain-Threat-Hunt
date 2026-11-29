# Investigation diagrams

## Production process relationships

```mermaid
flowchart TD
 A[Gunicorn PID 3060] --> B[Python PID 3061]
 B --> C[Credential access attempts]
 B --> D[Persistence file creation]
 B --> E[Outbound connection]
 F[Suspicious Python PID 3070] --> G[Database connection]
 F --> H[Six suspicious outbound events]
```

PID 3070 is shown separately because its parent relationship has not been established by the evidence used here.

## Root cause chain

```mermaid
flowchart TD
 A[Reported GitHub token theft] --> B[Reported Trivy compromise]
 B --> C[Reported PyPI publishing token theft]
 C --> D[Compromised LiteLLM package]
 D --> E[Simulated dependency update]
 E --> F[Python startup execution]
 F --> G[Trusted Docker deployment]
 G --> H[Production compromise]
 H --> I[Suspected credential abuse and database reconnaissance]
```

Upstream steps are from public reporting; downstream steps are from the simulated investigation.

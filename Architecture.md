```mermaid
flowchart LR
    Client[Tenant app] -->|POST /events with API key| API[Intake API<br/>auth, validation,<br/>idempotency, rate limit]
    API -->|event and outbox row,<br/>one transaction| DB[(Postgres)]
    Relay[Outbox relay] -->|poll outbox| DB
    Relay -->|publish| K1{{Kafka: events}}
    K1 --> FO[Fan-out service]
    FO -->|look up subscriptions,<br/>create deliveries| DB
    FO -->|key = endpoint ID| K2{{Kafka: deliveries}}
    K2 --> W[Delivery workers]
    W -->|check rate limit| Redis[(Redis)]
    W -->|signed HTTP POST,<br/>circuit breaker| Dest[Destination endpoints]
    W -->|update status and attempts| DB
    W -->|on failure, backoff| K3{{Kafka: deliveries-retry}}
    K3 --> W
    W -->|max attempts reached| K4{{Kafka: deliveries-dead}}
    UI[Dashboard] -->|view, replay| Admin[Admin API]
    Admin --> DB
    Admin -->|failed deliveries| AI[AI diagnosis]
    AI --> LLM[LLM API]
    API -.->|metrics, traces| Obs[Prometheus, Grafana, OpenTelemetry]
    FO -.-> Obs
    W -.-> Obs
```
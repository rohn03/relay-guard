PROJECT.md: Webhook Delivery Service
Paste this file at the start of every new AI chat. Update the Decisions and Status sections after every work session.
1. What this project is
   A reliable event delivery service. Apps send events to an intake API, the service delivers them to registered webhook URLs, retries failures with backoff, parks permanent failures in a dead-letter list, and shows everything on a dashboard. An LLM groups failures by likely cause and suggests a fix.
   Owner: Rohan Asabe, backend Java developer. Goal: a portfolio project that proves reliability engineering. It is not a startup product.
2. Tech stack
   • Backend: Java, Spring Boot
   • Messaging: Kafka (intake to delivery workers, retry topics, dead-letter topic)
   • Database: PostgreSQL (events, deliveries, attempts, endpoints)
   • Optional: Redis for rate limiting and locks
   • Front end: plain React or simple HTML and JavaScript
   • AI: one LLM API call for failure diagnosis (last layer)
   • Hosting: Docker, free tier on Render or Railway
3. Architecture
   Flow: Producer app calls POST /events with an idempotency key, the API stores the event and publishes it to Kafka, a delivery worker consumes it and calls the destination URL, the result is stored as an attempt, failures go to retry with backoff, and exhausted events go to the dead-letter topic.
   Delivery states: PENDING, DELIVERED, RETRYING, DEAD.
   Data model (draft)
   Table
   Key fields
   endpoint
   id, url, secret, status
   event
   id, endpoint_id, payload, idempotency_key, created_at
   delivery
   id, event_id, state, attempt_count, next_attempt_at
   attempt
   id, delivery_id, started_at, http_status, duration_ms, error
4. Decisions made
   • At-least-once delivery. Receivers must handle duplicates.
   • Idempotency by unique event ID and idempotency key on intake.
   • Retries use exponential backoff with jitter and a maximum attempt count.
   • Only retryable failures are retried: network errors, timeouts, 408, 429, 5xx. Other 4xx go straight to dead.
   • Every attempt is stored, so the dashboard can show full history.
   • Core logic (retries, state transitions, idempotency) is written by me. AI helps with boilerplate, tests, Docker, and debugging.
5. Build layers
1.  Layer 1: intake API, Kafka, delivery workers, retries, dead-letter, plain dashboard with replay button and a "break the receiver" demo button.
2.  Layer 2: HMAC signing, per-endpoint circuit breakers, crash-recovery test, basic metrics and logs.
3.  Layer 3: AI failure diagnosis on the dashboard.
6. Rules for the AI assistant
   • Work on one class or endpoint at a time.
   • Explain the reasoning, not just the code, so I can defend it in an interview.
   • Do not change decisions in section 4 without asking me.
   • Keep answers short and show only the changed code.
7. Status
   • Done: nothing yet
   • Current task: design the data model and sketch the Kafka flow
   • Next: set up the Spring Boot project and Docker Compose with Kafka and PostgreSQL
   • Open questions: retry schedule values, maximum attempts, how to demo a worker crash
# Relay Guard: Tickets

Rules: one branch per ticket, one PR per ticket, tests with every feature.
Each layer ends with a working, demo-able system.

Note: Layers 1-2 use a single events flow. Layer 3 splits it into
events (what happened) and deliveries (one per subscribed endpoint).

## Layer 1: Core pipeline  (weekend target)

### RG-1 Event entity, status enum, repository
- [ ] EventStatus enum: PENDING, DELIVERED, RETRYING, DEAD
- [ ] Event entity with all fields
- [ ] EventRepository extends JpaRepository
- [ ] App starts and the events table exists

### RG-2 POST /events
- [ ] Request DTO with validation
- [ ] Save as PENDING, publish event ID to Kafka, return 202
- [ ] 400 on invalid input
- [ ] Duplicate event ID creates no second row

### RG-3 Delivery worker
- [ ] Kafka consumer loads the event from Postgres
- [ ] HTTP POST to destination with timeout
- [ ] 2xx marks DELIVERED, otherwise record the attempt
- [ ] Unit tests for success and failure

### RG-4 Retries with backoff
- [ ] Exponential backoff with jitter
- [ ] Attempt count and next retry time stored
- [ ] After max attempts: DEAD and dead-letter topic

### RG-5 Events read API
- [ ] GET /events with status filter and pagination
- [ ] GET /events/{id} with attempt history
- [ ] POST /events/{id}/replay for DEAD events

### RG-6 Dashboard (plain page)
- [ ] Counters: delivered, retrying, dead
- [ ] Events table with colored status
- [ ] Detail panel with attempts
- [ ] Replay button

## Layer 2: Reliability

### RG-7 Transactional outbox
- [ ] Outbox table, written in the same transaction as the event
- [ ] Relay process publishes outbox rows to Kafka
- [ ] Demo: kill the app between save and publish, no event is lost

### RG-8 Safe concurrent workers
- [ ] Claim work with FOR UPDATE SKIP LOCKED (or equivalent)
- [ ] Two workers never deliver the same event at once
- [ ] Idempotency key enforced in the database

### RG-9 Webhook signing
- [ ] HMAC signature header on every delivery
- [ ] Per-endpoint secret, rotation supported
- [ ] Documented receiver verification example

### RG-10 Circuit breaker
- [ ] Stop calling an endpoint that keeps failing
- [ ] Half-open probe and automatic recovery

### RG-11 Flyway migrations
- [ ] Replace ddl-auto=update with versioned SQL

### RG-12 Integration tests and CI
- [ ] Testcontainers for Postgres and Kafka
- [ ] GitHub Actions: build and test on every PR

## Layer 3: Multi-tenancy and scale

### RG-13 Tenants and API keys
- [ ] Tenant table, API keys stored hashed
- [ ] Auth filter on all endpoints
- [ ] A tenant can only see its own data

### RG-14 Endpoints and subscriptions
- [ ] Tenants register multiple destination URLs
- [ ] Subscribe each endpoint to event types
- [ ] CRUD API and validation (https only, no private IPs)

### RG-15 Fan-out service
- [ ] Consume events, look up subscriptions
- [ ] Create one delivery per subscribed endpoint
- [ ] Publish to the deliveries topic

### RG-16 Per-endpoint rate limiting
- [ ] Token bucket in Redis
- [ ] Limited deliveries are delayed, not dropped
- [ ] Configurable per endpoint

### RG-17 Ordering and noisy-neighbor isolation
- [ ] Partition by endpoint ID so one endpoint stays in order
- [ ] Define what retries do to ordering and document it
- [ ] Test: one flooding tenant or dead endpoint does not delay others

## Layer 4: Proof

### RG-18 Metrics
- [ ] Actuator and Prometheus metrics
- [ ] Delivery count, failure count, retry count, latency
- [ ] Grafana dashboard

### RG-19 Tracing and correlation IDs
- [ ] Correlation ID flows API -> Kafka -> worker -> logs
- [ ] OpenTelemetry traces across services

### RG-20 Load test
- [ ] k6 script for intake and end-to-end delivery
- [ ] Record throughput and p50/p99 latency in the README

### RG-21 Chaos tests
- [ ] Kill a worker mid-delivery: no loss, no unsafe duplicates
- [ ] Kill Kafka or Postgres briefly: system recovers
- [ ] Results written up in the README

## Layer 5: AI and ship

### RG-22 AI failure diagnosis
- [ ] Group failed deliveries by likely cause from error responses
- [ ] Show diagnosis in the dashboard detail panel
- [ ] Cache results and set a spending cap on the API key

### RG-23 Deploy and demo
- [ ] Dockerfile and Compose for the full stack
- [ ] Hosted live demo
- [ ] "Break the receiver" button in the demo

### RG-24 Docs
- [ ] README: diagram, how to run, what it proves, test and load results
- [ ] Decision log: why Kafka, at-least-once, backoff policy, ordering choice
- [ ] Known limitations section (be honest)
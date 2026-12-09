# Streams and queues: work that happens after the request

Book link: DDIA chapter 11.

## Two kinds of message broker

| | Task queue (RabbitMQ, SQS, Redis-based job queues, Sidekiq, BullMQ, Celery) | Log (Kafka, Redpanda, Kinesis, Pub/Sub with retention) |
|---|---|---|
| Model | each job goes to one worker and is deleted when done | messages are kept in order on disk; each consumer tracks its own position |
| Pick when | background jobs: send email, resize image, call a slow API, generate a PDF | several systems need the same events, order matters per key, you want to replay history or add new consumers later |
| Order | not guaranteed across workers | guaranteed within a partition (use the entity id as the key) |
| Cost | simple to run | more to run and learn |

Default: a task queue for background work. Add a log only when several consumers need the same event stream or replay is needed.

## Rules for background work

- Move anything slow or unreliable out of the request: emails, image processing, external API calls, reports.
- Every job is safe to run twice (idempotent). Queues deliver at least once.
- Set retries with backoff, a maximum attempt count, and a dead-letter queue that someone watches.
- Watch queue depth and the age of the oldest job. Rising depth is the early warning.

## The dual-write trap and the outbox

Writing to the database and then publishing a message (or updating a cache or search index) from the app is two separate writes. If one fails or they race, the systems disagree for good.
- **Outbox:** in the same database transaction as the business change, insert a row into an outbox table. A separate process reads the outbox and publishes. Nothing is lost and nothing is sent for a rolled-back change.
- **Change data capture (CDC):** read the database's own change log (Debezium, the database's logical replication, the cloud provider's change streams) and publish every change in order. Good for feeding search, cache and analytics without touching app code.

## Event sourcing (only when it fits)

Store every change as an immutable event and derive current state from it. Strong fit for ledgers, audit-heavy domains and undo/history features. Costs: more complex queries, event schema evolution, and deletion of personal data needs planning. Most apps get enough from a normal database plus an audit or ledger table.

## Realtime features

- Keep live connections (WebSockets, server-sent events) on a separate, horizontally scalable layer or a managed realtime service; app servers stay stateless.
- Fan out through a pub/sub layer (Redis pub/sub, NATS, a managed realtime service) so any server can deliver to any connected user.
- Store messages durably first, then push. Clients reconnecting ask "everything after message id N", so ordering and catch-up use ids from one source, not client clocks.

## Stream processing

Use it for live counters, alerting, fraud signals and keeping derived views up to date. Key points:
- Decide whether windows use the time the event happened or the time it arrived; events arrive late.
- Recovery after a crash relies on checkpoints plus idempotent or transactional output. "Exactly once" in practice means "effects applied once", achieved by deduplicating.

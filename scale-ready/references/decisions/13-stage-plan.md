# Staged growth plan

Book link: DDIA chapter 1 (describe load, measure percentiles, rethink at each order of magnitude), with the later chapters for each step.

Each stage is entered because a **measured signal** says so, not because a user count was reached. The user counts are only rough labels to help non-engineers picture the stage.

## Stage 0: launch (rough label: up to a few thousand daily users)

- One managed relational database with automated daily backups and point-in-time recovery; one restore tested.
- Stateless app servers (or a serverless platform) behind HTTPS; files in object storage behind a CDN.
- Transactions, unique constraints and idempotency keys for money, stock and bookings (`07`, `08`).
- Migrations in version control, expand-then-contract habit (`04`).
- Error tracking, uptime check, and dashboards for p95 latency, error rate, database CPU, connections and disk.
- A task queue as soon as anything slow happens in a request (email, image processing, external APIs).

## Stage 1: steady growth

Move here when any of these hold at the busiest hour:
- p95 latency of a hot path above its target and the database is the slow part
- database CPU regularly above about 60 to 70 percent at peak
- connection count near the limit (add a connection pooler such as PgBouncer first)
- reports or exports visibly slow down the app

Add, in this order, stopping when the signal clears:
1. Fix queries and indexes (look at the slowest queries by total time).
2. Connection pooling.
3. Scale up the database machine.
4. A read replica for reports, listings and feeds, with read-your-own-writes on the primary (`05`).
5. A cache for the specific slow reads (`12`).

## Stage 2: heavier load

Signals:
- the read replica is busy and lag is rising (seconds behind at peak)
- search queries are a large share of database load or users need typo-tolerant, faceted search
- analytics queries take minutes or need history the main database should not keep
- several systems need the same events, or the outbox is growing complicated

Add:
- dedicated search index fed by outbox or change data capture (`03`, `12`)
- analytics store (column-oriented) fed by ELT or change data capture (`03`, `10`)
- more replicas; regional read replicas if users are far away (`05`)
- a log-based broker if several consumers need ordered, replayable events (`11`)
- archive old, rarely read data to cheaper storage

## Stage 3: past one primary

Signals:
- write load near the limit of the largest practical primary after all tuning
- the biggest table's size makes backups, restores, index builds or vacuum take too long for the recovery target
- one tenant or feature dominates load and hurts others

Add:
- split separate workloads into separate databases first (for example chat messages apart from billing)
- partition the hottest data by its access key (tenant, user, conversation) using built-in or managed partitioning (`06`)
- hot-key handling for celebrity or viral items (`06`)

## Stage 4: global

Signals:
- users on another continent consistently above latency targets even with CDN and read replicas
- data residency rules require data to stay in specific regions
- an outage of one whole region is unacceptable for the business

Add:
- region-pinned data (each tenant or user lives in one home region) before any multi-region write setup
- multi-leader or a distributed SQL database only where writes must happen in several regions, with a conflict plan (`05`, `09`)

## Do not build yet (put these in every plan that does not need them)

Microservices, Kubernetes, sharding, multi-region writes, Kafka, a separate search cluster, event sourcing, a data lake. Each one has a trigger above; until it fires, it costs more than it saves.

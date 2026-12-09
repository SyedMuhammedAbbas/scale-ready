# Test run 02 (re-run on updated skill): fitness tracker (scale-ready)

Files loaded fresh this run: SKILL.md, references/question-bank.md, references/output-template.md, references/examples/chat-app.md (the closer example: write-heavy, many small events), decisions/01-foundations, 02-data-model, 03-storage-and-analytics, 04-schema-evolution, 05-replication, 06-partitioning, 08-distributed-faults, 10-batch, 11-streams-and-queues, 12-derived-data, 13-stage-plan.
Not loaded (no trigger): 07-transactions (no money, stock, seats, counters), 09-consistency-consensus (no locks, leader jobs, one-winner decisions), examples/booking-app.md.

## Step 0: look before asking

No project folder, description only. From the description: Flutter app, backend not chosen, three developers who know Node and Postgres, health data, UK and EU users, a gym chain customer needs EU-only data, 2-year retention, deletion on request, 2,000 pilot users, 150,000 target in 18 months, watch uploads every minute for about 14 hours a day.

## Interview

### Round 1: the app (confirm, no questions needed)

The description answers 1.1, 1.3 (new project, backend open) and 1.4 (team). Per the skill, round 1 is a one-to-two line confirmation:

"Here is how I read it: a Flutter app where watches send a minute-by-minute batch of heart rate and steps, users see daily and weekly charts, and coaches see their clients' trends; new project, three Node and Postgres developers. Tell me if any of that is wrong; otherwise I carry on."

Answer used: none given, treated as confirmed.

### Round 2: size and shape

Skipped as answered: 2.1 (2,000 now, 150,000 in 18 months), 2.3 (write-heavy: constant uploads, occasional chart views), and parts of the telemetry question (every minute, 14 hours a day, 2-year retention).

Questions as shown to the user:

1. When is the busiest time, and how much busier than normal? For example, do most people open charts in the morning and evening, and will a big gym chain onboard all members in one day? Not sure? I'll assume evenings and mornings, about 8x normal for chart viewing, and a flat day for uploads (watches upload on a timer, so up to 2x).
2. About the watch data, only the missing parts: how big is each reading and how many readings per minute (for example one heart rate reading every 5 seconds plus a step count)? Does the data reach you through the phone app or through the watch maker's cloud (Apple, Google, Garmin)? For the 2 years you must keep, do you need every raw reading, or can older data be kept as summaries (for example per hour and per day)? Not sure? I'll assume 12 heart rate readings and 1 step count a minute, uploaded by your phone app, and raw detail for 90 days then summaries.
3. Is this how the data connects? A user wears one or more watches; each watch sends minute batches; a coach is linked to 20 to 50 users; users and coaches belong to an organisation such as a gym chain. Not sure? I'll assume yes.
4. Do people upload files, photos, audio or video? Not sure? I'll assume small profile images only.
5. How fast should the charts feel? Not sure? I'll assume under half a second at p95 (the slowest 5 percent of requests).

Answers used: none given for 1 to 5.
- 1: default applied.
- 2: defaults applied for the missing parts: 12 readings plus 1 step count a minute, phone app uploads. The raw-versus-summary default (raw 90 days, summaries after) is overridden: the person said the data "must be kept for 2 years" and a gym customer is involved, so I plan full detail for 2 years and show the saving if only summaries are needed after 90 days (see Load estimate).
- 3, 4, 5: defaults applied.

### Round 3: risk questions (triggered: reports and dashboards, uptime, data loss, budget, multi-tenant from the gym chain customer)

Already answered, so skipped: regions and residency (UK and EU, data stays in the EU), compliance (health data, deletion on request; the residency of backups, logs and error tracking follows from it). Not triggered: payments, bookings, unique slots, numbered documents, payouts, realtime, search, offline. Integrations question dropped to stay within 5 questions; default used and listed below.

Questions as shown to the user:

1. For the coach dashboard and weekly charts, how fresh must the numbers be? Not sure? I'll assume a few minutes old is fine and daily totals can lag by an hour.
2. What happens if the app is down for 10 minutes? For a day? Not sure? I'll assume 10 minutes is an annoyance and a day is a real problem.
3. How much recent data could you afford to lose in a bad failure: none, a few seconds, an hour? Not sure? I'll assume a few seconds on the server (the phone keeps anything not yet confirmed).
4. What can you spend per month on hosting today? This looks like a paid product for gym chains, so a realistic figure matters. Not sure? I'll assume I cannot say, and I will show what the data volume implies.
5. For the gym chain: do separate organisations (gyms, chains, franchises) each have their own members and coaches, and is any one very large, or does anyone manage many organisations? Not sure? I'll assume yes, a few organisations, one possibly 10 to 30 percent of all users, no cross-organisation managers yet.

Answers used: none given for 1 to 5.
- 1: default applied.
- 2: default applied.
- 3: default applied, RPO a few seconds.
- 4: default of "under 50 USD" not used (the skill says to ask for a paid B2B product and to say so when the data volume needs more). Budget unknown. At pilot size the readings alone are about 73 GB a year (below), which already pushes past the smallest hosting tiers. No prices stated; check the provider's calculator.
- 5: default "yes, all small" overridden by the gym chain evidence.

Skipped question and default used: integrations (assume push notifications and email only, no payments, no vendor cloud).

Rounds asked: 3 (round 1 was a confirmation only, rounds 2 and 3 had 5 questions each).

## Step 2: numbers (all estimates, correct me)

Assumptions: 80 percent of users wear the watch and sync on a given day (devices upload whether or not the app is opened, so the 10 to 20 percent consumer figure applies only to chart viewing); 14 hours a day worn, so 14 x 60 = 840 batches per user per day; one row per batch, about 150 bytes including overhead and index (rough guide; measure in the pilot).

Uploads at target (150,000 users):
- 150,000 x 0.8 = 120,000 x 840 = 100.8 million batches a day. / 86,400 = about 1,170 a second average. Peak factor 2 for timer-driven devices = about 2,300 a second. If uploads cluster in the 16 waking hours the peak is closer to 3,500 a second. Planning range: 2,300 to 3,500 inserts a second.
- Size: 100.8 million x 150 B = about 15 GB a day, about 5.5 TB a year, about 11 TB over 2 years before compression.
- If the same batch were stored as JSON text near the 1 KB the question bank suggests for a reading, it would be about 7 times bigger (about 100 GB a day), which is why the plan packs the readings.
- With the raw-90-days then summaries default instead: 100.8 million x 90 x 150 B = about 1.4 TB of raw readings, plus hourly rollups of about 1.5 billion rows over 2 years (about 60 GB at about 40 B a row, rough). That is the main cost lever if full detail is not required.

Uploads at pilot (2,000 users): 1,600 x 840 = 1.34 million batches a day = about 16 a second average, about 31 to 47 at peak. Size about 0.2 GB a day, about 73 GB a year.

Reads at target (chart viewing, bank rule of 20 percent active and about 25 requests a visit): 30,000 x 25 = 750,000 a day = about 9 a second average; x 8 = about 70 a second at peak. Coaches: about 3,000 (150,000 / 50) x about 40 requests = 120,000 a day, negligible. Roughly 97 percent of traffic is writes: a write-heavy time-series workload. No realtime connections.

Pilot traffic (about 47 requests a second at most) is well within one managed Postgres and a simple app server. The thing to design for from day one is data size and retention, not speed.

## Step 3: decisions (reasoning in short)

- Data model: relational (Postgres) for users, organisations, coach links, devices; readings are a time-series table in the same database, one packed row per minute batch. No separate time-series database yet (03: only when measured writes outgrow Postgres).
- Partitioning: normally "not yet". The guardrail allows a day-one exception when it is cheap now, costly later and the arithmetic already shows the need. Here 11 TB at target does, so time partitioning of the readings table is built from day one (retention then means dropping old partitions) with `user_id` leading every key so a later split by user is a copy, not a rewrite. Sharding across machines stays in the later list.
- Replication: managed single leader with a standby in another EU zone; async is acceptable because the phone keeps unsent batches (RPO a few seconds). Read replica at Stage 1.
- Faults (08): retry storm after outages handled by jitter, capped upload chunks, per-client rate limits and dedupe on (user, device, batch time).
- Batch (10): rollups, drift checks and the deletion job are re-runnable jobs.
- Queues (11): task queue; no Kafka.
- Derived data (12): rollups, caches and the cold archive are derived; deletion must reach all of them; backups age out on a stated schedule.
- Backend choice: a Node API (the team's skill) in front of Postgres, not the Flutter app talking to the database directly. If you later pick a backend-as-a-service where the app talks to the database, every table needs row-level security and uploads, coach access and deletion must run in server functions, never in the client.

# FitPulse (working name): data and scaling plan

## In short
- Build on one managed Postgres in an EU region, with the readings table split by time from day one; one row per user per minute batch with a unique key, so retries never store anything twice.
- The big risk is size, not speed: about 11 TB over 2 years at 150,000 users (estimate), versus about 1.4 TB if raw detail is only needed for 90 days. Settle that question early; it is the main cost lever.
- The second risk is health data: everything stays in the EU (backups, logs, error tracking), coach access needs consent plus an access log, and deletion must reach every copy.
- First thing to add when growth comes: a read replica for charts and the coach dashboard, then cold EU storage for old readings.
- Compliance notes here are engineering guidance, not legal advice; check with a data protection adviser.

## What we know (and what we assumed)
| Item | Answer | Source |
|---|---|---|
| What the app does | Syncs heart rate and steps from smartwatches every minute, daily and weekly charts, coach dashboard of client trends | told |
| Daily users now / in 2 years | 2,000 pilot; 150,000 in 18 months; 80 percent of users upload on a given day, 20 percent open the app | told for totals; percentages assumed |
| Busiest time and peak factor | Uploads: 2x average (3,500 a second at most); chart viewing: 8x, mornings and evenings | assumed |
| Reads vs writes | about 97 percent writes (uploads), reads are chart and dashboard views | told (uploads each minute) and computed |
| Main data and how it connects | Organisation has users and coaches; coach linked to 20 to 50 users; user has devices; device sends minute batches | assumed (confirmed by default) |
| Detail per minute | 12 heart rate readings and 1 step count, uploaded via the phone app | assumed |
| Retention | 2 years, full detail | told (2 years); full detail assumed |
| Files and media | small profile images only | assumed |
| Money / stock / bookings | none | assumed (not mentioned) |
| Realtime, search, reports, regions | no realtime; no search; trend charts and coach dashboard, minutes of delay is fine; UK and EU users, data stays in the EU | told for regions; rest assumed |
| Compliance | health data; deletion on request | told |
| Team and budget | three developers who know Node and Postgres; budget unknown | told for team; budget not given |
| Uptime and data loss | 10 minutes of downtime is an annoyance; lose at most a few seconds on the server | assumed |
| Organisations | a few, one possibly 10 to 30 percent of users; no cross-organisation managers | assumed |
| Integrations | push notifications and email only | assumed (question skipped) |

Assumptions to check:
1. Sample rate 12 heart rate readings plus 1 step count a minute; if the watch sends one per second storage is about 5 times bigger.
2. Full detail for 2 years; if summaries after 90 days are enough, about 11 TB becomes about 1.5 TB.
3. The phone keeps unsent data until the server confirms it and can re-send; this is what makes a few seconds of server data loss acceptable.
4. 80 percent of users upload on a given day; about 150 bytes per stored batch row (measure in the pilot).
5. Budget is unknown and likely above the smallest hosting tiers; no prices stated.
6. UK users' data in an EU region and the gym chain's contract terms need a legal check.

## Load estimate
Estimates, correct me: 150,000 x 80 percent x 840 batches = 100.8 million a day = about 1,170 a second average, about 2,300 to 3,500 inserts a second at peak. Reads about 70 a second at peak. Data about 15 GB a day, about 11 TB over 2 years (pilot: about 73 GB a year). No realtime connections.

## Recommended setup (today)
| Piece | Choice | Why (for this app) | Trade-off | Revisit when | Book chapter |
|---|---|---|---|---|---|
| Main database | Managed Postgres in an EU region, standby in a second EU zone, daily backups plus point-in-time recovery | the team knows Postgres; linked data (users, coaches, organisations); pilot is about 47 inserts a second at most | single primary is the write limit | primary CPU above 60 to 70 percent at peak, or restore time above the recovery target | ch 2, 3 |
| Data model | relational tables for accounts and links; one `reading_batches` table, one packed row per user per minute (12 readings in an array plus steps) | 100 million rows a day instead of 1.3 billion; charts read ranges, not single readings | single readings are harder to query | per-reading analysis is needed | ch 2 |
| Files and media | EU object storage for profile images | none needed beyond that | none | exports or photos appear | ch 2 |
| Background work | task queue (for example BullMQ on Redis or the platform's queue) for rollup repair, deletion, notifications | slow work stays out of upload requests | one more thing to monitor | queue depth or oldest job age rises | ch 11 |
| Cache | none yet | charts read one user's indexed rows or small rollups | n/a | chart p95 above 500 ms with the database as the cause | ch 12 |
| Search | none | no need | n/a | finding clients by name at large scale: Postgres trigram first | ch 3 |
| Reports and analytics | hourly and daily rollup tables kept current by a re-runnable job; coach dashboard reads daily rollups; weekly chart reads hourly rollups; today's chart reads the user's recent raw rows | charts never scan raw minutes across weeks | rollups lag by minutes | rollup job cannot keep up, or heavy analysis is needed: column-store copy in the EU | ch 3, 10 |
| Realtime | none | coaches look at trends | no live view | a live workout feature is requested | ch 11 |
| Replication and failover | managed single leader with automatic failover to the standby in another EU zone; async | a few seconds of loss is tolerable because phones re-send; test failover before launch | last seconds may be lost | Stage 1: read replica for charts and dashboards | ch 5 |
| Partitioning | time partitions on `reading_batches` from day one (day-one exception: cheap now, costly later, and 11 TB at target is already shown by the arithmetic); `user_id` first in keys, `org_id` on accounts; no multi-machine split | old data is compressed, moved or dropped by partition; keys allow a later split by user | many partitions to manage | Stage 3 signals | ch 6 |

## Data model sketch
- `organisations(id, name)`: tenant. A gym chain is one organisation.
- `users(id, org_id, email UNIQUE, role[member|coach|admin], created_at, deleted_at)`
- `coach_clients(coach_id, client_id, org_id, consent_granted_at, consent_revoked_at)`; UNIQUE (coach_id, client_id).
- `devices(id, user_id, vendor, vendor_device_id)`; UNIQUE (user_id, vendor, vendor_device_id).
- `reading_batches(user_id, device_id, batch_start_utc, hr_samples smallint[12], steps int, received_at)`; PRIMARY KEY (user_id, device_id, batch_start_utc); partitioned by `batch_start_utc`.
- `rollup_hourly(user_id, hour_utc, hr_min, hr_avg, hr_max, steps)`; PRIMARY KEY (user_id, hour_utc).
- `rollup_daily(user_id, day_utc, ...)`; PRIMARY KEY (user_id, day_utc).
- `access_log(actor_id, subject_user_id, action, at)`: append only; coach reads, admin reads, exports, deletions.
- `deletion_requests(id, user_id, requested_at, status, completed_at)`.
Unique constraints: email, device per user, one batch per (user, device, start time), one coach-client link. Owner key: `user_id` everywhere; tenant key: `org_id`.

## Rules that keep data correct
| Action | What can race | Guard |
|---|---|---|
| Batch upload | phone retries, duplicate or late or out of order, retry storm after an outage | batch natural key is the primary key; insert with "ignore on conflict"; a duplicate returns success so the phone stops retrying (idempotency, ch 8); phone uploads backlog in capped chunks with jitter; server rate-limits per user and answers 429 or 503 with a retry-after |
| Late data | rollups already computed | accept within a sane window (not in the future, not older than 30 days); mark the touched hours dirty; the rollup job recomputes them from raw rows (re-runnable, ch 10) |
| Ordering | clock drift on watches and phones | batch time is the sensor's time (needed for charts) and never decides who wins; `received_at` is the server's time |
| Coach access | coach reads someone without consent, or changes an id in a URL | server-side check on every request for an active consented `coach_clients` row in the same organisation; every coach read goes to `access_log` |
| Sign-up | two sign-ups with one email | UNIQUE constraint in the database |
| Account deletion | derived copies and backups | one re-runnable job: targeted delete by user key in `reading_batches` (in batches), both rollups, `coach_clients`, `devices`, images, caches, queued jobs; record completion; backups age out on a stated schedule written in the privacy notice; if deletion volume grows, per-user encryption keys that are destroyed on deletion |
| Consent withdrawn | coach keeps seeing data | revoking consent stops dashboard reads in the same transaction |

## Changing things safely
- Migrations in version control and run by the deploy pipeline; expand then contract for renames and type changes; tested on a production-size copy.
- Backfills in small batches in a background job; indexes built concurrently; next partitions created ahead of time with an alert if one is missing.
- Mobile apps stay on old versions for months: version the upload API (`/v1/batches`), add only optional fields, never change a field's meaning, and give the packed readings format a version number so a new sample rate or metric (for example blood oxygen) does not break old rows.
- Update only changed fields; do not write whole records back.

## Growth plan
| Stage | Add | Signal that says "now" (measured) |
|---|---|---|
| 0 launch (pilot, 2,000 users) | managed EU Postgres with standby, time partitions, rollups, point-in-time recovery plus one tested restore, idempotent upload, access log, deletion job, task queue, error tracking and dashboards (EU hosted) | launch |
| 1 | fix slow queries and indexes; connection pooler (PgBouncer); compress older partitions; scale up; read replica for charts and coach dashboard (a user's own latest data read from the primary) | chart or dashboard p95 above 500 ms with the database as the cause; primary CPU above 60 to 70 percent at peak; connections near the limit; disk growing faster than the plan |
| 2 | move readings older than a set age from the primary to compressed cold EU storage (Parquet plus DuckDB for batch queries); column-store analytics copy in the EU if heavy analysis is needed; log-based broker only if several systems need the upload events | primary disk above the planned size; rollup or analysis queries take minutes; several consumers want events |
| 3+ | separate databases for separate workloads (readings apart from accounts); partition by user across machines using managed partitioning in an EU region | write latency rising with table size after Stages 1 and 2; restore time above the recovery target; one organisation dominating load |

At target the arithmetic suggests Stage 2 is likely before 150,000 users and Stage 3 is possible. Re-measure at 10,000, 30,000 and 100,000 users.

## What can go wrong and what happens then
| Failure | Effect on users | Plan |
|---|---|---|
| Database primary dies | uploads fail a few minutes; charts unavailable | automatic failover to the standby in another EU zone; phones keep unsent batches and retry with backoff and jitter; at most the last few seconds of server data lost, and phones re-send unconfirmed data |
| A request is retried / a batch arrives twice | none visible | natural-key primary key with "ignore on conflict"; duplicate returns success |
| After an outage thousands of phones upload at once | slowdown becomes outage | jitter, capped chunks, per-user rate limit, 429 or 503 with retry-after |
| External provider (push, email) slow or down | late notifications | timeouts above measured p99, retries with backoff in the queue; uploads and charts do not depend on them |
| Traffic spike (a gym chain onboards everyone in one day) | slow charts, upload backlog | stateless app servers scaled out, onboarding in waves, upload rate limits, watch primary CPU |
| Bad deploy or bad migration | rejected or wrong data | staged rollout, rollback, expand then contract, point-in-time recovery ready |
| Data deleted by mistake | lost history | point-in-time recovery; short grace period before final account deletion; deletion job logs what it removed |
| Coach sees data they should not | privacy breach | server-side consent check every read; access log reviewed; alert on unusual coach read volume |
| Rollup job behind or buggy | stale or wrong charts | re-runnable from raw; daily comparison of rollup totals with raw on a sample; alert on drift |
| Backups or logs leave the EU | breaks the gym chain's requirement | all replicas, backups, logs, error tracking and analytics tools set to EU regions, in a launch checklist |

## Backups and recovery
- Daily automated backups plus point-in-time recovery, in the EU, stored in a different account or on a different machine than the database (ideally a different provider that also offers an EU region); a dump on the same server is not a backup. Kept for a stated period (for example 30 days, chosen with the data protection adviser); deletion requests do not touch backups until they age out, and the privacy notice says so.
- RPO: a few seconds on the server; the phone holds anything unconfirmed.
- RTO: assumed under one hour. Restore time grows with data size; at multi-TB scale it may exceed an hour, which is a Stage 3 signal.
- Restore last tested: never (nothing exists yet). Do one restore into a scratch project before launch and repeat it at each 10x of data.

## What to watch
1. Upload p95 and p99 latency (alert if p95 above 500 ms) and error rate (alert above 1 percent).
2. Inserts a second and duplicate rate (a rising duplicate rate means too many retries).
3. Primary CPU (alert above 60 percent for 15 minutes), connections (above 80 percent of the limit), disk used and days until full.
4. Replication lag once a replica exists (alert above 10 seconds).
5. Queue depth and age of the oldest job (alert above 15 minutes); dead-letter queue not empty.
6. Chart and coach dashboard p95 (alert above 500 ms).
7. Rollup freshness (alert if more than 2 hours behind) and rollup versus raw drift.
8. Deletion requests older than the promised deadline; next partition exists.

## Not now
- Sharding by user across machines: when the Stage 3 signals fire.
- Kafka or any log broker: when several systems need the same ordered upload events.
- A separate time-series database or data lake: when measured writes or retention outgrow Postgres, partitioning and cold storage.
- Multi-region writes: not needed; everything stays in the EU.
- Microservices and Kubernetes: three developers and one main service.
- WebSockets and live heart rate: when a live feature is requested.
- A dedicated search cluster: no search need.
- Per-user encryption keys for deletion: if deletion volume or backup retention becomes a problem.

## This week
1. Create the managed EU Postgres with a standby, confirm that backups, logs and error tracking are EU too, and create `reading_batches` with the natural primary key and time partitioning; write a test that uploading the same batch twice stores one row.
2. Store real pilot batches for a week; measure real bytes per batch and the real sample rate; settle with the gym customer whether raw detail is needed for 2 years or only summaries after 90 days; update this plan.
3. Turn on point-in-time recovery and do one restore into a scratch project; build the coach consent check, the access log and the deletion job before any coach sees real data.

## Further reading
Designing Data-Intensive Applications by Martin Kleppmann: chapter 1 (load, percentiles, growth steps), 2 and 3 (data model, storage, analytics), 4 (schema change), 5 (replication), 6 (partitioning), 8 (retries, clocks), 10 to 12 (batch jobs, queues, derived data and responsible data use).

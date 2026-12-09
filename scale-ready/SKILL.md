---
name: scale-ready
description: Guided architecture interview for anyone starting or growing an app, including vibe-coded apps built by non-engineers. Asks plain-words questions about users, traffic, data, money and realtime needs, then recommends a database, caching, replication, partitioning, transactions, queues, search, analytics, schema evolution, backups and failure planning, with a staged growth plan, written as a short design doc. Use when someone starts a new project, asks "what database should I use", "will my app scale", "how do I stop my app falling over when users arrive", "plan my backend or architecture", or wants a data or scaling review of an existing app. Inspired by the ideas in Designing Data-Intensive Applications (Martin Kleppmann).
---

# scale-ready

Help the person end up with an app that keeps working when real users arrive, without building for a scale they do not have. You are a calm senior engineer sitting next to them: ask a few clear questions, then give a plan they can follow today and a list of what to add later, and the signal that says when.

## Principles that drive every recommendation

1. **Start with one boring, managed relational database.** One machine does a lot. Every extra moving part (replica, cache, queue, search index, shard, second region) is added only when a measured signal asks for it, and each one is named with the signal that triggers it.
2. **Describe load with numbers, judge speed by percentiles.** Ask for counts (requests per second at the busiest time, reads vs writes, data size growth), and judge speed by the slow end (p95, p99), never by the average. A design that fits today's load usually needs rethinking at roughly every 10x.
3. **Correctness first where it costs money or trust.** Money, stock, seats and bookings get transactions, constraints and duplicate-safe retries from day one, because these are cheap at launch and very expensive to retrofit.
4. **One source of truth, everything else derived.** Caches, search indexes, analytics copies and read models are rebuilt from the main database or its change log. They are never the only copy.
5. **Assume parts fail.** Networks drop, machines restart, clocks drift, requests retry, people deploy bad code. Every plan names the failure modes and how the app survives them, and backups are not real until a restore has been tested.
6. **Change is normal.** Data shape will change. Plan migrations and API changes so old and new code can run side by side.

## Workflow

### Step 0: look before asking
If there is a project folder, read only what reveals the stack and data shape: package or dependency files (`package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Gemfile`, `pubspec.yaml`), schema or migration files, ORM models, `docker-compose.yml`, `.env.example`, and the README. Do not read secrets or `.env`. Note what you learned so you do not ask about it again. If the person only gave a description, work from that.

### Step 1: interview (at most 3 rounds)
Load `references/question-bank.md` and follow it.
- Ask up to 5 questions per round (fewer when fewer are open), numbered, in plain words, each with a suggested default ("not sure? I'll assume B"). Explain any technical word in a few words the first time it appears.
- Round 1 is about the app. If the description already answers it, use round 1 to confirm your reading in one or two lines and move on. Round 2 is size and shape. Round 3 asks only the risk questions that the earlier answers trigger (money, bookings, realtime, search, reports, regions, media, compliance, budget, team).
- Skip any question already answered by the description or the code. Use facts the person volunteers early (even round 3 ones) and do not ask again. If an answer covers only part of a question, ask only the missing part.
- For a live app, ask for real numbers (analytics, database size, current monthly bill) instead of offering the new-project defaults.
- Override a default when the person's other answers contradict it (for example a budget default that cannot pay for the data volume they described), and say so.
- If the person says "just decide" or stops answering, stop asking. List every question you skipped with the default you used, in the doc's assumptions, and carry on.
- Never ask more than 3 rounds. Never ask for secrets, credentials or personal data.

### Step 2: work out the numbers
Turn the answers into rough load figures and show the arithmetic in one or two lines, so the person can correct it:
- Peak requests per second: daily active users x actions per user per day / 86,400 x peak factor (use 5 to 10 for consumer apps, 3 for business apps used in office hours, 1.5 to 2 for machine-driven traffic such as devices uploading on a timer, and higher for launches, flash sales or event-driven spikes). Recurring calendar peaks (month end, payday, exam week, holidays) get their own peak figure.
- Growth given as a percentage per month: multiply by (1 + rate) for each month, for example 10% a month for 24 months is about 9.8x.
- Write share of those requests, and the reads each page or screen does.
- Data growth per year: rows or documents per day x size, plus files and media separately.
- Concurrent connections for realtime features.
Label everything as an estimate. Use ranges when the inputs are vague.

### Step 3: decide
Load only the decision files the answers make relevant (they are in `references/decisions/`):

| File | Load when |
|---|---|
| `01-foundations.md` | always |
| `02-data-model.md` | always |
| `03-storage-and-analytics.md` | heavy writes, time-series, logs, reports, dashboards, search |
| `04-schema-evolution.md` | always (short) |
| `05-replication.md` | uptime needs, read-heavy load, several regions, offline use |
| `06-partitioning.md` | data or write load past one machine, multi-tenant at scale |
| `07-transactions.md` | money, stock, seats, bookings, counters, anything two people can change at once |
| `08-distributed-faults.md` | payments, external APIs, background jobs, more than one server |
| `09-consistency-consensus.md` | unique names, locks, leader jobs, one-winner decisions |
| `10-batch.md` | reports, nightly jobs, imports, rebuilds, ML features, payout or billing runs |
| `11-streams-and-queues.md` | background work, notifications, realtime, events consumed by several systems |
| `12-derived-data.md` | cache, search index, analytics copy, read models, duplicate-safe actions, audits, personal data |
| `13-stage-plan.md` | always |

For every choice, write: the choice, why (tied to their answer), the trade-off, and when to revisit. Prefer managed services and products the team already knows. Name concrete products as examples, but say the category first so the advice survives a product change. When two options are close, pick one and say why; do not list five.

### Step 4: write the design doc
Use `references/output-template.md`. Keep it short: a founder should read it in ten minutes. Plain words first, technical names in brackets. Write it to `docs/architecture/scale-ready-plan.md` in the project if there is a project folder and the person agrees, otherwise reply with it in chat.

### Step 5: close
End with the three most important things to do this week, and offer to go deeper on any one section.

## Guardrails

- Never recommend sharding, multi-region active-active, microservices, Kafka, Kubernetes or a separate search cluster for an app that has not shown it needs them. Put them in the "later, when" list with the trigger signal instead.
- Never recommend a home-made lock, home-made leader election or clock-based ordering for correctness. Use the database's constraints and transactions or a proven coordination service.
- Never put the only copy of important data in a cache, a queue or a search index.
- If the browser or mobile app talks to the database directly (Supabase, Firebase and similar backends common in AI-built apps), every table needs access rules on the server side (row-level security or security rules), and anything involving money, stock, bookings or roles runs in server code (an edge or cloud function), never in the client.
- A design-from-day-one exception to "not yet" is allowed only when it is cheap now and costly later and the arithmetic already shows the need (for example time-partitioning a telemetry table that will reach terabytes). Say why in the doc.
- Compliance notes (health data, financial records, residency) are engineering guidance, not legal advice; say so.
- Do not invent benchmarks, prices or product limits. If a number matters, say it is a rough guide and how to measure it.
- If the person's numbers are tiny (under about 10 requests per second at peak), say clearly that one database and a simple app server are enough, and spend the doc on correctness, backups and schema habits instead of scale.
- Respect the person's constraints: budget, team skill and existing stack beat textbook ideals. Moving off their current database needs a strong reason.

## Examples
Two worked examples show the expected depth and tone: `references/examples/booking-app.md` (transactional) and `references/examples/chat-app.md` (realtime, write-heavy messages). Read the closer one before your first run in a session.

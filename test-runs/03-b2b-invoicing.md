# Test run 03: B2B invoicing and expense app (re-run on updated skill)

Skill under test: scale-ready (updated version). Fresh reads: SKILL.md, references/question-bank.md, references/output-template.md, references/examples/booking-app.md, references/decisions/01 to 08, 10, 11, 12, 13. Not loaded: 09 (no leader jobs or locks beyond the database), examples/chat-app.md. No project folder exists, so Step 0 was skipped and I worked from the description.

Project description: "Small team tool: a B2B invoicing and expense app for small businesses. Each business has its own workspace, users, invoices, expenses and a monthly profit report. Built with Django and Postgres on a single VPS, live for 8 months."

## Already answered (skipped)
1.1 what it does, 1.3 live and stack, most of 2.4 data. Per the updated skill, facts volunteered early (gapless invoice numbers, same-VPS nightly backup) are used and not re-asked.

## Round 1: confirm the app (description answers it, so confirmation only)

Shown to the user:
1. I read it as: small businesses create and send invoices, record expenses, and open a monthly profit report; two Django developers run it on one VPS with Postgres. Right? The three most common actions I assume are issue an invoice, record an expense, open the monthly report.
2. How comfortable is the team running databases and servers themselves? Not sure? I'll assume comfortable with Django and SQL, not with running replication or failover.

Answers used: team is "two Django developers" (told). Q1 not answered: confirmed by default. Q2 database comfort not answered: default assumed.

## Round 2: size and shape (live app, so real numbers requested)

Shown to the user:
1. How many businesses and users per business today, and how many do you expect in 1 to 2 years? Any big customers joining?
2. When is it busiest and by how much? Any calendar peaks (month end, month start)?
3. Of what people do on a visit, how much is reading vs adding or changing things? Not sure? I'll assume 85% reading.
4. Real numbers if you have them: database size on disk, number of invoices and expenses rows, current monthly hosting bill, the slowest pages. Not sure? I'll estimate from the answers above.
5. Do people upload receipts or PDFs? How big and how many? Not sure? I'll assume small images and PDFs.

Answers used:
- Q1: "1,200 businesses, average 4 users each, growing about 10% a month. Two big accountancy firms are joining with about 3,000 client businesses each."
- Q2: "The app feels slow on the 1st of each month." No factor given; assumed 10x a normal peak hour as its own calendar peak figure.
- Q3: no answer; assumed 85% reads.
- Q4: partly answered: monthly report takes 40 seconds for the largest businesses; backup is a nightly dump copied to the same VPS. Database size, row counts and hosting bill not given; assumed (see doc).
- Q5: no answer; assumed small receipts and PDFs.

User then said: "just decide the rest."

## Round 3: not asked
Per the skill, stop asking and list every skipped question with the default used (this list is also in the doc's assumptions):

| Skipped question | Default used |
|---|---|
| Does money move inside the app? | No; the app records invoices and expenses only. |
| Anything else unique? | Email per user, invoice number per business. |
| Report freshness | Up to an hour old for the current month, exact once the month is closed. |
| Very large customers or partners | Yes: the two firms manage thousands of businesses each; they need a parent firm level with explicit cross-business permissions. |
| Downtime tolerance | 10 minutes an annoyance, a day serious. |
| Acceptable data loss | A few minutes at most; none for issued invoices. |
| Compliance and retention | Financial and personal data; invoices kept for the legal retention period (unknown, ask an accountant). Engineering guidance only, not legal advice. |
| Budget (paid B2B, so ask) | About 150 to 300 USD a month; the 50 USD default overridden because the data and two paying firms need managed Postgres and backups. |
| Integrations | Email sending and invoice PDF generation. |
| Regions | One region near most users, no residency rule. |
| Real DB size, row counts, hosting bill | Estimated from the arithmetic below. |

---

# Final design doc

# Invoicing and expenses app: data and scaling plan

## In short

- Keep Django and Postgres. Do not rewrite anything. The app is small in data terms (tens of millions of rows after two years) and the problems are specific, not general scale.
- Fix three things before the two accountancy firms go live, in this order: (1) real backups (today a VPS failure loses everything and a bad day loses up to 24 hours), (2) the monthly report (40 seconds is a query and design problem, solved with indexes and a precomputed summary, not with a bigger server), (3) the gapless invoice number rule, enforced by the database.
- Move the database off the app's VPS to managed Postgres with point-in-time recovery, and run reports and emails in a background worker.
- First thing to add when growth comes: a read replica for reports, once the report fixes are in and the database CPU still shows a signal.

## What we know (and what we assumed)

| Item | Answer | Source |
|---|---|---|
| What the app does | B2B invoicing and expenses, a workspace per business, monthly profit report | told |
| Daily users now / in 2 years | Now about 4,800 users (1,200 businesses x 4). After the two firms, about 28,800 users. In 2 years about 71,000 users | told, projected (arithmetic below) |
| Busiest time and peak factor | Office hours, 3x on a normal day; month start (the 1st) about 10x | month start told, factors assumed |
| Reads vs writes | 85% reads, 15% writes | assumed |
| Main data and how it connects | Business has users, invoices, expenses; a firm has many businesses; a monthly profit report per business | told, links inferred |
| Files and media | Receipt images and invoice PDFs, small | assumed |
| Money / stock / bookings | Records money documents; the app does not move money. Gapless invoice numbers per business | told, "does not move money" assumed |
| Realtime, search, reports, regions | No realtime. Simple search on invoices and expenses. Monthly profit report is the heavy part. One region | assumed except reports |
| Team and budget | Two Django developers; budget about 150 to 300 USD a month | team told, budget assumed |
| Real database size, row counts, hosting bill | Not given; estimated (20 GB a year growth) | assumed |

Assumptions to check:
1. About 50% of users are active on a normal day and do about 25 requests per visit (skill defaults for work tools).
2. Month start is about 10x a normal hour. Check with a request count per hour from the web server logs.
3. Users in each firm client business average 4, the same as today.
4. An average business creates about 30 invoices and 60 expenses a month.
5. The app does not move money (no payment links, no payouts).
6. "40 seconds for the largest businesses" is a single report request, mostly database time. Check with the slow query log.
7. The firms' staff will need to see many client businesses at once (a firm level above the business). If so, permissions across businesses need design (see Data model).
8. Budget is not a hard limit below about 300 USD a month (the 50 USD default was overridden, see round 3 table).
9. Legal retention period for invoices is unknown; this plan is engineering guidance, not legal advice. Ask an accountant or lawyer.
10. Skipped round 3 questions and their defaults are listed in the round 3 table of this transcript and apply here.

## Load estimate

All figures are estimates.
- Today: 4,800 users x 50% active = 2,400 daily users x 25 requests = 60,000 requests a day = about 0.7 per second on average. Normal peak (business hours, factor 3) about 2 per second. Month start (own peak figure, assumed 10x) about 7 per second.
- After the two firms: (1,200 + 6,000) businesses x 4 = 28,800 users x 50% = 14,400 daily users x 25 = 360,000 requests a day = about 4 per second on average, about 12 per second at the normal peak, about 42 per second at month start.
- In 2 years: 10% a month is 1.1^24 = about 9.8x, so about 11,800 organic businesses plus 6,000 firm clients = about 17,800 businesses = about 71,000 users, about 35,600 daily users, about 890,000 requests a day = about 10 per second on average, about 31 per second at the normal peak, about 100 per second at month start.
- Writes at 15%: about 15 per second at the 2-year month-start peak. Small for Postgres.
- Data growth: 17,800 businesses x 90 rows a month = about 1.6 million rows a month, about 19 million rows a year, at about 1 KB a row = about 20 GB a year in the database. Receipts and PDFs go in object storage and are counted separately.
- The real load is the report, not the requests per second: on the 1st, thousands of businesses open a report that scans a year of invoices and expenses.

## Recommended setup (today)

| Piece | Choice | Why (for this app) | Trade-off | Revisit when | Book chapter |
|---|---|---|---|---|---|
| Main database | Managed Postgres (a cloud provider's managed Postgres) with automated failover standby and point-in-time recovery, moved off the app VPS. Keep Django. | The data is relational, the team knows Postgres, and 20 GB a year is tiny. Managed removes backup and failover work from two developers. | Costs more than the VPS (budget assumption), a one-time migration with a short maintenance window. | Primary CPU above 60 to 70% at the month-start peak after query fixes | ch 2, 3, 5 |
| Data model | Relational, tenant id on every row, invoice and expense lines as real tables, flexible extras as a Postgres JSON column | Many-to-one links and totals need joins and constraints. | Migrations need care. | Not expected to change | ch 2 |
| Files and media | Object storage with a CDN or signed links for receipts and invoice PDFs, only keys in the database | Files do not belong in the database or on the single VPS disk. | Another service to set up. | n/a | ch 2 |
| Background work | A task queue with a worker (Celery with Redis is the familiar Django choice; a simpler option is a Postgres-backed queue) for sending invoice emails, making PDFs and building reports | Slow work stays out of web requests. Jobs are safe to run twice. | One more process to monitor (queue depth, oldest job age). | Queue depth grows at month start | ch 11 |
| Cache | None yet | No measured need. Fix the queries first. | n/a | A specific page still misses its p95 target after indexes and summaries, with the database as the cause | 12 file |
| Search | Postgres search: indexes on invoice number, customer name, date; trigram for names | Enough for per-business data volumes. | Limited ranking and typo tolerance. | Search is more than 20% of database time or users ask for fuzzy, faceted search | ch 3 |
| Reports and analytics | A monthly summary table per business (income, expenses by category, profit) updated by the invoice and expense writes or by a nightly and on-demand job, and frozen when a month is closed. Indexed on (business id, month). The report page reads the summary, and drills into rows only when asked. | The 40 second report is a scan over raw rows every time. The summary is derived data, rebuilt from invoices and expenses, so the raw tables stay the source of truth. | A second table to keep right; a periodic comparison with the raw sums catches drift. | Report queries over 1 second even from the summary, or firm-level reports across thousands of businesses are slow | ch 3, 10 |
| Realtime | None | Nothing needs live updates. | n/a | A feature asks for it | ch 11 |
| Replication and failover | Managed standby in a second zone for failover. No read replica yet. | Failover protects against machine loss; replicas are for load that is not shown yet. | Standby costs money and does not serve reads. | Add a read replica for reports when the database CPU signal appears after the report fix | ch 5 |
| Partitioning | Not needed yet. Tenant id is the future key. | 20 GB a year fits one machine for years. | n/a | Largest tables so large that backups, restores or index builds break the recovery target; one firm hurts other tenants | ch 6 |

## Data model sketch

- `firm` (id, name): the accountancy firm. Optional level above businesses.
- `business` (id, firm_id nullable, name, base currency, timezone): the tenant.
- `user` (id, email unique), `membership` (user_id, business_id, role), and `firm_membership` (user_id, firm_id, role) so firm staff can reach many client businesses. Every request checks access on the server through these tables.
- `customer` (id, **business_id**, name, tax id).
- `invoice` (id, **business_id**, customer_id, number nullable while a draft, status, issue_date, currency, total, voided_at). **Unique (business_id, number).**
- `invoice_line` (id, invoice_id, **business_id**, description, qty, unit price, tax).
- `invoice_counter` (**business_id primary key**, next_number). Gives numbers; see rules below.
- `expense` (id, **business_id**, date, category_id, amount, currency, receipt_key).
- `category` (id, business_id or global, name): a reference table, not free text.
- `monthly_summary` (**business_id, month**, income, expenses, profit, closed_at, computed_at). Derived data. Unique (business_id, month).
- `audit_log` (who, what, when, business_id) for issuing, voiding and closing months.
- Indexes: (business_id, issue_date) on invoice, (business_id, date) on expense. Every query includes business_id first. Bold marks the tenant key.

## Rules that keep data correct

| Risky action | What can race | The guard |
|---|---|---|
| Issue an invoice (give it a number) | Two requests for the same business at the same moment both read "next number = 41" and both use it, or a failed save leaves a hole | In one short transaction: lock the business's counter row with `UPDATE invoice_counter SET next_number = next_number + 1 WHERE business_id = ? RETURNING next_number`, set the number on the invoice, mark it issued, commit. If anything fails, the whole transaction rolls back and the counter goes back, so there is no gap. Unique constraint (business_id, number) as the permanent backstop. Do not use a Postgres sequence (a sequence skips numbers on rollback) and do not compute "max + 1" in app code (lost-update race, ch 7). |
| Void or correct an issued invoice | Someone deletes number 41 and leaves a hole | Issued invoices are never deleted. Void them (keep the number, mark void) or issue a credit note with its own number. Enforce with no delete permission on issued rows and an audit entry. |
| Drafts | Drafts consuming numbers | Drafts have no number. The number is assigned only at issue time, inside the transaction above. |
| Bulk issue by a firm for many businesses | Many invoices for the same business wait on the counter lock | The lock is per business, so only invoices of the same business queue. Keep the transaction short: no PDF, no email, no outside call inside it; those go to the queue after commit. |
| User double-clicks "Issue" or a client retries | Issued twice, or two numbers for one invoice | Each issue request carries an idempotency key; a repeat returns the same invoice. The invoice row can only move from draft to issued once (conditional update `WHERE status = 'draft'`, check one row changed). |
| Close a month, recompute a summary | Two jobs overwrite each other; late invoices change a closed month | Summary rows are keyed by (business_id, month), a rerun overwrites rather than duplicates, and closing is a conditional update. Edits to closed months go through a documented adjustment rule. |
| Firm staff view client data | One business sees another's data (IDOR) | Business id comes from the session or membership check on the server, never trusted from the URL alone; every query filters by business id. Consider Postgres row-level security later as a second layer. |

## Changing things safely

- Migrations live in version control and run in the deploy pipeline. Use expand then contract: add a nullable column, write both, backfill in small batches in the background, switch reads, then drop the old one.
- Create indexes on large tables with concurrent index creation (Django's `AddIndexConcurrently`), not a blocking build, especially before the firms' data arrives.
- Backfilling `monthly_summary` is a batch job in chunks per business, re-runnable.
- Test migrations on a restored copy of production-sized data first.
- If a public or mobile API exists, version it and only add optional fields.

## Growth plan

| Stage | Add | Signal that says "now" (measured) |
|---|---|---|
| 0 now, before firms go live | Off-box backups this week; managed Postgres with point-in-time recovery and a tested restore; indexes and the report fix (summary table); task queue and worker; error tracking and the dashboard below; the invoice counter and idempotency guards | Already true: backups on the same box, report 40 s, firms joining |
| 1 | Connection pooler (PgBouncer); scale up the database machine; a read replica for reports and exports, with read-your-own-writes on the primary for anything a user just changed | p95 of a hot path over target with the database as the cause; database CPU above 60 to 70% at the month-start peak; connections near the limit; reports visibly slow the app |
| 2 | More replicas; a column-oriented store for firm-level analytics across many businesses; archive old closed years to cheaper storage; a dedicated search index only if search needs it | Replica busy and lag rising at peak; firm-level reports take minutes; search is a large share of load |
| 3+ | Split the heaviest workload into its own database; partition the largest tables by business id; isolate a firm that hurts others (separate schema or database) | One primary near its write limit after tuning; the biggest table makes backup or restore too slow; one tenant dominates load |

## What can go wrong and what happens then

| Failure | Effect on users | Plan |
|---|---|---|
| Database primary dies | Today: the VPS dies and all data since the last dump is gone, and the dump is on the same disk, so possibly everything | Managed standby fails over automatically in minutes; backups are off the machine; point-in-time recovery bounds loss to seconds to minutes |
| A request is retried / a webhook arrives twice | Duplicate invoice or two numbers | Idempotency key per issue request; unique (business_id, number); conditional draft to issued update |
| External provider (email, PDF) is slow or down | Invoice emails delayed | Sending is a queued job with retries, backoff and a dead-letter queue someone watches; issuing an invoice does not wait for email |
| Traffic spike (the 1st of the month) | Slow pages, 40 second reports | Reports read the summary table, heavy builds run in the worker and off peak where possible; pooler; alert on queue age and p95; scale the machine up temporarily if needed |
| Bad deploy or bad migration | Errors or missing data | Expand then contract, test on a production-size copy, easy rollback, point-in-time recovery ready |
| Data deleted by mistake | A user or a bug removes invoices | Soft delete for drafts and expenses, no deletion of issued invoices (void or credit note), audit log, point-in-time recovery to restore |
| The queue or worker stops | Reports and emails pile up | Alert on oldest job age; jobs are safe to run twice, so a restart replays safely |

## Backups and recovery

- Today's setup is not a backup in the sense that matters: the dump is on the same VPS (one disk failure, one account problem or one ransomware event loses both) and nightly means up to 24 hours of lost invoices (RPO about 24 hours). Recovery time is unknown because a restore has probably never been tested.
- Target: continuous archiving with point-in-time recovery (RPO a few minutes at worst), automated daily base backups kept 30 days, copies in a second location or account, issued-invoice data treated as the highest priority. A yearly archive of closed years is useful for legal retention (check the local retention period).
- Recovery time target: under 1 hour. Check by doing it.
- This week: copy the existing dumps off the VPS, then restore one into a scratch database and time it. Write down the date. Repeat the restore test every quarter and after the move to managed Postgres.

## What to watch

| Number | Alert when |
|---|---|
| p95 and p99 latency of the monthly report endpoint | p95 over 2 seconds |
| p95 latency of the invoice list and invoice issue endpoints | p95 over 500 ms |
| Error rate (5xx) | above 1% for 5 minutes |
| Database CPU and connection count | CPU above 70% for 10 minutes, connections above 80% of the limit |
| Disk free and database size growth | below 25% free |
| Queue depth and age of the oldest job | oldest job older than 10 minutes (normal), 1 hour (reports) |
| Last successful backup and last successful restore test | no backup in 26 hours, no restore test in 90 days |
| Drift check: summary profit vs raw invoice and expense sums, sampled per night | any mismatch |

## Not now

| Not building | Trigger to build it |
|---|---|
| Sharding or partitioning | Largest tables break backup or restore targets, or one primary is at its write limit after tuning |
| Separate analytics warehouse | Firm-level reports over many businesses take minutes on a replica |
| Dedicated search cluster | Search above 20% of database time or users need typo tolerance and facets |
| Microservices, Kubernetes, Kafka | Not triggered by anything here; a task queue is enough |
| Multi-region | Users on another continent miss latency targets, or a residency rule requires it |
| Event sourcing | The audit log and an immutable issued-invoice rule already cover the need |
| Cache layer | A specific page misses its target after query and summary fixes |

## This week

1. Copy the nightly dump off the VPS to separate storage, restore it into a scratch database, and write down how long it took. This is the highest-risk item today.
2. Run the monthly report query with `EXPLAIN (ANALYZE, BUFFERS)` for the largest business, add the (business_id, date) indexes concurrently, and design the `monthly_summary` table. Aim for under 1 second before the firms start.
3. Check the invoice numbering code: add the unique (business_id, number) constraint (after checking for existing duplicates or gaps) and a test that two concurrent issue requests for one business never produce the same or a skipped number.

## Further reading

Designing Data-Intensive Applications by Martin Kleppmann: chapter 1 (describing load, percentiles), chapters 2 and 3 (data model, indexes, row vs column storage), chapter 5 (replication and failover), chapter 6 (partitioning, later), chapter 7 (transactions: lost update, write skew), chapter 8 (retries and idempotency), chapters 10 and 11 (batch jobs, queues, derived data).

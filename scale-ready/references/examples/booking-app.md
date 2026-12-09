# Worked example: salon booking app

## The interview (condensed)

**Round 1**
1. What does it do? "Customers book haircuts and beauty treatments at salons. Salons manage staff and slots."
2. Top actions? "Browse salons, see free slots, book and pay a deposit."
3. Live yet? "No. Built with Next.js and Supabase so far."
4. Team? "Just me, I'm a designer who codes a bit."

**Round 2**
1. Users? "About 20 salons and 2,000 customers at launch, hoping for 500 salons and 100,000 customers in two years."
2. Busiest time? "Friday evenings and the day before Eid, maybe 10x normal."
3. Reads vs writes? Assumed: 95% browsing, 5% booking.
4. Data? Salons have staff, staff have services and working hours, customers have bookings, a booking is for one staff member, one service, one time range.
5. Files? Salon photos, a few per salon.

**Round 3** (triggered: bookings, money)
1. Two people, same slot? "Yes, especially on busy days. Second person must be told it's taken."
2. Payments? "Deposit through a payment provider; refunds if cancelled 24h before."
3. Downtime? "Bad on busy days, but not a disaster for minutes."
4. Budget? "Under 50 USD a month."

## Design doc (condensed)

### In short
Keep Supabase (managed Postgres). The one thing that must be right from day one is "one slot, one booking": enforce it in the database, not in the app. Deposits use idempotency keys and webhook de-duplication. Nothing else is needed until measured load says so.

### Load estimate
In two years: 100,000 customers, about 10% active on a day = 10,000 DAU x 20 requests = 200,000 requests a day = about 2.3 per second on average, about 23 per second at a 10x peak. Bookings: maybe 3,000 a day, which is 0.035 per second on average and about 0.35 per second at a 10x peak. One Postgres handles this with a large margin.

### Recommended setup
| Piece | Choice | Why | Trade-off | Revisit when |
|---|---|---|---|---|
| Database | Managed Postgres (keep Supabase) | relational data with many links; constraints and transactions for bookings | one primary is the write limit (far away) | DB CPU above 70% at peak after tuning |
| Double-booking guard | exclusion constraint on (staff id, time range) using `tstzrange` and `btree_gist` | the database rejects overlapping bookings even when two requests race (write skew, ch 7) | needs a Postgres extension | never, this is the permanent rule |
| Checkout hold | holds live in the same `bookings` table with a status (held, confirmed, released) and an `expires_at`; the exclusion constraint covers held and confirmed rows, so a hold and a booking can never overlap; a job moves expired holds to released (a constraint cannot use the current time to expire them itself) | stops two people paying for the same slot | stale holds if the job stops: alert on it | n/a |
| Deposits | payment provider; idempotency key per checkout; provider event id unique in `payment_events` | retries and duplicate webhooks never charge or book twice (ch 8) | a little extra table | n/a |
| Background work | Supabase scheduled functions or a small job queue | reminders, hold expiry, refunds off the request path | one more thing to monitor | queue depth grows |
| Files | object storage + CDN | photos never in the database | none | n/a |
| Search | Postgres filter by city, service; trigram for salon names | enough for 500 salons | limited ranking | search is >20% of DB time or users ask for fuzzy, faceted search |
| Reports | SQL views on a read replica later; for now, off-peak queries | tiny data | none yet | reports slow the app |
| Cache | none | no measured need | n/a | slot pages p95 above 500 ms with DB as cause |

### Rules that keep data correct
- Booking and payment: create hold (constraint-checked) -> take deposit with idempotency key -> on provider success webhook, change that row's status from held to confirmed in one transaction. If the webhook arrives twice, the unique provider event id stops the second.
- Cancellation and refund: one transaction marks the booking cancelled and inserts a refund request; a job calls the provider with an idempotency key.
- Slot availability shown to customers can be a few seconds stale; the final check is always the constraint on the primary.

### Growth plan
| Stage | Add | Signal |
|---|---|---|
| 0 | as above, daily backups + point-in-time recovery, one tested restore | launch |
| 1 | connection pooler, read replica for salon dashboards and reports | connections near limit; reports slow bookings |
| 2 | cache for salon listing pages; search service if needed | listing p95 over target with DB as cause |
| 3 | split reporting into an analytics store | report queries over a minute |

### What can go wrong
- Payment succeeds but the webhook is late: hold stays until expiry; the job checks the provider before releasing a paid hold.
- Clock differences between servers: never decide booking order by app timestamps; the constraint decides.
- Bad migration: expand-then-contract, test on a copy, point-in-time recovery ready.

### This week
1. Add the exclusion constraint and a test that two concurrent bookings for the same staff and time cannot both succeed.
2. Add idempotency keys and the unique `payment_events.provider_event_id`.
3. Turn on point-in-time recovery and do one restore into a scratch project.

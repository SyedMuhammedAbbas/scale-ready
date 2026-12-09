# Test run 01: handmade jewellery and crafts marketplace

Skill: scale-ready. Run 2 (after the skill update, everything re-read fresh). Files loaded: SKILL.md, references/question-bank.md, references/output-template.md, references/examples/booking-app.md, decisions 01, 02, 03, 04, 07, 08, 09, 10, 11, 12, 13. Decisions 05 and 06 were consulted only for their hot-key and CDN lines (the answers do not trigger them). Chat-app example not loaded.

Step 0: no project folder given, only the founder's description, so nothing was read from code. Learned from the description: built with Lovable, Supabase (managed Postgres), card payments, 10% commission, many one-of-a-kind items.

## Interview

### Round 1 (the app). What I would show
The description already answers 1.1 (what it does), 1.3 (live, Lovable plus Supabase) and part of 1.2 and 1.4. Per the updated skill, round 1 is a confirmation of my reading plus the live-app question for real numbers:

> Here is my reading: buyers browse and search items, buyers pay by card through Stripe, sellers list items with photos and are paid weekly with 10% kept by you. It is live, built with Lovable on Supabase, and you run it alone without server experience. Correct me if any of that is wrong.
>
> 1. Because it is live, can you share real numbers instead of my guesses: daily visitors from your analytics, your current Supabase plan and monthly bill, and roughly how many items and photos exist today? (Not sure? I'll estimate from 300 sellers and 4,000 buyers.)

Answers used (pre-filled): about 300 sellers and 4,000 buyers; Stripe payments; weekly payouts; founder is not a developer. No analytics, plan, bill or photo counts given. Default applied: estimate from the user counts, flagged as an assumption.

### Round 2 (size and shape). Questions I would show

> 1. About how many people visit on a normal day now, and how many do you hope for in 1 to 2 years? (Not sure? I'll assume 10 to 20% of buyers visit on a day and about 20 to 30 requests per visit.)
> 2. When is it busiest, and how much busier than normal? Think: a quiet local shop or a national TV ad? (Not sure? I'll assume evenings and spikes of about 10x.)
> 3. Is a visit mostly looking, or mostly adding and changing things? (Not sure? I'll assume 95% looking.)
> 4. Do sellers upload photos? How many and how big? (Not sure? I'll assume up to 3 MB each.)
> 5. How should search work: by words, with filters? (Not sure? I'll assume simple word search.)

Answers used (pre-filled):
- 2.1: about 300 sellers and 4,000 buyers now; hoping for 20,000 sellers and 500,000 buyers in two years. Daily visitors not given. Default applied (skill: 10 to 20% of total users are active on a day, 20 to 30 requests per visit): 10% now = 400 a day; two years 5% to 10% = 25,000 to 50,000 a day (I take the low end of the skill's range down to 5% for a casual marketplace and say so); 25 requests per visit.
- 2.2: big spikes around Eid and when an influencer posts a seller. Size of spike not given. Default applied: 10x for normal evening peak; Eid is a recurring calendar peak so it gets its own figure, 20x; an influencer burst on one seller's page is a separate short 20x hot-key case.
- 2.3: not answered. Default applied: 95% reading.
- 2.5 (files): up to 8 photos per item. Size not given. Default applied: 3 MB original each, resized copies made on upload.
- Search: wants buyers to search by words and filter by price and category. No answer on typos. Default applied: word search plus filters, typos tolerated lightly.
- 2.4 (data and links) and 2.6 (speed): not asked, inferred from the description and confirmed in the doc. Sellers have many items, an item has up to 8 photos and one category, a buyer places orders, an order is for one item (one-of-a-kind) possibly several items in one cart. Speed default: under half a second for normal pages at p95.

### Round 3 (risk questions, only the ones still open)
Triggers fired: payments, one-of-a-kind stock, marketplace payouts, search, reports, regions, uptime, data loss, budget. Already volunteered, so not asked again: Stripe and weekly payouts (payments, marketplace payouts), search by words with price and category filters, budget under 100 USD. Only the missing parts are asked.

> 1. Money: can a buyer press pay twice, or Stripe send the same notice twice? Are refunds possible? (Not sure? I'll assume yes to all.)
> 2. One-of-a-kind items: if two buyers press pay on the last piece at the same moment, what should happen to the second? (Not sure? I'll assume the second is told it is gone and is not charged.)
> 3. If the app is down for 10 minutes, and for a day, what happens? How much recent data could you lose: none, a few seconds, an hour? (Not sure? I'll assume 10 minutes is annoying, a day is serious, a few seconds is fine except payments, which lose none.)
> 4. Where are your buyers and sellers, and does any law or customer require data to stay in one country? Do you need sales reports, and how fresh? (Not sure? I'll assume one region near most users, no residency rule, daily reports.)
> 5. Photos: you said up to 8 per item. About how big are they, and do you keep the originals? (Not sure? I'll assume phone photos of about 3 MB, originals kept.)

Answers used (pre-filled): none for any of these. Defaults applied as stated. Budget override (new skill rule): the default budget does not need overriding because 100 USD was given, but I say in the doc that the photo volume alone can exceed 100 USD a month, so the budget cannot cover the two-year plan.

Rounds asked: 3 (round 1 was a short confirmation).

### Assumptions list (carried into the doc)
- Live today, solo non-developer founder, nothing read from code.
- Stripe splits payments, platform keeps 10%, weekly seller payouts.
- 5% to 10% of buyers visit daily, about 30 requests per visit (pages, searches, image and API calls).
- Peak factor 10x for Eid, 20x short burst for an influencer post.
- 95% reads.
- Photos up to 3 MB original, 8 per item; 30 items per seller on average.
- One item per order line, quantity almost always 1.
- One region, no data residency rule, 10 minutes of downtime tolerable, a day is serious.
- Money data loss: none. Other data: a few seconds.
- Daily reports are enough.
- Lovable generates a browser app that talks to Supabase directly, so row level security carries the access control, and money logic must be in server functions (skill guardrail). Not verified, no code read.
- Skipped questions and the default used: real analytics, plan and bill (estimated from user counts); retries and refunds (yes); last-item loser (told it is gone); downtime and data loss (10 minutes tolerable, none for money); regions and residency (one region, none); reports (daily); photo size (3 MB, originals kept); compliance, offline, integrations beyond Stripe and email (none beyond personal data).
- Compliance notes in this doc are engineering guidance, not legal advice; tax and payout record-keeping rules for sellers were not asked and need an accountant or lawyer.

---

# Design doc

# Handmade marketplace: data and scaling plan

## In short
- Keep Supabase (managed Postgres, a hosted relational database). Today you are far below what one database handles; the work now is correctness, backups and photos, not scale.
- The risks that matter most: two buyers paying for the same one-of-a-kind item, a payment or Stripe notice arriving twice, and photo storage cost growing faster than your budget.
- The first thing to add when growth comes: a connection pooler and photo resizing plus a CDN (a network of servers that serves files from near the buyer), then a cache for the home and category pages.

## What we know (and what we assumed)
| Item | Answer | Source |
|---|---|---|
| What the app does | Marketplace for handmade jewellery and crafts, 10% commission | told |
| Daily users now / in 2 years | about 400 / about 25,000 to 50,000 | assumed from 4,000 and 500,000 buyers |
| Busiest time and peak factor | Eid and influencer posts; 10x, short bursts 20x | told (spikes), size assumed |
| Reads vs writes | 95% reads | assumed |
| Main data and how it connects | sellers, items, photos, categories, buyers, orders, payments, payouts | inferred, confirmed in doc |
| Files and media | up to 8 photos per item, about 3 MB each | told (count), size assumed |
| Money / stock / bookings | card payments via Stripe, weekly payouts, one-of-a-kind items | told |
| Realtime, search, reports, regions | search by words plus price and category filters; no realtime; daily reports; one region | told (search), rest assumed |
| Team and budget | solo non-developer, under 100 USD a month | told |

Assumptions to check: the full list is above. The three that move the plan most: the share of buyers who visit daily, the photo size, and whether Stripe splits payments for you (Connect) or you collect everything and pay out yourself.

## Load estimate
Estimates, ranges on purpose.
- Today: 400 daily users x 25 requests = 10,000 a day = 0.12 a second on average. At a 10x peak, about 1.2 a second; at the 20x Eid factor, about 2.4. Under 10 a second, so one database and a simple app are enough, and this doc spends its time on correctness and backups.
- In two years: 25,000 to 50,000 daily users x 25 = 625,000 to 1,250,000 requests a day = 7 to 14 a second on average. Normal evening peak at 10x: 70 to 145 a second. Eid is a recurring calendar peak, own figure at 20x: 145 to 290 a second. An influencer burst on one seller's page is a hot-key case: nearly all of it reads the same few rows and photos, so cache that page and serve photos from the CDN rather than scaling the database.
- Growth check: 4,000 to 500,000 buyers in 24 months is about 125x, roughly 22% a month. This is the founder's hope, not a forecast; the plan is staged so it does not need to be built for in advance.
- Writes: about 5% of requests = 5 to 17 a second at the Eid peak (listings, orders, favourites). Orders: about 1% of daily users buy = 250 to 500 orders a day, peaking near 1 a second.
- Data growth: 20,000 sellers x 30 items = 600,000 items. Item rows about 2 KB = about 1.2 GB. Orders, payments and ledger rows: small, a few GB over years.
- Photos, separately: 600,000 items x up to 8 photos = up to 4.8 million photos. At 3 MB originals that is about 14 TB; if you shrink originals to about 500 KB on upload, about 2.4 TB plus small copies. Today (300 sellers x 30 items x up to 8 photos, about 72,000 photos) is about 0.2 TB at 3 MB, or 36 GB at 500 KB. I am not quoting a price: check current storage and bandwidth pricing for your plan. The data volume at two years clearly will not fit a 100 USD a month budget on any plan I would expect, so the budget has to grow with sellers or photo limits must be set. Measure it from your storage dashboard.

## Recommended setup (today)
| Piece | Choice | Why (for this app) | Trade-off | Revisit when | Book chapter |
|---|---|---|---|---|---|
| Main database | Supabase Postgres, one primary, daily backups plus point-in-time recovery | Fits 100 to 350 requests a second with a large margin; you already use it | Hosted plans have connection and size limits; check the current plan limits | CPU above 60 to 70% at peak, or connections near the limit | ch 2, 3 |
| Data model | Relational. Item attributes that vary by craft (material, size) in a JSON column, core fields as real columns | Sellers, items, orders link to each other; categories are a reference table | Migrations need care | never likely | ch 2 |
| Files and media | Object storage (Supabase Storage) behind a CDN; resize on upload to a few sizes; keep originals small | Photos are the biggest cost and the slowest part of a page | Resizing is extra work; storage cost grows with sellers | storage bill passes about 30% of budget, or page weight slows mobile | ch 2 |
| Background work | A task queue or Supabase scheduled functions for: resize photos, send emails, weekly payouts, release expired holds, handle Stripe notices | Keeps slow work out of the buyer's request | One more thing to watch (queue depth) | jobs back up | ch 11 |
| Cache | None for general data; the hot seller page and photos via CDN and a short-lived page cache when an influencer post is planned | No measured slow read | n/a | home or category page p95 above 500 ms with the database as the cause: then cache those pages for 30 to 60 seconds, plus the CDN for public pages | 12 |
| Search | Postgres full-text search plus trigram (for typos) plus indexes on price and category | 600,000 items is small for this; no extra service to pay for | Weaker ranking and no fancy facets | search is over 20% of database time, or buyers need synonyms and typo-tolerant faceted search: then a search service fed from the database | ch 3 |
| Reports and analytics | Off-peak SQL queries and database views; sellers see their own totals from indexed queries | Small data, daily freshness | Heavy reports can slow the app at peak | any report over a minute: read replica, later an analytics copy | ch 3, 10 |
| Realtime | None | Not needed | n/a | if you add chat or live bidding | ch 11 |
| Replication and failover | Managed backups only; no replica yet | Downtime of minutes is tolerable | Recovery takes time | peak-time reads slow the app, or a day of downtime becomes unacceptable | ch 5 |
| Partitioning | Not needed yet | Data fits on one machine for years | n/a | one table past hundreds of GB or write load near the machine limit | ch 6 |

## Data model sketch
- `sellers` (id, user id, display name, stripe account id unique, status).
- `categories` (id, name, parent id): a reference table, items point to it by id.
- `items` (id, seller id, category id, title, description, price in minor units, currency, status: draft, available, held, sold; search vector; attributes JSON; version). Index: (status, category id, price); full-text and trigram indexes on title and description.
- `item_photos` (id, item id, storage key, position). Unique (item id, position). Max 8 enforced by a check.
- `buyers` (id, user id).
- `orders` (id, buyer id, status, total, platform fee, created at). Platform fee stored per order, computed once.
- `order_items` (id, order id, item id UNIQUE among paid or held rows). Unique constraint stops one item sitting in two live orders.
- `payments` (id, order id, stripe payment intent id UNIQUE, status).
- `payment_events` (stripe event id UNIQUE, received at, processed at): makes each Stripe notice count once.
- `ledger_entries` (id, seller id, order id, type: sale, fee, refund, payout; amount; created at): immutable rows; a seller's balance is the sum.
- `payouts` (id, seller id, period, amount, stripe transfer id UNIQUE, status).
- Owner key: `seller_id` on seller-owned rows, `buyer_id` on buyer-owned rows; every access rule and query uses it. Unique: stripe ids, event ids, (item id, position), email per user.

## Rules that keep data correct
- **Last piece race (one-of-a-kind).** Two buyers press pay together. Guard: a conditional update `UPDATE items SET status='held' WHERE id=? AND status='available'`, and only the request that changed one row continues. The loser sees "this piece just sold" before any card is charged. Name: atomic conditional update (lost update, ch 7).
- **Checkout hold.** The winner gets a hold with an expiry of about 10 minutes (a held item, plus a job that returns it to available if unpaid). The Stripe payment is created only after the hold succeeds. Name: hold with expiry (ch 7).
- **Paying twice.** Each checkout carries one idempotency key (a unique id sent with the request so a repeat returns the first result instead of charging again) from the button press to the Stripe call. Name: idempotency key (ch 8).
- **Stripe sends the same notice twice or late.** Store the Stripe event id with a unique constraint and process each once; the handler must also check the order's current state, since events can arrive out of order. If a late payment arrives for a hold that expired and the piece sold to someone else, refund it automatically and record it. Name: webhook deduplication (ch 8).
- **Money and the 10%.** Whole numbers in minor units (cents, never decimals in floating point). One function computes the fee and writes ledger rows in the same database transaction as the order status change. No path writes money without it. Name: ledger plus transaction (ch 7).
- **Weekly payouts.** A job builds payouts from ledger entries in a transaction, calls Stripe with an idempotency key per seller per week, and marks them. Running the job twice must not pay twice (unique (seller id, period)).
- **Who may change what.** Because the Lovable app talks to Supabase from the browser, access rules must live in the database (row level security): sellers change only their own items, buyers see only their own orders, and money and status changes (paid, refunded, payout) happen only in server-side functions, never from the browser. Name: server-side authorisation.
- **Photos are untrusted.** Check type and size on upload, resize on the server, never serve originals.

## Changing things safely
- Every database change is a saved migration file in version control, run automatically on deploy.
- Add before you remove: add the new column (nullable), write both, backfill in small batches, switch reads, then drop the old one.
- Add indexes with the online (concurrent) build.
- Test migrations on a copy of real-sized data first; before each risky one, note the point-in-time recovery timestamp.
- If you later ship a mobile app, version the API; old app versions live for months.

## Growth plan
| Stage | Add | Signal that says "now" (measured) |
|---|---|---|
| 0 launch (today) | Everything in the table above: unique constraints, idempotency keys, ledger, RLS review, photo resizing plus CDN, backups with one tested restore | now |
| 1 | Fix slow queries and indexes; connection pooler; bigger database size; cache for home and category pages and CDN caching for public pages | p95 on a main page above its target with the database as the cause; CPU above 60 to 70% at peak; connections near the limit |
| 2 | Read replica for listings, seller dashboards and reports; a dedicated search service fed from the database; analytics copy | replica lag or busy primary at peak; search over 20% of database time; reports over a minute |
| 3+ | Split workloads into separate databases (for example photos metadata apart from billing); partition large tables | write load near the machine limit; a table so large that backup or restore misses the recovery target |

Eid and influencer spikes: before each known date, load test the item page and checkout against a copy, pre-warm the cache and CDN, and raise the database size for the week. This is cheaper than building for the peak all year.

## What can go wrong and what happens then
| Failure | Effect on users | Plan |
|---|---|---|
| Database primary dies | Site down for minutes while the managed service fails over or restores | Managed backups; status page message; accept minutes of downtime for now |
| A request is retried / a webhook arrives twice | Without guards: double charge or double order | Idempotency keys, unique Stripe event ids, status checks |
| External provider (Stripe, email) slow or down | Checkout fails or emails delay | Timeouts, retries with backoff and a cap, jobs retry later; a clear "try again" message; never hold a database transaction open while waiting |
| Traffic spike (Eid, influencer) | Slow pages, errors | CDN and short-lived cache for public pages, photo resizing, pre-event load test, bigger database for the week |
| Bad deploy or bad migration | Broken pages or data | Expand-then-contract, test on a copy, easy rollback, recovery point noted |
| Data deleted by mistake | Lost listings or orders | Soft delete (a deleted flag) for items and orders, audit log for money, point-in-time recovery |
| Hold job stops | Items stuck as "held", unsellable | Alert on items held longer than 15 minutes |

## Backups and recovery
- Daily backups plus point-in-time recovery (restore to a chosen minute). Kept at least 7 days; check what your plan includes.
- Targets (assumed, confirm): lose at most a few seconds of ordinary data; money data none (point-in-time recovery plus Stripe as an independent record you can reconcile against); recovery within about an hour.
- Restore not yet tested: restore into a scratch project this week and time it.
- Photos: confirm the storage has versioning or a second copy; a deleted photo should be recoverable.

## What to watch
1. p95 response time of the item page, search and checkout (alert if above 800 ms for 10 minutes).
2. Error rate on checkout and the Stripe webhook (alert above 1%).
3. Database CPU (alert at 70% for 10 minutes) and connections (alert at 80% of the limit).
4. Disk and storage use, and the photo storage bill (alert at the budget line).
5. Items stuck in "held" longer than 15 minutes (alert on any).
6. Queue depth and oldest job age (alert if the oldest job is over 10 minutes).
7. Stripe webhook failures and payments without a matching order (alert on any).
8. Weekly reconciliation: ledger totals against Stripe payouts (alert on any difference).

## Not now
- Sharding or partitioning (trigger: stage 3 signals). No day-one exception applies: the only cheap-now, costly-later items here (photo size cap and resizing) are already in the setup.
- A separate search cluster (trigger: search over 20% of database time or buyers need typo-tolerant faceted search).
- Read replicas and multi-region (triggers: stage 2 and regional latency or residency rules).
- Kafka, microservices, Kubernetes, event sourcing (no trigger on the horizon).
- A cache layer (trigger: a measured slow main page).
- Realtime features (only if you add chat or live bidding).

## This week
1. Add the guards: conditional "reserve the item" update, unique Stripe event and payment ids, an idempotency key on checkout, with a test where two buyers pay for the same piece at once and only one wins.
2. Review access rules (row level security): confirm a seller or buyer cannot change prices, order status or someone else's data from the browser, and that money logic runs only in server-side functions.
3. Turn on point-in-time recovery, restore once into a scratch project, and set up photo resizing plus a CDN with a size cap per upload.

Want me to go deeper on any section, for example the checkout and payout flow or the photo cost plan?

## Further reading
Designing Data-Intensive Applications by Martin Kleppmann: chapters 1 to 3 (load, data models, storage and search), 4 (changing schemas), 7 (transactions), 8 (faults and retries), 9 (one-winner decisions), 11 (queues), 12 file (derived data).

---

# Notes from the tester (run 2)

- Round 1 collapsed to a confirmation plus the live-app numbers question, as the updated skill says. Round 3 asked only the missing parts of already-volunteered topics.
- Payout handling is now covered by the question bank (marketplace payouts row) and 07 (marketplace split and payouts) and 10 (payout runs), so I used them rather than composing from scratch.
- Row level security and server-side money logic are now a guardrail, so the doc applies it instead of inventing it.
- Still missing: nothing in the skill helps estimate photo storage and bandwidth cost or says how to cap it; no default for photo size; no guidance on Eid-style spikes beyond the peak-factor line (pre-event load test is my own addition); seller tax and payout compliance is not in the question bank.

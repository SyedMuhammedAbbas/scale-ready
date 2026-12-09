# Derived data, end-to-end correctness and responsible data use

Book link: DDIA chapter 12, building on the derived outputs of chapter 10 and the change logs of chapter 11.

## Source of truth vs derived

- **System of record:** the one place where a fact is first written and which wins any disagreement. Usually the main database.
- **Derived data:** anything computed from it that could be rebuilt: caches, search indexes, analytics tables, denormalised read models, recommendation outputs.
- Write down which is which in the design doc. Every derived store needs a rebuild path from the system of record.
- Most real apps combine several specialised tools (database, search, cache, warehouse). The way to keep them in agreement is to have one ordered stream of changes from the system of record feed all the others, rather than having the app write to each one.

## Caching

Add a cache only for a measured slow or expensive read on a hot path.

| Pattern | Use when | Risk |
|---|---|---|
| Cache-aside with a TTL (read from cache, on miss load from database and store) | most cases | stale data for up to the TTL |
| Invalidate on change (delete the key when the record changes, from the outbox or change stream) | data must refresh quickly after edits | a missed invalidation leaves stale data until TTL |
| HTTP or CDN caching | public pages, images, API responses that are the same for everyone | caching private data by mistake |

- Never cache data that must be exact at decision time (stock, balances, seat availability) and then decide on it. Read those from the primary.
- Protect against a cache stampede (many requests miss at once and hit the database): request coalescing, staggered TTLs, or serving slightly stale data while one request refreshes.
- The app must still work, slower, if the cache is empty or down.

## Keeping derived stores in sync

| Method | When |
|---|---|
| Rebuild from scratch on a schedule (batch) | data can be hours old (reports, recommendations) |
| Outbox or change data capture feeding a consumer | search index, cache invalidation, analytics near real time |
| Distributed transaction across the stores | avoid; slow and fragile when a part fails |
| Dual write from the app | avoid; it drifts on any failure |

- Log-fed derived stores are updated a little later than the source. Where a user must see their own change at once, read it from the source or wait until the derived store has caught up.
- Big restructures (a new search layout, a new data model for a feature) can be done by building the new derived view from the full history alongside the old one, moving readers over gradually, then removing the old one. Old and new run side by side, like a migration that never stops the service.

## Two kinds of "consistent"

- **Timeliness:** users see up-to-date data. Breaking it is temporary; waiting fixes it (a search result that lags by a second).
- **Integrity:** no lost, duplicated, contradictory or false data. Breaking it is permanent until someone finds and repairs it (a payment charged twice, an index missing records).

Rule: integrity is non-negotiable everywhere; timeliness is a choice per feature. Many features can accept a small delay if integrity holds.

## End-to-end duplicate protection

- Database transactions, network retries and "exactly once" settings in queues each protect only one hop. A user tapping "pay" twice, or a mobile app retrying after a timeout, gets past all of them.
- Fix it end to end: the client creates one operation id (idempotency key) per user action, it travels with every hop, and the database stores it under a unique constraint so the action can only take effect once.
- The table of operation ids doubles as an event log of what was requested.

## When a constraint can be fixed later

Some rules can be broken briefly and repaired with an apology and a compensating action (refund, rebook, discount), as long as the business already has a process for it. Examples: an item oversold when stock counts are approximate, a rare double booking resolved by the venue. Decide per rule with the owner:
- strict (the database refuses the second request): payments, ledger balances, unique account names, seat numbers where overbooking is unacceptable
- loose (detect and compensate): stock at very high volume, approximate counters, limits where an occasional breach is cheap
Integrity still holds in both cases: nothing is lost, and every compensation is recorded.

## Trust, but verify

- Assume bugs exist in your code and occasionally in the tools you rely on. Constraints and transactions only protect you if the code uses them correctly.
- Run regular checks that derived data matches the source (row counts, sums, sampled records), that backups restore, and that ledgers balance. Alert on drift.
- Keep an append-only audit trail for money, permissions and personal data, so you can explain and repair what happened.

## Responsible data use

- Collect only the data the feature needs, and say why you keep it.
- Deleting a user's data means deleting it from every derived store too (search, cache, analytics); list them. Backups expire on a stated schedule rather than being edited, and the privacy policy says so. For very large tables, key data by user so a deletion is a targeted delete, or encrypt per user and destroy the key.
- Keep data that must stay in a region (health data, customer contracts) there in every copy: replicas, backups, logs, error tracking and analytics.
- Be careful with automated decisions about people (credit, hiring, pricing, moderation): they can encode bias and are hard to appeal. Keep a human path to challenge them.

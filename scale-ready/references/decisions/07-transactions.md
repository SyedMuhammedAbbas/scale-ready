# Transactions: keeping data right when things happen at once

Book link: DDIA chapter 7.

## When this file applies

Money, balances, credits, stock, seats, time slots, tickets, coupons, counters, limits, or any record two people (or two retries) can change at the same moment. These rules are cheap on day one and painful to add later.

## What a transaction gives you

A group of writes that either all happen or none happen (atomic), that sees a consistent view of the data while it runs (isolation), and that survives a crash once confirmed (durable). Errors become "abort and retry" instead of half-written data.

## The races, in plain words, and what stops each

| Race | Example | Stopped by |
|---|---|---|
| Dirty read | a report sees an order that is later rolled back | read committed (the default in Postgres, Oracle and SQL Server; MySQL InnoDB defaults to repeatable read) |
| Read skew | a balance check sees one account before a transfer and the other after | snapshot isolation (repeatable read in Postgres) |
| Lost update | two people edit the same counter or document and one change vanishes | atomic update (`SET qty = qty - 1`), row lock (`SELECT ... FOR UPDATE`), or a version check (`WHERE version = n`) |
| Write skew | two bookings each check "is the slot free?", both see yes, both insert | serializable isolation, a unique or exclusion constraint, or locking the rows that represent the slot |
| Phantom | a check for "no rows match" is invalid by the time the insert happens | serializable isolation, or an exclusion constraint |

Notes:
- Many ORMs make it easy to read a value into app memory, change it and save it back. That is the lost-update pattern. Prefer atomic updates in the database.
- Snapshot isolation alone does not prevent write skew in Postgres, MySQL or most other databases. Bookings, seat selection, "at least one person on call", and "balance never below zero" across several rows are write-skew shapes.
- A version-check or conditional `UPDATE ... WHERE` is safe in Postgres under read committed (the second writer re-checks the condition against the latest row) and in MySQL InnoDB (writes read the latest row). Under Postgres repeatable read the second writer is aborted with a serialization error, so the app must retry. Check before relying on it in other databases.

## Patterns for common features

| Feature | Pattern |
|---|---|
| Wallet or balance | ledger table of immutable entries; balance is the sum or a row updated in the same transaction as the entry; `CHECK (balance >= 0)`; every external payment id unique |
| Stock | `UPDATE items SET stock = stock - 1 WHERE id = ? AND stock > 0` and check that one row changed |
| Seat or slot booking | unique constraint on (event, seat) or an exclusion constraint on (room, time range); or pre-created slot rows locked with `FOR UPDATE`; or serializable isolation with retry |
| Holds (cart, checkout timer) | the hold is a row in the same table the final record lives in, with a status and an expiry, so the same constraint covers holds and confirmed records; confirmed or released in a transaction; a background job releases expired holds |
| Unique username, code, email | unique index in the database; handle the violation as "already taken" |
| Gapless numbers (invoices) | a counter row per tenant (and per year if required), locked with `FOR UPDATE` and incremented in the same transaction that issues the document; database sequences leave gaps on rollback; drafts get no number; cancelled documents are voided, never deleted |
| Marketplace split and payouts | use the payment provider's marketplace product for splits; record every charge, fee and payout as ledger entries; the payout run is a batch job with one idempotency key per seller per period |
| Counters at high volume | atomic increment; for extreme rates, buffer and add in batches |

## Choosing the isolation level

- Start with the database default (read committed in Postgres) plus the specific patterns above.
- Use serializable isolation for the transactions that encode business rules across several rows, and retry on serialization failures. Postgres's serializable mode is optimistic: it lets transactions run and aborts the ones that would break the rules, so keep those transactions short.
- Keep every transaction short. Never wait for a user, a payment provider or an email inside an open transaction.

## Strict or fix-later

For each rule, decide with the owner whether the database must refuse a breach (strict) or whether a rare breach can be detected and compensated (refund, rebook, apology). Strict is the default for money and unique names; see `12-derived-data.md` for when fix-later is acceptable.

## Without transactions

If the chosen database has only single-record atomic operations, keep everything that must change together in one record, or move the money and booking parts to a relational database. Do not try to build multi-record transactions in application code.

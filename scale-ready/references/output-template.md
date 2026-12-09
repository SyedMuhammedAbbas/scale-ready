# Design doc template

Fill every section. In the "Book chapter" column, give the DDIA chapter the choice draws on, or "none" when the choice is general engineering practice. Keep it short: plain words first, technical terms in brackets. Delete a section's body only if it truly does not apply, and say why in one line.

```markdown
# <App name>: data and scaling plan

## In short
Five lines at most: what to build now, the one or two risks that matter most, and the first thing to add when growth comes.

## What we know (and what we assumed)
| Item | Answer | Source |
|---|---|---|
| What the app does | ... | told / read from code |
| Daily users now / in 2 years | ... | told / assumed |
| Busiest time and peak factor | ... | ... |
| Reads vs writes | ... | ... |
| Main data and how it connects | ... | ... |
| Files and media | ... | ... |
| Money / stock / bookings | ... | ... |
| Realtime, search, reports, regions | ... | ... |
| Team and budget | ... | ... |

Assumptions to check: list each guess the plan depends on.

## Load estimate
Two or three lines of arithmetic: requests per second at peak (reads and writes), data growth per year, concurrent connections if realtime. Marked as estimates.

## Recommended setup (today)
| Piece | Choice | Why (for this app) | Trade-off | Revisit when | Book chapter |
|---|---|---|---|---|---|
| Main database | ... | ... | ... | ... | ch 2, 3 |
| Data model | ... | ... | ... | ... | ch 2 |
| Files and media | ... | ... | ... | ... | ch 2 |
| Background work | ... | ... | ... | ... | ch 11 |
| Cache | none yet / ... | ... | ... | ... | ch 12 |
| Search | ... | ... | ... | ... | ch 3 |
| Reports and analytics | ... | ... | ... | ... | ch 3, 10 |
| Realtime | ... | ... | ... | ... | ch 11 |
| Replication and failover | ... | ... | ... | ... | ch 5 |
| Partitioning | not needed yet / ... | ... | ... | ... | ch 6 |

## Data model sketch
Main tables or collections with their key fields and links. Mark the tenant or owner key and every unique constraint.

## Rules that keep data correct
For each risky action (pay, book, reserve, redeem, sign up): what can race, and the exact guard (transaction, constraint, conditional update, isolation level, idempotency key). Plain words plus the technical name.

## Changing things safely
Migration habits, API versioning, how old and new code run side by side.

## Growth plan
| Stage | Add | Signal that says "now" (measured) |
|---|---|---|
| 0 launch | ... | ... |
| 1 | ... | ... |
| 2 | ... | ... |
| 3+ | ... | ... |

## What can go wrong and what happens then
| Failure | Effect on users | Plan |
|---|---|---|
| Database primary dies | ... | ... |
| A request is retried / a webhook arrives twice | ... | ... |
| External provider is slow or down | ... | ... |
| Traffic spike | ... | ... |
| Bad deploy or bad migration | ... | ... |
| Data deleted by mistake | ... | ... |

## Backups and recovery
How often, how long kept, where (a different machine and ideally a different provider or account than the database; a dump on the same server is not a backup), point-in-time recovery, how much data could be lost (RPO), how long recovery takes (RTO), and when the restore was last tested.

## What to watch
The 5 to 8 numbers on the dashboard, each with an alert threshold.

## Not now
Things deliberately not built yet, each with its trigger.

## This week
The three most important next steps.

## Further reading
Designing Data-Intensive Applications by Martin Kleppmann: the chapters named in the tables above.
```

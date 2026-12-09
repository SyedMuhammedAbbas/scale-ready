# Consistency and consensus: getting machines to agree

Book link: DDIA chapter 9.

## Two levels of "consistent" worth knowing

| Guarantee | Plain words | Where needed | Cost |
|---|---|---|---|
| **Linearizable** (strong) | the system behaves as if there is one copy and every read sees the latest confirmed write | unique usernames, last seat, account balance, locks, leader choice | slower, especially across regions; unavailable for writes when the network splits |
| **Causal** | things that depend on each other are seen in the right order (a reply never before its question) | feeds, comments, chat, collaboration | cheap; most of the time this is what users actually need |
| **Eventual** | copies agree if writes stop for a while | counters, likes, view counts, search indexes, analytics | cheapest; reads can be stale |

Rule: ask "what goes wrong if a user sees data a few seconds old?". If the answer is "they see an old like count", eventual is fine. If it is "two people get the same seat", that path needs a linearizable decision.

## One-winner decisions

These are all the same problem: several requests race and exactly one must win.
- a unique username or code
- the last item, seat or slot
- which worker runs a scheduled job
- which node is the leader
- whether a distributed transaction commits

How to solve it, in order of preference:
1. **Let the primary database decide** with a unique constraint, a conditional update or a transaction. A single-leader database already provides this.
2. **Use a proven coordination service** (etcd, ZooKeeper, Consul, or the cloud provider's lock or leader-election feature) when the decision is outside the database.
3. **Never build your own** lock, leader election or "check then write" across machines, and never use clock timestamps to pick the winner.

## Distributed transactions across services

- Transactions spanning several databases or services (two-phase commit) are slow and can block when the coordinator fails. Avoid them.
- Prefer: keep data that must change together in one database; or change one database and publish the change reliably (outbox, see `11-streams-and-queues.md`); or run a sequence of steps with compensating actions (a saga) where each step is idempotent.

## Network splits

When regions or nodes cannot talk, a system must choose per operation: refuse some requests (stay correct) or answer with possibly stale data (stay available). Decide this per feature: bookings and payments choose correct; browsing chooses available.

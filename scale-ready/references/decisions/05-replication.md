# Replication: copies of the same data on several machines

Book link: DDIA chapter 5.

## Why replicate

1. Stay up when a machine dies (high availability).
2. Serve more reads than one machine can (read replicas).
3. Put data near users in other regions (lower latency).
4. Keep working while offline (local copy that syncs).

## Pick the approach

| Approach | How it works | Pick when | Cost |
|---|---|---|---|
| **Single leader** (one primary, followers) | all writes go to the primary; followers copy them and can serve reads | almost always; this is what managed Postgres and MySQL give you | primary is the write limit; failover needs care |
| **Multi-leader** | several nodes accept writes and sync with each other | several regions must each accept writes with low latency, offline-first apps, collaborative editing | write conflicts must be resolved; hard to reason about |
| **Leaderless** (Dynamo-style, quorums) | client writes to several nodes and reads from several | very high write availability across failures, and you accept weaker consistency | conflicts, stale reads, careful tuning |

Default: single leader, managed, with automatic failover to a standby in another zone.

## Sync or async

- **Async** replication (the common default) is fast, but if the primary dies, the newest writes that did not reach the follower can be lost when it is promoted.
- **Semi-sync** (one follower confirms each write) bounds that loss. Use it, or a managed setting that guarantees zero data loss on failover, when losing even seconds of writes is unacceptable (payments, bookings).

## Replication lag: the user-visible problems and fixes

Reading from replicas means some reads are a little behind. Plan for these:

| Problem | What the user sees | Fix |
|---|---|---|
| Read after write | "I saved my profile but it shows the old one" | read the user's own recent changes from the primary (for example for a minute after they write, or for their own profile page) |
| Going back in time | refresh shows a comment, refresh again and it is gone | send each user's reads to the same replica |
| Out-of-order | an answer appears before its question | keep related writes in order (same partition, same leader) |

Rule: anything a user just changed, or anything involving money or stock, is read from the primary. Feeds, listings, search results and counts can come from replicas.

## Failover

- Use the managed provider's automatic failover; do not script your own unless the team runs databases for a living.
- Risks to plan for: lost recent writes on async replicas, two nodes both thinking they are primary, and timeouts that are too short (needless failovers under load) or too long (slow recovery).
- Test failover before launch and after major changes.

## Multi-region

- First: one region close to most users, with a CDN for static files and media.
- Next: read replicas in other regions for read-heavy traffic.
- Last: multi-leader or a distributed SQL database for writes in several regions, only when latency or residency rules require it. Budget for conflict handling.

## Conflicts (multi-leader, offline sync)

- Avoid them where possible: route all writes for one record (or one user) to the same leader.
- "Last write wins" by timestamp silently drops writes and is affected by clock drift. Only use it where losing a concurrent edit is acceptable.
- For collaborative editing, use a merge-friendly data type (CRDT library) or keep all versions and let users resolve.

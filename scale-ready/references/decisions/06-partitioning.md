# Partitioning (sharding): splitting data across machines

Book link: DDIA chapter 6.

## Do you need it?

Not yet, if all of these hold: the data fits comfortably on one large database server, write load is within what one primary handles with headroom, and the biggest tables still answer hot-path queries within target. Most apps never need sharding. Try in order: better indexes and queries, a bigger machine, read replicas, moving analytics and search off the primary, archiving old data, splitting very different workloads into separate databases. Shard only after that.

Signals that partitioning is near: primary CPU or disk I/O consistently high at peak after tuning, write latency rising with table size, the largest table growing toward what a single server can store or back up in reasonable time, or vacuum, backups and index builds taking too long.

## Pick the partition key from the main access path

| Strategy | How | Good for | Bad for |
|---|---|---|---|
| By key range | partition owns a sorted range (dates, ids A to F) | range scans (time windows) | hot spots when writes cluster (all of today's writes land on one partition) |
| By hash of key | partition owns a range of hashed keys | even spread of load | range queries need to ask every partition |
| Compound | hash on the first part (tenant id, user id, conversation id), sort by the second (time) | "all of X, in order" queries | queries across many X |

Good partition keys: tenant id for B2B SaaS, user id for personal data, conversation id for chat, device id for IoT. Most queries should hit one partition.

## Hot spots

- Hashing cannot help when one key is extremely busy (a celebrity account, a viral post, a flash-sale item).
- Fixes: cache reads of the hot item; split writes for the few known-hot keys across several sub-keys and combine on read; queue writes and apply them in batches.
- Keep a list of which keys are split; only do it for the hot few.

## Secondary indexes on partitioned data

- Index stored with each partition (local): cheap writes, but a search by a non-key field must ask every partition.
- Index partitioned by the indexed value (global): fast reads, but each write may touch several partitions and the index often updates asynchronously.

## Rebalancing

- Never place data with "hash mod number of servers": adding a server moves almost everything.
- Use many more partitions than servers (fixed number of partitions) or automatic splitting, so adding a server moves only some partitions.
- Prefer a human to approve rebalancing; automatic rebalancing during an overload can make things worse.
- Prefer managed or built-in partitioning (Citus, Vitess, a distributed SQL database, DynamoDB, Cassandra) over hand-rolled routing in the app.

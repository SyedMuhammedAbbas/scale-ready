# Foundations: reliable, scalable, easy to change

Book link: DDIA chapter 1.

## Three goals, in plain words

- **Reliable:** keeps doing the right thing when something goes wrong. Faults come from hardware (disks, machines, power), software (bugs that hit many machines at once) and people (bad deploys, wrong config). People cause a large share of outages, so the plan must make mistakes easy to catch and undo.
- **Scalable:** has a clear answer to "what do we do when load doubles?". Scalability is not a label a system has; it is a plan for a specific kind of growth.
- **Maintainable:** easy to run (good monitoring, simple deploys and rollbacks), easy to understand (no needless parts), easy to change.

## Describe load before choosing anything

Pick the 2 to 4 numbers that matter for this app:

| App type | Load numbers to estimate |
|---|---|
| Content, catalogue, marketplace | page views per second at peak, read/write ratio, catalogue size |
| Booking, tickets, inventory | bookings per second at peak, contention on the most popular item or slot |
| Chat, social, collaboration | concurrent connections, messages per second, fan-out (how many people receive one message) |
| SaaS, B2B | tenants, rows per tenant, heaviest report query |
| IoT, analytics, logging | events per second, retention period, query patterns |

Fan-out matters: one action that must update or notify many others (a post to all followers, a message to a big group) can cost far more than the action itself. Decide whether to do the work when writing (precompute for each reader) or when reading (gather on demand), and consider a mix where the few very large senders are handled differently.

## Judge speed by the slow end

- Use percentiles. p50 is the typical request; p95 and p99 are the slow ones. The slow ones are often your most valuable users (the ones with the most data).
- When one screen calls several services or queries, the slowest call decides the screen's speed, so tail latency adds up.
- Measure response time from the user's side, including queueing time, not only server processing time.
- Set a target per hot path, for example "search results p95 under 300 ms".

## Scale up first, out later

- A single, larger machine (scale up) is simpler than many small ones (scale out). For the database, scale up until cost or uptime needs force a change.
- App servers that keep no state are easy to scale out behind a load balancer; do that early, it is cheap.
- Expect to revisit the design at each 10x growth step. Do not design today for 1000x.

## Reliability habits for every plan

- Automated, tested backups (a restore actually performed) before launch.
- Staging environment or preview deploys; easy rollback.
- Monitoring of the few numbers that matter: p95/p99 latency per hot path, error rate, database CPU, connections, disk, replication lag, queue depth.
- Clear error handling: a failed call is retried safely or reported clearly, never silently lost.
- Make human mistakes recoverable: soft delete for important records, audit log for money and permissions, config changes reviewed.

# Distributed faults: networks, clocks and pauses

Book link: DDIA chapter 8.

As soon as the app talks to anything over a network (its own database, a payment provider, another service, a queue), partial failure is normal: part of the system works and part does not, and you often cannot tell which.

## Networks

- A call with no answer might have failed, might have succeeded with the answer lost, or might still be running. You cannot know.
- Every outgoing call has a timeout. Pick it from measured response times (above the p99), not a guess.
- Retry only what is safe to repeat. Make writes safe to repeat with an **idempotency key**: the client sends a unique id with the request, the server stores it with the result, and a repeat with the same key returns the stored result instead of acting again. Payments, bookings, sign-ups, and webhook handlers all need this.
- Retries use exponential backoff with jitter and a cap, or they turn a slowdown into an outage.
- After an outage, every client retries at once (a retry storm). Clients add random jitter before retrying and upload in capped batches; the server rate-limits per client and accepts duplicate uploads safely (dedupe on device id plus reading time or a client batch id).
- A circuit breaker or fallback for non-critical dependencies (recommendations, avatars) keeps the core flow alive when they fail.
- Webhooks from providers arrive late, twice, or out of order. Store the provider's event id with a unique constraint and process each once.

## Clocks

- Server clocks drift and can jump, even with time sync. Never use timestamps from different machines to decide which write came first or who wins.
- Use the database's own ordering (sequence numbers, transaction order) or version numbers for ordering.
- Use a monotonic clock for measuring durations and timeouts inside one process.
- Store times in UTC with time zone info; convert only for display.

## Pauses

- A process can freeze for seconds (garbage collection, a paused VM, a slow disk) and then carry on as if nothing happened, unaware that its lease or lock expired meanwhile.
- If one worker must hold exclusive rights (a lease on a job or a resource), protect the resource with a **fencing token**: a number that goes up every time the lease is granted; the resource rejects writes carrying an older number.

## Failure detection

- Most systems decide a node is dead by timeout; timeouts cannot tell a dead node from a slow network.
- Too short: needless failovers and duplicate work under load. Too long: slow recovery. Use the managed service's defaults unless measured otherwise.
- Health checks test real dependencies (can reach the database), but a failed dependency should not make every server report unhealthy at once.

## Keep it on one machine when you can

Many distributed problems disappear if the critical decision happens in one database. Prefer one primary database for correctness-critical data, with replicas for reads and failover, over spreading the decision across services.

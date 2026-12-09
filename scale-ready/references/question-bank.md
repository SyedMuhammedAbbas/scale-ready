# Question bank

Ask in plain words. Offer a default with every question. Skip anything the description or the code already answers. At most 3 rounds of 3 to 5 questions.

## Round 1: the app (always)

| # | Ask | Default if unsure | Why it matters |
|---|---|---|---|
| 1.1 | In one sentence, what does the app do and who is it for? | none, must answer | Sets the whole frame. |
| 1.2 | What are the 3 things people do most often in it? (for example: browse listings, send a message, place an order) | infer from 1.1 and confirm | These are the hot paths the design must make fast and safe. |
| 1.3 | Is it already live? If yes, what is it built with and where is it hosted? | new project | Existing stack and data are constraints, not suggestions. |
| 1.4 | Who builds and runs it: just you, a small team, or a larger team? How comfortable are you with databases and servers? | solo, comfortable with one framework | Decides how much the plan can lean on self-hosted tools vs managed services. |

## Round 2: size and shape

| # | Ask | Default if unsure | What the answer changes |
|---|---|---|---|
| 2.1 | Roughly how many people use it per day now, and how many do you hope for in 1 to 2 years? | 100 now, 10,000 in 2 years | Load estimate and the stage plan. |
| 2.2 | When is the busiest time, and how much busier is it than normal? Are there spikes (launches, sales, matches, exam results)? | evenings, about 5x normal | Peak factor. Systems fail at peaks, not averages. |
| 2.3 | For each user visit, is it mostly looking (reading) or mostly adding and changing things (writing)? | 90% reading | Read-heavy leans on caches and replicas; write-heavy shapes storage and partitioning. |
| 2.4 | What are the main things you store, and how do they connect? For example, does a user have many orders, can an order have many products, can a product be in many orders? | infer from 1.1 and confirm | Data model choice: relational, document, graph or key-value. |
| 2.5 | Do people upload files, photos, audio or video? Roughly how big and how many? | small images only | Object storage and CDN; keep files out of the database. |
| 2.6 | How fast should the main screens feel? | under half a second for normal pages | Latency target, judged at p95. |

## Round 3: risk questions (ask only the ones triggered)

| Trigger | Ask | Default if unsure | What it changes |
|---|---|---|---|
| Payments, wallets, credits, balances | Does money move inside the app (payments, refunds, wallet balances, payouts)? Can a payment be retried by the user or the provider? | yes, through a payment provider | Transactions, ledger table, idempotency keys, webhooks handled once. |
| Stock, seats, slots, bookings, tickets, limited offers | Can two people try to take the last item or the same time slot at the same moment? What should happen to the loser? | yes, the second one is told it is gone | Isolation level, row locks or constraints, holds with expiry. |
| Unique things | Are there things that must be unique (usernames, coupon codes, a seat number)? | usernames and emails | Unique constraints in the database, never an app-level check alone. |
| Numbered documents (invoices, receipts, orders) | Must numbers run in order with no gaps, per business or per year? | yes for invoices | Counter row per tenant locked in the issuing transaction, not a database sequence; drafts unnumbered; void instead of delete. |
| Devices, sensors, telemetry | How often does each device send data, how big is each reading, and does it go through the phone or a vendor's cloud? How long must raw detail be kept, and can older data be kept as summaries? | every minute, under 1 KB, through the phone; raw for 90 days, summaries after | Ingest path, write rate, time-partitioning, retention and rollups, retry storms after outages. |
| Marketplace payouts | Do sellers or providers get paid out from what buyers pay? How often? | weekly, through the payment provider's marketplace product | Ledger, split payments, idempotent payout job. |
| Chat, live updates, collaboration, location tracking | Does anything need to update on screen without a refresh? How many people online at once at the busiest time? | yes, 5% of daily users online at once | Realtime layer, connection counts, message ordering and storage. |
| Search | Do people need to search by words, with typos allowed, or filter by many fields at once? | simple search on names and titles | Database full-text first; dedicated search index later. |
| Reports, dashboards, analytics | Do you or your customers need reports over lots of data (sales per month, usage trends)? How fresh must they be? | daily is fine | Separate analytics copy, never heavy reports on the main database. |
| Regions, residency | Where are your users? Does any law or customer require data to stay in a country or region? | one region, close to most users | Hosting region, replicas, multi-region plans. |
| Offline | Must the app work with no internet and sync later? | no | Local-first storage, sync and conflict handling. |
| Uptime | What happens if the app is down for 10 minutes? For a day? | an annoyance, not a disaster | Backups vs high-availability failover vs multi-region. |
| Data loss | How much recent data could you afford to lose in a bad failure: none, a few seconds, an hour? | a few seconds for normal data, none for payments | Sync vs async replication, backup frequency, point-in-time recovery. |
| Integrations | Do you call outside services (payment, email, SMS, AI, maps)? | payments and email | Timeouts, retries, duplicate-safe calls, background jobs. |
| Compliance, privacy | Do you store health, financial or children's data, or need to delete a user's data on request? Must financial records be kept for a number of years? | personal data only | Encryption, audit trail, deletion across derived copies, retention periods, residency of backups, logs and error tracking too. |
| Budget | What can you spend per month on hosting today? | under 50 USD for a new consumer app; for a paid B2B product, ask | Managed tiers vs self-hosting; what to defer. If the data volume clearly needs more, say so. |
| Multi-tenant | Do separate businesses each have their own data inside the app? Any very large customers, or partners (accountants, agencies, franchises) who manage many businesses? | yes, all small | Tenant id on every row; isolation; future partition key; a parent account level with cross-tenant permissions. |

## How to ask (style)

- Number every question so the person can answer "1: yes, 2: about 500".
- Translate terms in brackets the first time: "read replica (a live copy of the database that only answers reads)".
- Say why a question matters in a few words when it is not obvious.
- If an answer is vague, turn it into a range and say what you assumed.
- For a non-engineer, prefer examples over numbers: "about as busy as a popular local shop, or a national TV ad?"

## Turning answers into load numbers

- Daily active users (DAU) x actions per user per day = requests per day. If only total users are known, assume 10 to 20% are active on a given day for consumer apps and 40 to 60% for work tools, and about 20 to 30 requests per visit. Device traffic is different: uploads come from everyone wearing or running a device (often most users, spread over waking hours), so estimate it separately from screen views.
- Telemetry storage: store each upload batch as one row (or use a time-series store's compression) rather than one row per reading; it changes storage several times over. State whether a retention period means raw readings or summaries, and show both costs if unclear.
- Requests per day / 86,400 = average per second. Multiply by the peak factor for the busiest minute.
- Split into reads and writes using answer 2.3.
- Data per year = new records per day x average record size x 365. Files are counted separately.
- Realtime: concurrent connections = online at once at peak; messages per second = connections x messages per minute / 60.

Show this arithmetic in the design doc so the person can correct it.

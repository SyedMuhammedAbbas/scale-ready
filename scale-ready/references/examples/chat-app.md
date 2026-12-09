# Worked example: community chat app

## The interview (condensed)

**Round 1**
1. What does it do? "Group chat for university study groups, with file sharing."
2. Top actions? "Open a group, read new messages, send a message, upload notes."
3. Live? "Prototype in React Native with Firebase."
4. Team? "Two developers, comfortable with Node and Postgres."

**Round 2**
1. Users? "5,000 students now, aiming for 200,000 across several universities in two years."
2. Busiest time? "Evenings before exams, maybe 8x."
3. Reads vs writes? Each message is written once and read by everyone in the group: group size 5 to 300, average 30.
4. Data? Users, groups, memberships, messages, attachments, read markers.
5. Files? PDFs and photos, up to 20 MB.

**Round 3** (triggered: realtime, search)
1. Online at once? Assumed 10% of daily users at peak.
2. Search? "Search old messages in a group by words."
3. Data loss? "Losing a few messages in a crash is bad but not fatal."
4. Region? "All users in one country."

## Design doc (condensed)

### In short
Postgres as the system of record for users, groups and messages; a managed realtime layer (or a small WebSocket service with Redis pub/sub) for delivery; object storage for files. Messages are stored first, then pushed. Clients catch up by message id, so ordering never depends on phone clocks.

### Load estimate
In two years: 200,000 users, 40% daily = 80,000 DAU. 10% online at peak = about 8,000 concurrent connections (assume up to 20,000 for exam nights). 80,000 x 30 messages a day = 2.4 million messages a day = 28 per second average, about 220 per second at 8x peak. Fan-out at 30 readers average: about 6,600 deliveries per second at peak. Message storage: 2.4 million x 1 KB = 2.4 GB a day, under 1 TB a year. One Postgres primary handles the writes; delivery needs the realtime layer to scale out.

### Recommended setup
| Piece | Choice | Why | Trade-off | Revisit when |
|---|---|---|---|---|
| Database | Managed Postgres | relational links (users, groups, memberships), team knows it | migration off Firebase is work now, cheaper than later | writes near primary limits |
| Message ordering | per-group sequence number assigned in the insert transaction | order and catch-up ("give me after 1042") without trusting device clocks (ch 8) | per-group counter is a small hot row for very busy groups | a group sends more than ~100 messages a second |
| Delivery | managed realtime service, or WebSocket servers + Redis pub/sub | connections scale separately from the API; any server can deliver to any user | another moving part | connections per server near limits |
| Unread counts | read marker per (user, group) = last seen sequence number | cheap, exact | none | n/a |
| Files | object storage, signed upload URLs, CDN | large files out of the database | none | n/a |
| Search | Postgres full-text on messages, filtered by group | enough at this size | ranking and multi-language limits | search is a big share of DB load |
| Push notifications | task queue job after the message is stored | slow provider calls off the send path | delays of seconds | n/a |
| Replication | managed standby with failover | evenings must stay up | async may lose the last second of messages on failover | need zero loss |

### Rules that keep data correct
- Client sends each message with a client-generated id; unique (group id, client message id) makes resends safe.
- The server stores, then publishes; a client that reconnects asks for messages after its last sequence number, so missed pushes are filled in.
- Membership checks happen on the server for every read and send.

### Growth plan
| Stage | Add | Signal |
|---|---|---|
| 0 | as above | launch |
| 1 | connection pooler; read replica for search and history pages | DB CPU above 70% at peak; history queries slow sends |
| 2 | move message search to a search engine fed by change data capture; time-partition the messages table by month | search load or table size slows vacuum and indexes |
| 3 | partition messages by group id across machines | write load near the primary's limit |

### What can go wrong
- Push lost while a phone is offline: catch-up by sequence number fills the gap.
- Huge group (a whole university) creates fan-out spikes: deliver through pub/sub per group, rate-limit announcements, consider read-time loading for very large groups.
- Retries create duplicate messages: blocked by the client message id constraint.

### This week
1. Design the schema with per-group sequence numbers and the client message id constraint.
2. Pick the realtime option and test 2,000 simulated connections.
3. Signed uploads to object storage with size limits.

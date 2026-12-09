# Schema evolution: changing data without breaking the app

Book link: DDIA chapter 4.

## The core rule

During a deploy, old and new versions of the code run at the same time (rolling deploys, mobile apps that users have not updated, queued messages written by old code). So data must be:
- **Backward compatible:** new code can read data written by old code.
- **Forward compatible:** old code can read data written by new code, and leaves fields it does not know alone.

## Migration habits

| Change | Safe way |
|---|---|
| Add a field | add it as nullable or with a default; old code ignores it |
| Remove a field | stop reading it, deploy, stop writing it, deploy, then drop it |
| Rename a field | add the new one, write both, backfill, switch reads, stop writing old, drop old (expand then contract) |
| Change a type | new column, dual write, backfill in batches, switch, drop |
| Big backfill | run in small batches in a background job, never one giant transaction on a busy table |
| Add an index on a large table | use the database's online or concurrent index build |

- Every migration is in version control and runs automatically in the deploy pipeline.
- Test migrations on a copy of production-sized data before running them in production.
- Old code that reads a record, changes one field and writes the whole record back can silently erase new fields it did not know about. Update only the fields that changed.

## Encoding formats between services

| Format | Use when | Watch out |
|---|---|---|
| JSON over HTTP | public APIs, web and mobile clients | number precision (large ids as strings), no binary, document the schema (OpenAPI, JSON Schema) |
| Protocol Buffers, Thrift, Avro | internal service-to-service calls, event streams with many consumers, large volumes | need a schema registry or shared schema repo; field tags or names must never be reused |
| Language-native serialisation (Java serialisation, pickle) | never across services or for stored data | locks you to one language, weak compatibility, security risk when decoding untrusted data |

## APIs

- Version public APIs (in the path or a header). Clients you do not control, especially mobile apps, keep old versions alive for months.
- Make new request fields optional, never change the meaning of an existing field.
- A remote call is not a local function call: it can time out with no answer, be retried, and arrive twice. See `08-distributed-faults.md`.

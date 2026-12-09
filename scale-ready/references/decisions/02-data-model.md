# Data model: how the data is shaped

Book link: DDIA chapter 2.

## Decision table

| What the data looks like | Pick | Why | Watch out for |
|---|---|---|---|
| Records that reference each other a lot (users, orders, products, bookings), many-to-many links, need for joins and reports | **Relational** (Postgres, MySQL, managed versions) | Joins, constraints, transactions, mature tooling. Fits most apps. | Object-to-table mapping effort; schema migrations need care. |
| Self-contained records read and written as a whole (a profile with its settings, a form submission, a product with varied attributes), few links between records | **Document**, but start with a JSON column inside the relational database (Postgres JSONB) | Keeps flexible parts flexible while the rest keeps joins and constraints. | Pure document stores make many-to-many and joins awkward; data that starts self-contained often grows links later. |
| Everything can link to everything, queries follow chains of links of unknown length (social graph, recommendations, fraud rings, network maps, permissions graphs) | **Graph** (property graph database), or recursive queries in Postgres while small | Traversals are natural and fast. | Extra system to run; only worth it when traversal is the core feature. |
| Simple lookups by a key at very high volume (sessions, rate limits, feature flags, counters) | **Key-value** (Redis, DynamoDB-style) | Very fast, simple. | Not a system of record for important data unless the product guarantees durability; no ad-hoc queries. |
| Events over time (metrics, sensor readings, logs) | **Time-series or append-optimised store**; see `03-storage-and-analytics.md` | Built for heavy appends and range scans by time. | Not for transactional business data. |

## Rules of thumb

- Default to relational. Most apps have many-to-one and many-to-many relationships (a user belongs to an organisation, an order has products), and those are where document models get awkward.
- Store each fact once (normalise) and refer to it by id. Copy data (denormalise) only for a measured read-speed need, and then decide who keeps the copy up to date.
- Free text that people pick from a list (city, category, industry) should be an id pointing to a reference table, so renaming and translating is one change.
- "Schemaless" really means the schema is enforced when the data is read (by the app code) instead of when it is written. That is useful for truly varied data and risky for core business data. Keep core fields as real columns.
- Use the database's query language (declarative SQL) instead of fetching everything into the app and filtering there. It lets the database optimise and keeps the app simple.
- Files and media never go in the database. Store them in object storage (S3-style) and keep only the key and metadata in the database. Serve them through a CDN.

## Multi-tenant apps

- Put a tenant id on every tenant-owned row from day one and include it in every query and index. It is the future partition key and the basis of access control.
- Partners who manage many tenants (accountancy firms, agencies, franchise owners) need a parent level above tenants and explicit cross-tenant permissions; do not fake it with shared logins.
- A few very large tenants among many small ones: watch them separately; they are the first candidates for their own database or partition.
- Shared tables with tenant id suit many small tenants. A separate schema or database per tenant suits a few large tenants with strict isolation needs.

# Storage engines, analytics and search

Book link: DDIA chapter 3.

## Two kinds of workload, keep them apart

| | Day-to-day app work (OLTP) | Reports and analysis (OLAP) |
|---|---|---|
| Who asks | the app, for users | you, analysts, dashboards |
| Query shape | a few rows by id or index | scans and sums over millions of rows |
| Bottleneck | finding rows fast (indexes) | reading lots of data fast (compact columns) |
| Good fit | row-oriented database (Postgres, MySQL) | column-oriented warehouse (BigQuery, Snowflake, Redshift, ClickHouse, DuckDB for small data) |

Rule: heavy reports never run on the main database once it serves real traffic. First step: run them on a read replica. Next step: copy data into a column store (through a managed sync, ETL job or change data capture) and query it there.

## Two families of storage engine

| | Update-in-place pages (B-tree) | Append and merge (log-structured, LSM) |
|---|---|---|
| Used by | Postgres, MySQL InnoDB, most relational databases | Cassandra, ScyllaDB, RocksDB-based stores, many time-series and logging stores |
| Strong at | mixed reads and writes, range queries, predictable reads, transactions | very high write rates, sequential writes, compression |
| Costs | write amplification, slower at extreme write volume | background compaction can slow reads and writes at busy times; reads may check several files |

Rule: business data goes in a B-tree relational database. Consider an LSM-based or time-series store only when a measured write rate (events, telemetry, logs, metrics) outgrows the relational database or when retention by time is the main access pattern.

## Indexes

- Every index speeds up some reads and slows down every write. Add indexes for the queries the hot paths actually run; check them with the database's query plan tool.
- Composite indexes cover filters on several columns in a fixed order (for example tenant id, then created date).
- Geospatial queries (near me) need a spatial index (PostGIS or the database's geo index), not two separate lat and long indexes.
- An in-memory database is mainly faster because it avoids encoding data for disk, not only because it avoids disk reads. It still needs persistence and backups if the data matters.

## Search

| Need | Start with | Move to when |
|---|---|---|
| Find by name or title, exact or prefix | normal index, case-insensitive | never, this is enough |
| Words in text, simple ranking | database full-text search (Postgres tsvector, trigram for typos) | relevance tuning, many languages, faceting, or query load hurts the main database |
| Typos, synonyms, facets, ranking, autocomplete at scale | dedicated search engine (OpenSearch, Elasticsearch, Typesense, Meilisearch, Algolia) | from the start only if search is the product |

A dedicated search index is derived data: it is fed from the main database and can be rebuilt from it. See `12-derived-data.md`.

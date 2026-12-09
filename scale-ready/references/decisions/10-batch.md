# Batch processing: big jobs over fixed sets of data

Book link: DDIA chapter 10.

## When a batch job is the right tool

Reports and exports, nightly aggregates, billing runs, data imports, search index rebuilds, recommendation or ML feature computation, data clean-ups and backfills. Anything where the input is a known, finished set of data and a result can arrive minutes or hours later.

## Rules

- **Never modify the input; write a new output.** If a job has a bug, fix it and run it again over the same input. This makes mistakes recoverable.
- **Make jobs re-runnable.** A job that crashes halfway can be restarted without double-counting: write to a new table or file and swap it in at the end, or key every output row so a rerun overwrites instead of duplicating.
- **Keep the job's logic free of side effects** (no emails or payments from inside the transform). Produce a list of actions, then a separate, idempotent step performs them.
- **Run heavy jobs away from the main database**: on a replica, on an exported snapshot, or in the analytics store.
- **Process in chunks** with progress checkpoints for anything over a few minutes.

## Tool ladder

| Data size | Tool |
|---|---|
| Fits in one database comfortably | SQL in the database or on a replica, scheduled job (cron, the platform's scheduler, a job queue) |
| Too big for the main database, fits on one machine | export to files (Parquet) and use DuckDB, pandas, or the warehouse's SQL |
| Many machines' worth | managed warehouse SQL (BigQuery, Snowflake, Redshift) or Spark-style dataflow engines |

Do not start with a cluster framework. One machine processes far more than people expect when the data is in a compact format.

## Joins in batch

When joining a big dataset to a small one, load the small one into memory and stream the big one past it. When both are big, partition both by the join key so matching records meet in the same place. Warehouses do this for you; know it to understand why some queries are slow.

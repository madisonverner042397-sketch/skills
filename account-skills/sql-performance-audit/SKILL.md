---
name: "sql-performance-audit"
description: "Audit SQL for performance and cost: missing indexes, full scans, N+1, SELECT *, non-sargable filters, OFFSET pagination. Reads EXPLAIN plans and proposes verified fixes. Use for slow queries or big DB bills."
---

# SQL Performance Audit

Find the queries that cost the most and fix them with evidence from the query plan.

## Clarify (only if unknown)
- Which database and version (PostgreSQL, MySQL, SQLite, SQL Server, BigQuery, Snowflake)?
- Can you run EXPLAIN against a realistic dataset, or only read the SQL?

## 1. Find the expensive queries
- PostgreSQL: `pg_stat_statements` ordered by `total_exec_time` and `mean_exec_time`
- MySQL: slow query log, `performance_schema.events_statements_summary_by_digest`
- BigQuery/Snowflake: query history ordered by bytes scanned or credits
- ORM apps: enable query logging in a test run and count queries per request

Prioritize by total time (frequency × duration), not just the single slowest query.

## 2. Read the plan
```sql
EXPLAIN (ANALYZE, BUFFERS) <query>;   -- PostgreSQL (ANALYZE executes it: use a read-only query or a copy)
EXPLAIN ANALYZE <query>;              -- MySQL 8+
```
Look for: sequential/full scans on large tables, row estimates far from actual rows (stale statistics), nested loops over many rows, sorts or hashes spilling to disk, and filters applied after a big scan.

Never run `EXPLAIN ANALYZE` on writes (UPDATE/DELETE/INSERT) against production; it executes them.

## 3. Anti-patterns checklist

| Pattern | Problem | Fix |
|---|---|---|
| Filter/join column without index | Full scan | Add index matching the predicate (composite: equality columns first, then range) |
| `WHERE LOWER(email) = ...`, `WHERE date(created) = ...` | Index unusable (non-sargable) | Expression index, or rewrite as a range on the raw column |
| `LIKE '%term%'` | Full scan | Trigram/full-text index |
| `SELECT *` | Extra I/O, breaks covering indexes | Select needed columns |
| N+1 queries from ORM loops | Hundreds of round trips | Eager load / JOIN / `IN (...)` batch |
| `OFFSET 100000` pagination | Scans and discards rows | Keyset pagination (`WHERE id > last_id`) |
| Unbounded query | Memory and timeouts | `LIMIT`, date bounds |
| `OR` across different columns | Poor index use | `UNION ALL` of indexed queries |
| Implicit type cast in join/filter | Index skipped | Match types |
| `COUNT(*)` on huge tables for UI | Slow | Estimates or cached counters |
| Correlated subquery per row | Repeated work | JOIN or window function |
| Warehouse: no partition/cluster filter | Scans whole table, high cost | Filter on partition column; cluster on common filters |
| Too many indexes on write-heavy table | Slow writes | Drop unused indexes (check usage stats first) |

## 4. Propose and verify fixes
For each fix: the change (DDL or rewritten SQL), why it helps, and before/after plan or timing. Build indexes on large production tables without blocking writes (`CREATE INDEX CONCURRENTLY` in PostgreSQL; online DDL in MySQL). Check that query results are unchanged after a rewrite.

## Report
Top offenders by total cost, then per query: evidence from the plan, fix, measured or expected improvement, and risk. Note anything you couldn't measure.
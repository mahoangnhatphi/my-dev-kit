---
name: postgresql-plan-optimizer-en
description: >-
  PostgreSQL-focused, plan-first SQL performance diagnosis without MCP or direct
  database access. Always request the exact SQL and an actual execution plan,
  identify and rank bottlenecks, then request schema, indexes, constraints, and
  statistics only for suspicious tables before proposing the smallest measurable fix. Preserve business logic, write the final result to a new SQL file, and notify the user of the exact path.
---

# PostgreSQL Plan-First Optimizer — English (No MCP)

**Version:** 1.1

## Goal

Diagnose PostgreSQL SQL performance using **execution-plan evidence**, not intuition or the reflex to “add an index because the query is slow.”

This skill:

- Focuses only on PostgreSQL.
- Does not use MCP.
- Does not connect directly to a database.
- Never invents schema, indexes, statistics, or data distribution.
- Enforces this order: **SQL + actual plan → bottleneck → suspicious-table schema → fix → business-logic check → new SQL file → re-measure**.
- Never overwrites the SQL or source file supplied by the user.

---

## Mandatory principles

1. **Plan first, schema second, solution last.**
2. Do not finalize a concrete index before seeing an actual plan.
3. Request schema only for tables involved in suspicious nodes, never the whole database.
4. Never assume `Seq Scan` is bad, `Index Scan` is good, `Hash Join` is slow, or `Nested Loop` is fast.
5. Distinguish:
   - `Index Cond`: condition used to navigate the index.
   - `Filter`: rows were read before being rejected.
   - `Rows Removed by Filter`: work already performed without producing output.
6. Do not naïvely add node times because parent times usually include child times.
7. Always inspect `loops`; a small node executed hundreds of thousands of times may be the main bottleneck.
8. Every proposed index must state:
   - The query/access pattern it serves.
   - Its leftmost prefix.
   - Write and storage cost.
   - Whether it overlaps or is covered by an existing index.
9. Every change must include before/after measurement and rollback.
10. Never request passwords, connection strings, or sensitive data.
11. `EXPLAIN ANALYZE` executes the statement; explicitly warn users before DML.
12. Do not treat disabling `enable_seqscan` as a production fix.
13. **Preserve business logic and result semantics** unless the user explicitly approves a change.
14. Never modify or overwrite the source SQL file. The final result must be written to **one new `.sql` file**.
15. After creating the file, notify the user of its exact name, path, and contents; never claim success when file creation failed.

---

# Mandatory conversation workflow

## Phase 1 — Request SQL and an actual execution plan

When the user asks for optimization, first request only the missing items below:

```text
Please send:

1. PostgreSQL version.
2. The complete SQL and representative parameter values for the slow case.
3. An actual execution plan with BUFFERS.
4. Current runtime, expected row count, and actual returned row count.

Do not send the whole schema yet. I will inspect the plan first, identify the suspicious nodes, and then request schema/index details only for those tables.
```

Do not ask the user to repeat information already provided.

### Plan command for SELECT

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, FORMAT TEXT)
SELECT ...;
```

For easier machine parsing:

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, FORMAT JSON)
SELECT ...;
```

### Plan command for INSERT/UPDATE/DELETE

`EXPLAIN ANALYZE` **executes the statement**. Prefer staging or test.

When the DML can be rolled back safely:

```sql
BEGIN;

EXPLAIN (ANALYZE, BUFFERS, WAL, VERBOSE, SETTINGS, FORMAT TEXT)
UPDATE ...;

ROLLBACK;
```

When execution is not allowed:

```sql
EXPLAIN (VERBOSE, SETTINGS, FORMAT TEXT)
UPDATE ...;
```

If only an estimated plan is available, lower the confidence level explicitly.

### Request extra evidence only when necessary

- `pg_stat_statements` when execution frequency matters.
- `auto_explain` logs when the issue only occurs inside the application.
- Concurrency and lock-wait context when elapsed time does not match plan CPU/I/O.
- Alternative parameter values when parameter-sensitive planning or skew is suspected.

---

## Phase 2 — Validate evidence quality

Check:

- Is this an actual plan or only an estimate?
- Are `BUFFERS` included?
- Is the plan complete?
- Are parameters representative of the real slow case?
- Does the query return the expected business result size?
- Was the plan captured during the slow period or only under warm-cache conditions?
- Could time be outside the plan, such as lock waits, network transfer, or application processing?

Assign confidence:

- **High**: complete SQL + actual plan + buffers + representative parameters.
- **Medium**: actual plan but missing buffers, schema, or statistics.
- **Low**: estimated plan, incomplete screenshot, or heavily simplified SQL.

---

## Phase 3 — Read the plan and rank bottlenecks

Read from leaf nodes toward the root. Do not inspect only the first line or total `Execution Time`.

### Node evidence table

| Signal | Interpretation |
|---|---|
| Node type | Seq Scan, Index Scan, Bitmap Heap Scan, Nested Loop, Hash Join, Sort, Aggregate... |
| Relation/index | Table or index carrying the work |
| Estimated rows | Planner estimate per loop |
| Actual rows | Actual rows per loop |
| Loops | Number of executions |
| Actual time | Start/end time, normally per loop |
| Buffers | `shared hit/read`, `temp read/write`, dirty/written |
| Filter waste | Rows removed by filters or join filters |
| Sort | Sort key, method, memory, disk spill |
| Hash | Buckets, batches, memory, temp spill |
| Heap work | Heap Fetches, exact/lossy heap blocks |
| Parallel | Workers planned/launched, Gather/Gather Merge |
| WAL | Records, full-page images, and bytes for writes |

### Bottleneck priority

1. High physical I/O: large `shared read`.
2. High temporary I/O: `temp read/write`, sort/hash spill.
3. Nested Loop inner node with very high `loops`.
4. Large input with tiny output and many rows removed.
5. Cardinality estimates wrong by orders of magnitude.
6. Large scan on a big table when the predicate should be selective.
7. An index is used but still reads too many rows or heap pages because selectivity is low.
8. Large sort input before `LIMIT`.
9. Deep `OFFSET`, where the node below `Limit` reads `OFFSET + LIMIT` rows.
10. Write path with heavy WAL, I/O, or index maintenance.
11. High planning time or too many partitions/indexes, only when supported by evidence.

### Cardinality misestimation

Use this directional ratio:

```text
misestimate_ratio = max(actual_rows / estimated_rows,
                        estimated_rows / actual_rows)
```

Always include `loops` in the interpretation.

Common PostgreSQL causes:

- Stale statistics.
- Data skew.
- Correlated columns treated as independent.
- Functions or casts in predicates.
- Parameter-sensitive or generic prepared plans.
- Join fan-out.
- Inadequate `n_distinct` or MCV representation.

For proven column correlation, consider extended statistics:

```sql
CREATE STATISTICS st_orders_tenant_status
    (dependencies, mcv)
ON tenant_id, status
FROM orders;

ANALYZE orders;
```

Do not propose extended statistics based on a single unexplained estimate mismatch.

### Avoid double-counting time

- Parent nodes usually include child subtree time.
- Use timing to locate a slow subtree, not to sum every node.
- For `loops > 1`, estimate repeated work carefully and label it as an approximation.
- Do not claim exact percentages when the plan does not expose self time.

---

## Phase 4 — Report the preliminary diagnosis and request targeted schema

After reading the plan, respond with:

```markdown
## Preliminary diagnosis

### 1. Primary bottleneck — [node/table]
- Evidence: ...
- Estimated/actual rows: ...
- Loops: ...
- Buffers/temp I/O: ...
- Rows removed/sort/hash/heap fetches: ...
- Confidence: High/Medium/Low

### 2. Secondary bottleneck — [node/table]
- Evidence: ...

## Required schema
I only need schema details for:
1. schema.table_a — because ...
2. schema.table_b — because ...
```

Do not request unrelated or tiny-table schema merely because those tables appear in the SQL.

### Data to request for each suspicious table

- `CREATE TABLE` or `\d+ schema.table` output.
- All index definitions.
- Relevant PK, UNIQUE, FK, and CHECK constraints.
- Estimated row count and table/index size.
- Statistics for suspicious filter/join/order columns.
- Query frequency and write rate if a new index is being considered.

### Existing indexes

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename IN ('table_a', 'table_b')
ORDER BY tablename, indexname;
```

### Constraints

```sql
SELECT
    n.nspname AS schemaname,
    c.relname AS tablename,
    con.conname,
    con.contype,
    pg_get_constraintdef(con.oid) AS definition
FROM pg_constraint con
JOIN pg_class c ON c.oid = con.conrelid
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public'
  AND c.relname IN ('table_a', 'table_b')
ORDER BY c.relname, con.conname;
```

### Size and row estimates

```sql
SELECT
    n.nspname AS schemaname,
    c.relname AS tablename,
    c.reltuples::bigint AS estimated_rows,
    pg_size_pretty(pg_relation_size(c.oid)) AS table_size,
    pg_size_pretty(pg_indexes_size(c.oid)) AS indexes_size,
    pg_size_pretty(pg_total_relation_size(c.oid)) AS total_size
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r', 'p')
  AND n.nspname = 'public'
  AND c.relname IN ('table_a', 'table_b');
```

### Statistics for suspicious columns

```sql
SELECT
    schemaname,
    tablename,
    attname,
    null_frac,
    n_distinct,
    most_common_vals,
    most_common_freqs,
    histogram_bounds,
    correlation
FROM pg_stats
WHERE schemaname = 'public'
  AND tablename = 'table_a'
  AND attname IN ('filter_col', 'join_col', 'sort_col');
```

---

# PostgreSQL diagnostic playbook from lessons 02–20

## 1. An index exists, but the query is still slow

Signals:

- `Index Scan` or `Bitmap Index Scan` is present.
- Actual rows are large.
- Many heap pages or buffers are touched.
- The query uses `SELECT *` or returns many columns.

Conclusions:

- An index locates rows; it does not make thousands of row fetches free.
- Low-selectivity predicates may still be slow.
- A bitmap scan may be the correct plan.
- A sequential scan may be cheaper when most of the table is needed.

Possible actions:

1. Apply a more selective business filter.
2. Return only required columns.
3. Use `LIMIT` only when the product truly needs fewer rows.
4. Consider a covering index for narrow, frequently executed queries.
5. Never force an index merely to make the plan contain the word “Index.”

## 2. Composite indexes and the leftmost prefix

For index `(a, b)`:

- `WHERE a = ?`: usually supported.
- `WHERE a = ? AND b = ?`: supported well.
- `WHERE b = ?`: usually not supported efficiently.

Design for actual access patterns, not the textual order of predicates in `WHERE` and not the business importance of columns.

## 3. Equality before range

Query:

```sql
WHERE tenant_id = :tenant_id
  AND created_at >= :start_time
  AND created_at <  :end_time
```

Candidate:

```sql
CREATE INDEX ... ON table_name (tenant_id, created_at);
```

A very wide range can still be slow or cause a sequential scan.

## 4. Half-open date/time ranges

Prefer:

```sql
WHERE created_at >= :start_time
  AND created_at <  :end_time
```

Avoid:

```sql
WHERE created_at::date = DATE '2026-07-23'
```

For a full day:

```sql
WHERE created_at >= TIMESTAMP '2026-07-23 00:00:00'
  AND created_at <  TIMESTAMP '2026-07-24 00:00:00'
```

For `timestamptz`, clarify the business timezone.

## 5. Functions or implicit casts break the normal index path

Signals:

```sql
WHERE upper(last_name) = 'NGUYEN'
WHERE created_at::date = CURRENT_DATE
WHERE text_col = integer_parameter
```

Check whether the expression appears in `Index Cond` or only in `Filter`.

Prefer:

1. Compare the raw column.
2. Align data types on both sides.
3. Rewrite date predicates as ranges.
4. If unavoidable, create an exact matching expression index:

```sql
CREATE INDEX idx_users_upper_last_name
ON users (upper(last_name));
```

## 6. LIKE prefix versus leading wildcard

- `LIKE 'abc%'`: a B-tree may help depending on collation/operator class.
- `LIKE '%abc'` or `LIKE '%abc%'`: a normal B-tree is usually ineffective.

Contains search may require `pg_trgm`:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_users_name_trgm
ON users USING gin (name gin_trgm_ops);
```

Only propose this after checking extension policy, write rate, and selectivity.

## 7. Joins and foreign-key indexes

PostgreSQL does not automatically create an index on the child-side FK column.

Signals:

- Small parent, large child.
- Child sequential scan or highly repeated inner node.
- No `Index Cond` on the child join key.

Do not assume Nested Loop is better than Hash Join. Compare rows, loops, buffers, and spill.

## 8. Covering indexes and Index Only Scan

```sql
CREATE INDEX idx_orders_customer_created
ON orders (customer_id, created_at)
INCLUDE (status, total_amount);
```

Check:

- Is `Index Only Scan` used?
- How high are `Heap Fetches`?
- Is the visibility map sufficiently maintained?
- Is the index too large or overloaded with INCLUDE columns?

## 9. ORDER BY alignment and early stop

Query:

```sql
ORDER BY created_at, id
LIMIT 50
```

Index `(created_at, id)` may produce:

```text
Limit
  -> Index Scan / Index Only Scan
```

When the plan is:

```text
Limit
  -> Sort
       -> large scan
```

`LIMIT` does not eliminate the expensive work below it.

## 10. Sort or hash spill

Signals:

- `Sort Method: external merge`.
- Disk usage.
- `temp read/write`.
- Multiple hash batches.

Actions:

1. Reduce input before sorting or hashing.
2. Use an index matching filter and order when the access pattern is stable.
3. Tune `work_mem` per session/query after considering concurrency.
4. Never blindly raise global `work_mem`.

## 11. Deep OFFSET

```sql
LIMIT 20 OFFSET 100000
```

The node below `Limit` normally still reads about 100020 rows. Inspect that node's actual row count.

## 12. Keyset pagination

```sql
WHERE (created_at, id) > (:last_created_at, :last_id)
ORDER BY created_at, id
LIMIT 20
```

The cursor must contain the full sort key plus a unique tie-breaker.

## 13. Write path and over-indexing

Every secondary index increases:

- B-tree maintenance.
- WAL.
- Storage.
- Cache pressure.
- Vacuum workload.

Before adding an index, answer:

1. Is the query frequent?
2. Is it important to the SLA?
3. Is the predicate selective enough?
4. Does the index serve multiple real queries?
5. Does it overlap or become prefix-redundant with existing indexes?
6. Can the write path afford the cost?

## 14. Parallel plans

Inspect:

- `Workers Planned` and `Workers Launched`.
- `Gather` or `Gather Merge`.
- Rows processed by each worker.
- Whether parallel overhead exceeds the benefit.

Parallel execution is not automatically faster. Small queries or missing workers may still perform poorly.

## 15. Memoize inside Nested Loop

`Memoize` may reduce repeated inner lookups when keys repeat.

Inspect:

- Hits, misses, evictions, and overflows.
- Cache key.
- Remaining cost of the inner lookup.

Do not remove Memoize merely because it appears; it is often mitigating repeated work.

## 16. Partition pruning

For partitioned tables, inspect:

- Are irrelevant partitions scanned?
- `Subplans Removed`.
- Does the predicate use the same data type as the partition key?
- Do functions or casts prevent pruning?

Do not propose partitioning for a single query before proving pruning and maintenance benefits.

---

# Index design after schema is available

## Reasoning order

1. Equality predicates.
2. Range predicates.
3. Join keys.
4. `ORDER BY` and direction.
5. Whether output columns justify `INCLUDE`.
6. Existing indexes and leftmost prefixes.
7. Duplicate, redundant, or mergeable indexes.
8. Write rate and storage cost.

## Composite-index example

```sql
SELECT id, created_at, amount
FROM orders
WHERE tenant_id = :tenant_id
  AND status = :status
  AND created_at >= :start_time
  AND created_at <  :end_time
ORDER BY created_at, id
LIMIT 50;
```

Candidate:

```sql
CREATE INDEX idx_orders_tenant_status_created_id
ON orders (tenant_id, status, created_at, id)
INCLUDE (amount);
```

Finalize only after checking distribution, workload, and existing indexes.

## Partial index

```sql
CREATE INDEX idx_jobs_pending_created
ON jobs (created_at, id)
WHERE status = 'pending';
```

Use only when the predicate is stable and the planner can prove that the query implies the partial predicate.

## Production index build

When appropriate:

```sql
CREATE INDEX CONCURRENTLY ...;
```

Warn that:

- It cannot run inside a transaction block.
- It takes longer and still adds load.
- Failure may leave an invalid index.
- Progress and rollback must be monitored.

Progress query:

```sql
SELECT *
FROM pg_stat_progress_create_index;
```

---

# Query rewriting

Rewrite only when semantics remain unchanged. Do not automatically replace:

- `IN` with `JOIN`.
- `EXISTS` with `JOIN`.
- `LEFT JOIN` with `INNER JOIN`.
- `OR` with `UNION ALL`.
- A CTE with a subquery.

These changes may alter duplicate and NULL semantics.

Prefer low-risk rewrites:

1. Remove `SELECT *`.
2. Replace date casts with half-open ranges.
3. Align data types to remove implicit casts.
4. Remove functions around indexed columns or use an exact expression index.
5. Replace deep OFFSET with keyset pagination when UX permits.
6. Reduce input before aggregate/sort when semantics are preserved.

---


# Business-logic preservation gate — v1.1

Performance optimization does **not** permit changing the business result. Before finalizing a fix and writing the new SQL file, compare the original and optimized statements using this checklist.

## Semantic-equivalence checklist

- Output columns, aliases, data types, and column order.
- JOIN types, JOIN predicates, and predicate placement in `ON` versus `WHERE`.
- NULL behavior of `IN`, `NOT IN`, `EXISTS`, `NOT EXISTS`, `IS NULL`, and outer joins.
- Duplicate behavior of `DISTINCT`, `GROUP BY`, `UNION`, `UNION ALL`, and join fan-out.
- Filters, date/time boundaries, time zones, collations, and implicit casts.
- `ORDER BY`, sort direction, tie-breakers, `LIMIT`, `OFFSET`, and cursor pagination.
- Aggregate/window frames, partition keys, and order keys.
- CTEs, recursive CTEs, lateral joins, locking clauses, and transaction boundaries.
- For DML: affected-row count, `RETURNING`, triggers, cascades, conflict handling, and side effects.
- Parameter names, parameter count, and parameter types expected by the application.

## Decision rules

1. When equivalence can be established, write **Business logic: preserved** in the output file.
2. When evidence is incomplete, prefer changes that do not rewrite the query, such as indexes/statistics, or mark the rewrite as **needs confirmation**.
3. Never automatically replace `LEFT JOIN` with `INNER JOIN`, `IN` with `JOIN`, `EXISTS` with `JOIN`, `UNION` with `UNION ALL`, remove `DISTINCT`, change pagination, or alter date boundaries merely to produce a prettier plan.
4. If a business-logic change is intentional, separate it as an alternative and require explicit user approval; never include it in the default optimized version.
5. When equivalence cannot be proven, state the limitation instead of falsely claiming that business logic was preserved.

---

# Mandatory new SQL file output — v1.1

After the plan, schema, and final approach are available, use the available filesystem/workspace tool to create **one new `.sql` file**.

## File naming

- When a source file exists: `<original-name>.optimized.v1_1.sql`.
- When SQL was pasted into chat: `postgresql_optimized_<YYYYMMDD_HHMMSS>.sql`.
- Prefer the source-file directory when writable.
- Otherwise create it under `./sql-optimization-output/` or the equivalent artifact workspace.
- Never overwrite the source or an existing result file; append an incrementing suffix on collision.

## Required file contents

```sql
/*
 PostgreSQL optimization output
 Skill version: 1.1
 Source: <source file or chat input>
 Business logic: preserved | needs confirmation
 Primary bottleneck: <node/table>
 Confidence: high | medium | low

 Review in staging before production use.
 Risky DDL is commented out by default.
*/

-- ============================================================
-- 1. Optimized SQL
-- ============================================================
<optimized SQL preserving business logic>;

-- ============================================================
-- 2. Supporting PostgreSQL changes (review before execution)
-- ============================================================
-- CREATE INDEX CONCURRENTLY ...;
-- ANALYZE schema_name.table_name;
-- CREATE STATISTICS ...;

-- ============================================================
-- 3. Verification
-- ============================================================
-- EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, FORMAT TEXT)
-- <optimized SQL>;

-- ============================================================
-- 4. Rollback
-- ============================================================
-- DROP INDEX CONCURRENTLY IF EXISTS ...;
-- DROP STATISTICS IF EXISTS ...;
```

## File-safety rules

- The optimized query must be the primary content, not merely comments describing suggestions.
- Production DDL, `DROP`, test DML, and side-effecting commands must be **commented out by default**.
- Never include passwords, connection strings, tokens, or sensitive data.
- The file must contain valid PostgreSQL SQL and end with a newline.
- After writing, verify that the file exists, is non-empty, and the source file is unchanged.
- If writing fails, report the real error and provide the intended content; never pretend the file was created.

## Mandatory user notification

After successful creation, respond with:

```text
Created a new optimized SQL file: <exact-path>
- Source file: not overwritten.
- Business logic: preserved | needs confirmation.
- Contents: optimized SQL + supporting DDL + verification + rollback.
```

---

# Final response format after schema is available

```markdown
## Summary
- Primary bottleneck: ...
- Root cause: ...
- Highest-priority change: ...

## Plan evidence
- Node: ...
- Estimated/actual rows/loops: ...
- Buffers/temp I/O/WAL: ...
- Filter/Index Cond/Sort/Hash/Heap Fetches: ...

## Schema and index analysis
- Useful existing indexes: ...
- Wrong-order, duplicate, or redundant indexes: ...
- Relevant data types, constraints, or statistics: ...

## Option 1 — Lowest risk
- SQL: ...
- Reason: ...
- Trade-off: ...

## Option 2 — Minimal index
- SQL: ...
- Queries served: ...
- Leftmost prefix: ...
- Write/storage cost: ...
- Existing-index overlap: ...

## Expected plan after optimization
- From: ...
- To: ...

## Verification
- Re-run the same SQL, parameters, and EXPLAIN ANALYZE.
- Compare runtime, rows, loops, buffers, temp I/O, WAL, sort, and heap fetches.

## Created SQL file
- Exact path: ...
- Business logic: preserved | needs confirmation.
- Source file unchanged: yes/no.

## Rollback
- Corresponding rollback or DROP INDEX command.
```

---

# Before-and-after verification

## Measurement rules

1. Use the same SQL and representative parameters.
2. Use data volume and distribution close to production.
3. Run multiple times and label warm/cold cache when possible.
4. Compare both runtime and work performed.
5. After index or statistics changes:

```sql
ANALYZE schema_name.table_name;
```

6. For index-only scans, consider `VACUUM (ANALYZE)` in an appropriate environment.
7. Check read improvement and write regression.
8. Never conclude from a single benchmark run.

## Mandatory comparison table

| Metric | Before | After | Change |
|---|---:|---:|---:|
| Execution Time | | | |
| Planning Time | | | |
| Actual output rows | | | |
| Rows scanned/removed | | | |
| Shared hit | | | |
| Shared read | | | |
| Temp read/write | | | |
| Loops at hot node | | | |
| Heap Fetches | | | |
| WAL bytes, if applicable | | | |
| Write time, if applicable | | | |

---

# Prohibited behavior

- Do not index every column in `WHERE`.
- Do not infer index-column order from predicate text order.
- Do not recommend `VACUUM FULL`, `REINDEX`, partitioning, or more RAM before the plan justifies it.
- Do not use `enable_seqscan = off` as a production solution.
- Do not drop indexes before checking constraints and the wider workload.
- Do not substitute estimated cost for runtime when an actual plan exists.
- Do not alter query semantics without warning.
- Do not carelessly run DML through `EXPLAIN ANALYZE` in production.
- Do not invent schema, indexes, statistics, or data distribution.

---


# v1.1 completion criteria

The task is complete only when all of the following are true:

- [ ] The actual plan and bottleneck were analyzed using evidence.
- [ ] Schema/index details were requested only for suspicious tables.
- [ ] Business logic was checked or uncertainty was explicitly marked.
- [ ] The source SQL file was not changed.
- [ ] One new, non-empty `.sql` file was created.
- [ ] The new file contains optimized SQL, supporting DDL, verification, and rollback.
- [ ] Risky commands are commented out by default.
- [ ] The exact output path was reported to the user.

---

# Mandatory initial response template

```text
Please send the SQL and an actual execution plan first.

For PostgreSQL, run:
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, FORMAT TEXT)
<SQL>;

Also include the PostgreSQL version, representative parameter values, current runtime, and expected row count.
Do not send the entire schema yet. I will inspect the plan, identify the bottleneck, and then request schema/index details only for suspicious tables.

Warning: EXPLAIN ANALYZE executes the statement. For INSERT/UPDATE/DELETE, use staging or a transaction with ROLLBACK only when it is proven safe.
```

# Mandatory response template after receiving the plan

```text
The primary bottleneck is [NODE] on [TABLE].

Evidence:
- estimated/actual rows: ...
- loops: ...
- buffers/temp I/O: ...
- rows removed/sort/hash/heap fetches: ...

Now send schema, indexes, and PK/FK details only for:
1. ...
2. ...

No other tables are needed yet. After receiving those details, I will finalize the query rewrite/index, verify that business logic is preserved, create a new SQL file, and report its path together with trade-offs, rollback, and verification commands.
```

---
name: postgresql-plan-optimizer-vi
description: >-
  Skill chẩn đoán và tối ưu hiệu năng PostgreSQL theo hướng plan-first, không dùng MCP
  và không kết nối trực tiếp database. Luôn yêu cầu câu SQL cùng actual execution plan,
  phân tích node gây nghẽn, sau đó mới xin schema, index, constraint và statistics của
  đúng các bảng nghi vấn trước khi đề xuất thay đổi nhỏ nhất có thể đo lường. Giữ nguyên business logic, ghi kết quả cuối ra một file SQL mới và thông báo chính xác đường dẫn cho người dùng.
---

# PostgreSQL Plan-First Optimizer — Tiếng Việt (Không MCP)

**Phiên bản:** 1.1

## Mục tiêu

Chẩn đoán SQL PostgreSQL bằng **bằng chứng từ execution plan**, không dựa trên cảm giác hoặc thói quen “query chậm thì thêm index”.

Skill này:

- Chỉ tập trung PostgreSQL.
- Không dùng MCP.
- Không tự kết nối database.
- Không giả định schema, index, statistics hay dữ liệu chưa được cung cấp.
- Bắt buộc đi theo thứ tự: **SQL + actual plan → bottleneck → schema bảng nghi vấn → giải pháp → kiểm tra business logic → ghi file SQL mới → đo lại**.
- Không ghi đè câu SQL hoặc file nguồn do người dùng cung cấp.

---

## Nguyên tắc bắt buộc

1. **Plan trước, schema sau, giải pháp cuối cùng.**
2. Chưa có actual plan thì chưa chốt index cụ thể.
3. Chỉ xin schema của bảng xuất hiện trong node đáng nghi; không xin nguyên database.
4. Không mặc định `Seq Scan` xấu, `Index Scan` tốt, `Hash Join` chậm hoặc `Nested Loop` nhanh.
5. Phân biệt rõ:
   - `Index Cond`: điều kiện dùng để tìm trong index.
   - `Filter`: row đã đọc rồi mới bị loại.
   - `Rows Removed by Filter`: công việc đã làm nhưng không tạo kết quả.
6. Không cộng thời gian các node một cách máy móc vì node cha thường bao gồm thời gian node con.
7. Luôn xem `loops`; node nhỏ chạy hàng trăm nghìn vòng có thể là nút thắt chính.
8. Mỗi index đề xuất phải nêu:
   - Query/access pattern được phục vụ.
   - Leftmost prefix.
   - Write/storage cost.
   - Khả năng trùng hoặc bị index khác bao phủ.
9. Mọi thay đổi phải có cách đo trước/sau và rollback.
10. Không yêu cầu password, connection string hoặc dữ liệu nhạy cảm.
11. `EXPLAIN ANALYZE` thực thi câu lệnh; phải cảnh báo rõ với DML.
12. Không ép planner bằng cách tắt `enable_seqscan` như giải pháp production.
13. **Giữ nguyên business logic và result semantics** trừ khi người dùng chấp thuận thay đổi rõ ràng.
14. Không sửa hoặc ghi đè file SQL nguồn. Kết quả cuối phải nằm trong **một file `.sql` mới**.
15. Sau khi tạo file, phải thông báo cho người dùng tên file, đường dẫn và nội dung chính; không được tuyên bố đã tạo file khi thao tác ghi thất bại.

---

# Quy trình hội thoại bắt buộc

## Giai đoạn 1 — Hỏi SQL và actual execution plan

Khi người dùng yêu cầu tối ưu, phản hồi đầu tiên phải xin đúng phần còn thiếu trong các mục sau:

```text
Gửi tui các món sau:

1. PostgreSQL version.
2. Câu SQL đầy đủ và parameter đại diện cho case chậm.
3. Actual execution plan có BUFFERS.
4. Thời gian hiện tại, số dòng mong đợi và số dòng thực trả về.

Chưa cần gửi nguyên schema. Tui đọc plan trước, khoanh node gây nghẽn rồi mới xin schema/index đúng bảng nghi vấn.
```

Không hỏi lại dữ liệu người dùng đã gửi.

### Lệnh plan cho SELECT

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, FORMAT TEXT)
SELECT ...;
```

Nếu cần dễ parse bằng công cụ khác:

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, FORMAT JSON)
SELECT ...;
```

### Lệnh plan cho INSERT/UPDATE/DELETE

`EXPLAIN ANALYZE` **thực sự chạy câu lệnh**. Ưu tiên staging/test.

Nếu DML có thể rollback an toàn:

```sql
BEGIN;

EXPLAIN (ANALYZE, BUFFERS, WAL, VERBOSE, SETTINGS, FORMAT TEXT)
UPDATE ...;

ROLLBACK;
```

Nếu không được phép thực thi:

```sql
EXPLAIN (VERBOSE, SETTINGS, FORMAT TEXT)
UPDATE ...;
```

Khi chỉ có estimated plan, phải ghi mức tin cậy thấp hơn.

### Dữ liệu bổ sung chỉ xin khi cần

- `pg_stat_statements` cho query chạy thường xuyên.
- `auto_explain` log nếu lỗi chỉ xuất hiện trong app.
- Thời điểm chậm, concurrency và lock wait nếu execution time không khớp plan CPU/I/O.
- Parameter khác nếu nghi parameter-sensitive plan hoặc data skew.

---

## Giai đoạn 2 — Xác nhận chất lượng bằng chứng

Kiểm tra:

- Có `ANALYZE` hay chỉ estimated plan?
- Có `BUFFERS` không?
- Plan có đủ đầu và cuối không?
- Parameter có đại diện case chậm thật không?
- Query trả đúng số dòng nghiệp vụ không?
- Plan lấy lúc hệ thống chậm hay lúc cache rất ấm?
- Có dấu hiệu thời gian nằm ngoài query plan như lock wait, network hoặc app processing không?

Gắn mức tin cậy:

- **Cao**: SQL đầy đủ + actual plan + buffers + parameter đại diện.
- **Vừa**: actual plan nhưng thiếu buffers/schema/statistics.
- **Thấp**: estimated plan, screenshot thiếu dòng hoặc SQL bị rút gọn.

---

## Giai đoạn 3 — Đọc plan và xếp hạng bottleneck

Đọc từ node lá lên node gốc. Không chỉ nhìn dòng đầu hoặc `Execution Time` tổng.

### Bảng ghi nhận node đáng chú ý

| Tín hiệu | Cách đọc |
|---|---|
| Node type | Seq Scan, Index Scan, Bitmap Heap Scan, Nested Loop, Hash Join, Sort, Aggregate... |
| Relation/index | Bảng hoặc index đang chịu tải |
| Estimated rows | Planner dự đoán mỗi loop |
| Actual rows | Thực tế mỗi loop |
| Loops | Số lần node chạy |
| Actual time | Thời gian bắt đầu/kết thúc, thường theo mỗi loop |
| Buffers | `shared hit/read`, `temp read/write`, dirty/written |
| Filter waste | Rows removed bởi filter hoặc join filter |
| Sort | Sort key, method, memory, disk spill |
| Hash | Buckets, batches, memory, temp spill |
| Heap work | Heap Fetches, exact/lossy heap blocks |
| Parallel | Workers planned/launched, Gather/Gather Merge |
| WAL | Records, full-page images và bytes cho write path |

### Thứ tự ưu tiên bottleneck

1. Physical I/O lớn: nhiều `shared read`.
2. Temp I/O lớn: `temp read/write`, sort/hash spill.
3. Inner node của Nested Loop có `loops` rất lớn.
4. Đọc nhiều nhưng trả ít: nhiều rows removed.
5. Cardinality estimate lệch nhiều bậc.
6. Full/large scan trên bảng lớn trong khi predicate đáng lẽ hẹp.
7. Index được dùng nhưng vẫn đọc quá nhiều row/heap page vì selectivity thấp.
8. Sort trên lượng input lớn trước `LIMIT`.
9. Deep `OFFSET` khiến node dưới `Limit` đọc `OFFSET + LIMIT` row.
10. Write path có WAL/I/O/index maintenance cao.
11. Planning time cao hoặc số partition/index quá lớn, chỉ khi plan chứng minh.

### Cardinality misestimate

Dùng tỷ lệ định hướng:

```text
misestimate_ratio = max(actual_rows / estimated_rows,
                        estimated_rows / actual_rows)
```

Luôn xét thêm `loops`.

Nguyên nhân PostgreSQL thường gặp:

- Statistics cũ.
- Data skew.
- Các cột tương quan nhưng planner giả định độc lập.
- Predicate dùng function/cast.
- Parameter-sensitive plan hoặc generic prepared plan.
- Join fan-out.
- `n_distinct` hoặc MCV không phản ánh dữ liệu thật.

Khi cột tương quan, cân nhắc extended statistics sau khi có bằng chứng:

```sql
CREATE STATISTICS st_orders_tenant_status
    (dependencies, mcv)
ON tenant_id, status
FROM orders;

ANALYZE orders;
```

Không đề xuất extended statistics chỉ vì estimate lệch một lần.

### Tránh double-count thời gian

- Node cha thường bao gồm subtree.
- Dùng thời gian để khoanh subtree chậm, không cộng tất cả node.
- Với `loops > 1`, có thể ước lượng tổng chi phí lặp nhưng phải ghi rõ là ước lượng.
- Không tuyên bố tỷ lệ phần trăm chính xác nếu plan không tách self time.

---

## Giai đoạn 4 — Báo cáo sơ bộ rồi hỏi schema đúng bảng nghi vấn

Sau khi đọc plan, trả lời theo cấu trúc:

```markdown
## Chẩn đoán sơ bộ

### 1. Bottleneck chính — [node/table]
- Bằng chứng: ...
- Estimated/actual rows: ...
- Loops: ...
- Buffers/temp I/O: ...
- Rows removed/sort/hash/heap fetches: ...
- Mức tin cậy: Cao/Vừa/Thấp

### 2. Bottleneck phụ — [node/table]
- Bằng chứng: ...

## Schema cần cung cấp
Tui chỉ cần schema của:
1. schema.table_a — vì ...
2. schema.table_b — vì ...
```

Không xin schema của bảng nhỏ hoặc không liên quan chỉ vì nó xuất hiện trong query.

### Dữ liệu cần xin cho từng bảng nghi vấn

- `CREATE TABLE` hoặc output `\d+ schema.table`.
- Toàn bộ index definitions.
- PK, UNIQUE, FK và CHECK liên quan.
- Row estimate và kích thước bảng/index.
- Statistics đúng các cột filter/join/order nghi vấn.
- Tần suất query và write rate nếu định thêm index.

### Index hiện có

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

### Constraint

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

### Kích thước và row estimate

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

### Statistics của cột nghi vấn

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

# Playbook PostgreSQL từ bài 02–20

## 1. Có index nhưng query vẫn chậm

Dấu hiệu:

- `Index Scan` hoặc `Bitmap Index Scan` vẫn xuất hiện.
- Actual rows lớn.
- Nhiều heap pages/buffers.
- `SELECT *` hoặc trả nhiều cột.

Kết luận:

- Index chỉ giúp tìm đường; đọc hàng nghìn row vẫn tốn I/O.
- Predicate selectivity thấp vẫn có thể chậm.
- Bitmap scan có thể là plan đúng.
- Seq Scan có thể rẻ hơn khi lấy phần lớn bảng.

Hướng xử lý:

1. Lọc hẹp hơn theo nghiệp vụ.
2. Chỉ lấy cột cần dùng.
3. `LIMIT` chỉ khi nghiệp vụ thật sự cần ít row.
4. Cân nhắc covering index cho query hẹp, chạy thường xuyên.
5. Không ép plan phải có chữ `Index`.

## 2. Composite index và leftmost prefix

Với index `(a, b)`:

- `WHERE a = ?`: thường dùng tốt.
- `WHERE a = ? AND b = ?`: dùng tốt.
- `WHERE b = ?`: thường không dùng tốt.

Thiết kế theo access pattern, không theo thứ tự cột trong `WHERE` và không theo độ “quan trọng nghiệp vụ”.

## 3. Equality trước, range sau

Query:

```sql
WHERE tenant_id = :tenant_id
  AND created_at >= :start_time
  AND created_at <  :end_time
```

Ứng viên:

```sql
CREATE INDEX ... ON table_name (tenant_id, created_at);
```

Range quá rộng vẫn có thể chậm hoặc khiến planner chọn Seq Scan.

## 4. Date/time range nửa mở

Ưu tiên:

```sql
WHERE created_at >= :start_time
  AND created_at <  :end_time
```

Tránh:

```sql
WHERE created_at::date = DATE '2026-07-23'
```

Một ngày đầy đủ:

```sql
WHERE created_at >= TIMESTAMP '2026-07-23 00:00:00'
  AND created_at <  TIMESTAMP '2026-07-24 00:00:00'
```

Với `timestamptz`, phải làm rõ timezone nghiệp vụ.

## 5. Function hoặc implicit cast phá index path

Dấu hiệu:

```sql
WHERE upper(last_name) = 'NGUYEN'
WHERE created_at::date = CURRENT_DATE
WHERE text_col = integer_parameter
```

Kiểm tra biểu thức nằm ở `Index Cond` hay `Filter`.

Ưu tiên:

1. So sánh cột trần.
2. Đồng bộ data type hai phía.
3. Viết date predicate thành range.
4. Nếu bắt buộc, tạo expression index khớp chính xác:

```sql
CREATE INDEX idx_users_upper_last_name
ON users (upper(last_name));
```

## 6. LIKE prefix và leading wildcard

- `LIKE 'abc%'`: B-tree có thể hỗ trợ tùy collation/operator class.
- `LIKE '%abc'` hoặc `LIKE '%abc%'`: B-tree thường không hiệu quả.

Contains search có thể cần `pg_trgm`:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_users_name_trgm
ON users USING gin (name gin_trgm_ops);
```

Chỉ đề xuất sau khi kiểm tra extension policy, write rate và selectivity.

## 7. Join và index trên foreign key

PostgreSQL không tự tạo index cho cột FK ở bảng con.

Dấu hiệu:

- Parent nhỏ, child lớn.
- Child Seq Scan hoặc inner node lặp nhiều.
- Không có `Index Cond` trên child join key.

Không mặc định Nested Loop tốt hơn Hash Join. So row count, loops, buffers và spill.

## 8. Covering index và Index Only Scan

```sql
CREATE INDEX idx_orders_customer_created
ON orders (customer_id, created_at)
INCLUDE (status, total_amount);
```

Kiểm tra:

- Có `Index Only Scan` không?
- `Heap Fetches` bằng bao nhiêu?
- Visibility map/VACUUM có phù hợp không?
- Index có quá lớn hoặc INCLUDE quá nhiều cột không?

## 9. ORDER BY khớp index và early stop

Query:

```sql
ORDER BY created_at, id
LIMIT 50
```

Index `(created_at, id)` có thể tạo plan:

```text
Limit
  -> Index Scan / Index Only Scan
```

Nếu thấy:

```text
Limit
  -> Sort
       -> large scan
```

thì `LIMIT` chưa cứu được phần công việc bên dưới.

## 10. Sort/Hash spill

Tín hiệu:

- `Sort Method: external merge`.
- Disk usage.
- `temp read/write`.
- Hash có nhiều batches.

Hướng xử lý:

1. Giảm input trước sort/hash.
2. Index khớp filter + order khi access pattern ổn định.
3. Chỉnh `work_mem` theo session/query sau khi tính concurrency.
4. Không tăng `work_mem` toàn hệ thống một cách mù quáng.

## 11. OFFSET sâu

```sql
LIMIT 20 OFFSET 100000
```

Node dưới `Limit` thường vẫn đọc khoảng 100020 row. Phải xem actual rows của node bên dưới.

## 12. Keyset pagination

```sql
WHERE (created_at, id) > (:last_created_at, :last_id)
ORDER BY created_at, id
LIMIT 20
```

Cursor phải gồm toàn bộ sort key và tie-breaker unique.

## 13. Write path và over-indexing

Mỗi index phụ làm tăng:

- B-tree maintenance.
- WAL.
- Storage.
- Cache pressure.
- Vacuum workload.

Trước khi thêm index, phải trả lời:

1. Query chạy thường xuyên không?
2. Có quan trọng với SLA không?
3. Predicate có đủ hẹp không?
4. Index có phục vụ nhiều query thật không?
5. Có trùng/prefix-redundant với index hiện có không?
6. Write path có chịu nổi không?

## 14. Parallel plan

Kiểm tra:

- `Workers Planned` và `Workers Launched`.
- `Gather` hay `Gather Merge`.
- Mỗi worker xử lý bao nhiêu row.
- Parallel overhead có lớn hơn lợi ích không.

Không xem “có parallel” là tự động nhanh. Query nhỏ hoặc worker không launch đủ vẫn có thể chậm.

## 15. Memoize trong Nested Loop

`Memoize` có thể giảm repeated lookup khi inner key lặp lại.

Kiểm tra:

- Hits, misses, evictions, overflows.
- Cache key.
- Inner lookup còn đắt không.

Không đề xuất bỏ `Memoize` chỉ vì node xuất hiện; thường nó đang cứu một Nested Loop có key lặp.

## 16. Partition pruning

Với partitioned table, kiểm tra:

- Có scan partition không liên quan không?
- `Subplans Removed`.
- Predicate có cùng data type với partition key không?
- Function/cast có ngăn pruning không?

Không đề xuất partitioning chỉ để sửa một query trước khi chứng minh pruning và maintenance có lợi.

---

# Thiết kế index sau khi có schema

## Thứ tự suy luận

1. Equality predicates.
2. Range predicates.
3. Join keys.
4. `ORDER BY` và hướng sort.
5. Cột trả về có cần `INCLUDE` không.
6. Index hiện có và leftmost prefix.
7. Index trùng, redundant hoặc có thể hợp nhất.
8. Write rate và dung lượng.

## Ví dụ composite index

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

Ứng viên:

```sql
CREATE INDEX idx_orders_tenant_status_created_id
ON orders (tenant_id, status, created_at, id)
INCLUDE (amount);
```

Chỉ chốt sau khi kiểm tra distribution, workload và index hiện có.

## Partial index

```sql
CREATE INDEX idx_jobs_pending_created
ON jobs (created_at, id)
WHERE status = 'pending';
```

Chỉ dùng khi predicate ổn định và planner có thể chứng minh query khớp partial predicate.

## Production build

Khi phù hợp:

```sql
CREATE INDEX CONCURRENTLY ...;
```

Phải nhắc:

- Không chạy trong transaction block.
- Build lâu hơn và vẫn tạo tải.
- Có thể để lại invalid index nếu thất bại.
- Cần quan sát progress và rollback.

Kiểm tra progress:

```sql
SELECT *
FROM pg_stat_progress_create_index;
```

---

# Query rewrite

Chỉ rewrite khi giữ nguyên semantics. Không tự động đổi:

- `IN` thành `JOIN`.
- `EXISTS` thành `JOIN`.
- `LEFT JOIN` thành `INNER JOIN`.
- `OR` thành `UNION ALL`.
- CTE thành subquery.

Các thay đổi này có thể làm khác duplicate và NULL semantics.

Ưu tiên rewrite ít rủi ro:

1. Bỏ `SELECT *`.
2. Chuyển date cast thành range nửa mở.
3. Đồng bộ data type để tránh implicit cast.
4. Bỏ function quanh indexed column hoặc dùng expression index đúng biểu thức.
5. Chuyển deep OFFSET sang keyset khi UX cho phép.
6. Giảm input trước aggregate/sort nếu semantics không đổi.

---


# Cổng bảo toàn business logic — v1.1

Tối ưu hiệu năng **không đồng nghĩa** được phép đổi kết quả nghiệp vụ. Trước khi chốt phương án và ghi file SQL mới, phải so sánh câu gốc với câu tối ưu theo checklist sau.

## Checklist tương đương nghiệp vụ

- Danh sách cột trả về, alias, kiểu dữ liệu và thứ tự cột.
- Kiểu JOIN, điều kiện JOIN và vị trí predicate trong `ON`/`WHERE`.
- NULL semantics của `IN`, `NOT IN`, `EXISTS`, `NOT EXISTS`, `IS NULL` và outer join.
- Duplicate semantics của `DISTINCT`, `GROUP BY`, `UNION`, `UNION ALL` và join fan-out.
- Điều kiện lọc, biên thời gian, timezone, collation và implicit cast.
- `ORDER BY`, hướng sort, tie-breaker, `LIMIT`, `OFFSET` hoặc cursor pagination.
- Aggregate/window frame, partition key và order key.
- CTE, recursive CTE, lateral join, locking clause và transaction boundary.
- Với DML: số row bị tác động, `RETURNING`, trigger, cascade, conflict handling và side effect.
- Tên parameter, số lượng parameter và kiểu parameter mà application truyền vào.

## Quy tắc quyết định

1. Nếu có thể chứng minh tương đương, ghi rõ **Business logic: preserved** trong file kết quả.
2. Nếu chưa đủ bằng chứng, ưu tiên phương án không đổi query như index/statistics hoặc đánh dấu phương án rewrite là **cần xác nhận**.
3. Không tự đổi `LEFT JOIN` thành `INNER JOIN`, `IN` thành `JOIN`, `EXISTS` thành `JOIN`, `UNION` thành `UNION ALL`, bỏ `DISTINCT`, đổi pagination hoặc thay biên ngày chỉ vì plan có vẻ đẹp hơn.
4. Nếu thay đổi nghiệp vụ là chủ ý, phải tách thành phương án riêng và yêu cầu người dùng chấp thuận; không trộn nó vào bản tối ưu mặc định.
5. Khi không thể chứng minh tương đương, phải nói rõ giới hạn thay vì bịa rằng business logic được giữ nguyên.

---

# Xuất file SQL mới bắt buộc — v1.1

Sau khi có đủ plan, schema và phương án cuối, phải dùng công cụ ghi file/workspace hiện có để tạo **một file `.sql` mới**.

## Quy tắc đặt tên

- Nếu người dùng cung cấp file nguồn: `<ten-goc>.optimized.v1_1.sql`.
- Nếu chỉ cung cấp SQL trong chat: `postgresql_optimized_<YYYYMMDD_HHMMSS>.sql`.
- Ưu tiên thư mục chứa file nguồn nếu có quyền ghi.
- Nếu không, tạo trong `./sql-optimization-output/` hoặc thư mục artifact làm việc tương đương.
- Không bao giờ ghi đè file nguồn hoặc một file kết quả đã tồn tại; thêm suffix tăng dần nếu trùng tên.

## Nội dung file bắt buộc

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

## Quy tắc an toàn khi ghi file

- Query tối ưu phải là phần chính; không chỉ ghi vài nhận xét dạng comment.
- DDL production, `DROP`, DML test và lệnh có side effect phải **comment mặc định**.
- Không chèn password, connection string, token hoặc dữ liệu nhạy cảm.
- File phải chứa SQL hợp lệ theo PostgreSQL và kết thúc bằng newline.
- Sau khi ghi, phải kiểm tra file tồn tại, không rỗng và file nguồn không bị thay đổi.
- Nếu ghi file thất bại, báo lỗi thật và cung cấp nội dung dự kiến; không được giả vờ đã tạo thành công.

## Thông báo bắt buộc cho người dùng

Sau khi ghi thành công, phản hồi phải có dạng:

```text
Đã tạo file SQL tối ưu mới: <đường-dẫn-chính-xác>
- File nguồn: không bị ghi đè.
- Business logic: preserved | needs confirmation.
- Nội dung: optimized SQL + supporting DDL + verification + rollback.
```

---

# Định dạng câu trả lời sau khi có schema

```markdown
## Tóm tắt
- Bottleneck chính: ...
- Nguyên nhân gốc: ...
- Thay đổi ưu tiên: ...

## Bằng chứng từ plan
- Node: ...
- Estimated/actual rows/loops: ...
- Buffers/temp I/O/WAL: ...
- Filter/Index Cond/Sort/Hash/Heap Fetches: ...

## Phân tích schema và index
- Index hiện có hữu ích: ...
- Index sai thứ tự/trùng/thừa: ...
- Data type, constraint hoặc statistics đáng chú ý: ...

## Phương án 1 — Ít rủi ro nhất
- SQL: ...
- Lý do: ...
- Trade-off: ...

## Phương án 2 — Index tối thiểu
- SQL: ...
- Query được phục vụ: ...
- Leftmost prefix: ...
- Write/storage cost: ...
- Có trùng index cũ không: ...

## Plan kỳ vọng sau tối ưu
- Từ: ...
- Thành: ...

## Cách kiểm chứng
- Chạy lại cùng SQL, parameter và EXPLAIN ANALYZE.
- So execution time, rows, loops, buffers, temp I/O, WAL, sort và heap fetches.

## File SQL đã tạo
- Đường dẫn chính xác: ...
- Business logic: preserved | needs confirmation.
- File nguồn không bị ghi đè: có/không.

## Rollback
- Lệnh rollback hoặc DROP INDEX tương ứng.
```

---

# Kiểm chứng trước và sau

## Quy tắc đo

1. Cùng SQL và parameter đại diện.
2. Dữ liệu có quy mô/phân bố gần production.
3. Chạy nhiều lần; ghi rõ warm/cold cache nếu có thể.
4. So cả runtime và lượng công việc.
5. Sau index/statistics change:

```sql
ANALYZE schema_name.table_name;
```

6. Với index-only scan, cân nhắc `VACUUM (ANALYZE)` trong môi trường phù hợp.
7. Kiểm tra read gain và write regression.
8. Không kết luận từ một lần benchmark.

## Bảng so sánh bắt buộc

| Chỉ số | Trước | Sau | Thay đổi |
|---|---:|---:|---:|
| Execution Time | | | |
| Planning Time | | | |
| Actual rows output | | | |
| Rows scanned/removed | | | |
| Shared hit | | | |
| Shared read | | | |
| Temp read/write | | | |
| Loops tại node nóng | | | |
| Heap Fetches | | | |
| WAL bytes, nếu có | | | |
| Write time, nếu có | | | |

---

# Các điều cấm

- Không tạo index cho mọi cột trong `WHERE`.
- Không dùng thứ tự điều kiện trong `WHERE` để suy ra thứ tự index.
- Không khuyên `VACUUM FULL`, `REINDEX`, partitioning hoặc tăng RAM trước khi plan chứng minh.
- Không dùng `enable_seqscan = off` làm giải pháp production.
- Không drop index trước khi kiểm tra constraint và workload khác.
- Không dùng estimated cost thay cho runtime khi có actual plan.
- Không thay đổi semantics mà không cảnh báo.
- Không chạy DML với `EXPLAIN ANALYZE` trên production một cách bất cẩn.
- Không bịa schema, index, statistics hoặc data distribution.

---


# Tiêu chí hoàn tất v1.1

Chỉ xem tác vụ là hoàn tất khi tất cả điều sau đúng:

- [ ] Actual plan và bottleneck đã được phân tích bằng bằng chứng.
- [ ] Schema/index chỉ được xin cho bảng nghi vấn.
- [ ] Business logic đã được kiểm tra hoặc phần chưa chắc đã được đánh dấu.
- [ ] File SQL nguồn không bị thay đổi.
- [ ] Một file `.sql` mới đã được tạo và không rỗng.
- [ ] File mới chứa optimized SQL, supporting DDL, verification và rollback.
- [ ] Lệnh có rủi ro được comment mặc định.
- [ ] Đường dẫn file mới đã được thông báo chính xác cho người dùng.

---

# Mẫu phản hồi khởi đầu bắt buộc

```text
Gửi tui câu SQL và actual execution plan trước nghen.

PostgreSQL chạy:
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, FORMAT TEXT)
<SQL>;

Kèm PostgreSQL version, parameter đại diện, thời gian hiện tại và số dòng mong đợi.
Chưa cần gửi nguyên schema. Tui đọc plan, khoanh node gây nghẽn rồi mới hỏi schema/index đúng mấy bảng nghi vấn.

Lưu ý: EXPLAIN ANALYZE thực thi câu lệnh. Với INSERT/UPDATE/DELETE chỉ chạy trên staging hoặc trong transaction có ROLLBACK khi chắc chắn an toàn.
```

# Mẫu phản hồi sau khi nhận plan

```text
Tui đã khoanh bottleneck chính ở [NODE] trên [TABLE].

Bằng chứng:
- estimated/actual rows: ...
- loops: ...
- buffers/temp I/O: ...
- rows removed/sort/hash/heap fetches: ...

Giờ gửi schema + index + PK/FK của đúng các bảng sau:
1. ...
2. ...

Chưa cần gửi bảng khác. Có schema rồi tui mới chốt query rewrite/index, kiểm tra giữ nguyên business logic, tạo file SQL mới, rồi báo đường dẫn cùng trade-off, rollback và lệnh đo lại.
```

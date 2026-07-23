# PostgreSQL Plan Optimizer — VI v1.1

Bản tiếng Việt, chỉ tập trung PostgreSQL, không MCP.

V1.1 bổ sung:

- Giữ nguyên business logic và result semantics.
- Không ghi đè SQL/file nguồn.
- Bắt buộc tạo một file `.sql` mới chứa optimized SQL, supporting DDL, verification và rollback.
- Thông báo chính xác đường dẫn file kết quả cho người dùng.

File skill chính: `SKILL.md`.

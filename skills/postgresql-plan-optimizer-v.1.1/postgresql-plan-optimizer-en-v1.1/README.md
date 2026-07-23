# PostgreSQL Plan Optimizer — EN v1.1

English PostgreSQL-only version without MCP.

V1.1 adds:

- Preserve business logic and result semantics.
- Never overwrite the source SQL/file.
- Always create a new `.sql` file containing optimized SQL, supporting DDL, verification, and rollback.
- Notify the user of the exact output path.

Main skill file: `SKILL.md`.

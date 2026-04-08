# 08 - Databases And Data Engineering

## 1. Relational Fundamentals

- Tables, rows, columns, keys, constraints.
- Normalization basics and practical denormalization trade-offs.

## 2. SQL Core Mastery

- `SELECT`, `JOIN`, `GROUP BY`, `HAVING`, subqueries, CTEs.
- Window functions for advanced analytics.

Deep usage:
- Always inspect query plans for non-trivial queries.

## 3. Transactions And Isolation

- ACID principles.
- Isolation levels and common anomalies.
- Commit/rollback discipline.

Deep usage:
- Design transaction boundaries around business consistency.

## 4. Indexing Strategy

- B-tree basics, index selectivity, covering indexes.
- Too many indexes hurt writes.

Deep usage:
- Choose indexes by read patterns and measured bottlenecks.

## 5. Python DB Access

- DB-API basics (`cursor`, parameterized queries).
- Use parameterized SQL to prevent injection.
- Connection pooling in production apps.

## 6. ORM Fundamentals

- Map domain models to tables.
- Understand lazy loading, eager loading, N+1 query trap.

Deep usage:
- Balance ORM convenience with explicit SQL for critical paths.

## 7. Migrations And Schema Evolution

- Use migration tools for controlled schema changes.
- Backward-compatible migrations for zero/minimal downtime.

## 8. Data Validation And Integrity

- App-level validation + DB-level constraints.
- Never rely on only one layer.

## 9. Caching Basics

- Cache read-heavy paths.
- Define invalidation strategy first.

## 10. Data Pipeline Basics

- ETL/ELT patterns, idempotent jobs, retry strategy.
- Track lineage and data quality checks.

## Mini-Labs

1. Build SQL schema + CRUD Python layer.
2. Detect and fix an N+1 query issue.
3. Add migration and rollback plan.

---
applyTo: "prisma/migrations/**/*.sql,migrations/**/*.sql"
description: "Database migration safety rules"
---

# Migration Safety Rules

Migrations run in production. A bad migration can cause downtime or data loss. Be paranoid.

## Naming

Use descriptive names in the format `verb_noun_detail`:

Good:
- `add_user_email_unique_index`
- `rename_orders_status_to_state`
- `drop_legacy_session_table`

Bad:
- `update`
- `fix`
- `migration_2`

## Safety Rules

### Never Do These in One Migration

- Rename a column (write-path still references old name)
- Change a column type destructively (e.g., `VARCHAR` to `INT`)
- Add a `NOT NULL` column without a default (breaks inserts)
- Drop a column used by running code

### Do These Instead (Phased)

**Renaming a column:**
1. Migration 1: Add new column, copy data, make code write to both
2. Deploy
3. Migration 2: Switch code to read from new column
4. Deploy
5. Migration 3: Drop the old column
6. Deploy

**Adding a required column:**
1. Migration 1: Add column with default
2. Deploy
3. Backfill data for existing rows
4. Migration 2: Drop the default, mark as `NOT NULL`
5. Deploy

## Index Creation

- For large tables: use `CREATE INDEX CONCURRENTLY` in Postgres (no lock)
- For small tables: regular `CREATE INDEX` is fine
- Always test index creation time on a copy of production data

## Large Table Updates

- Avoid `UPDATE ... WHERE ...` that touches millions of rows in one transaction
- Batch updates: process 1000-10000 rows at a time
- Run during low-traffic windows if possible

## Destructive Operations

Every `DROP TABLE`, `DROP COLUMN`, `TRUNCATE`, or bulk `DELETE` must:

1. Be reviewed by at least two engineers
2. Have a recovery plan documented
3. Be run during a scheduled maintenance window (for critical data)
4. Have the data backed up or verifiably archived

## Testing

Before merging any migration:

- Test on a copy of production data
- Measure execution time
- Verify rollback procedure (for destructive changes)
- Run the full test suite with the new schema

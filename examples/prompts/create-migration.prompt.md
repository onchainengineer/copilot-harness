---
description: "Create and apply a new database migration"
name: create-migration
agent: agent
argument-hint: "Migration name (e.g., add_user_email_index)"
---

Create a new Prisma migration named `${input:migrationName:e.g., add_user_email_index}`.

## Process

1. **Ask me** what schema changes are needed (unless I have already specified)
2. **Update** `prisma/schema.prisma` with the changes
3. **Run** `npx prisma migrate dev --name ${input:migrationName}`
4. **Verify** the generated migration in `prisma/migrations/<timestamp>_${input:migrationName}/migration.sql`
5. **Review** the SQL for safety issues per `.github/instructions/migrations.instructions.md`
6. **Update** the repository layer in `lib/db/` if new models or fields were added

## Safety Checks

Before running the migration, verify:

- [ ] No column renames in one step (use phased rename pattern)
- [ ] No `NOT NULL` columns added without defaults
- [ ] No column drops for columns still in use
- [ ] Indexes created with `CONCURRENTLY` for large tables (manual edit after generation)
- [ ] Destructive operations (DROP, TRUNCATE) are intentional and safe

## After Applying

- Run `npm test` to ensure nothing broke
- Run `npx prisma generate` to update the client
- Update any affected repository functions in `lib/db/`
- Report the created migration file path

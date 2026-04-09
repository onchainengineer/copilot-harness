---
applyTo: "lib/db/**/*.ts,prisma/**/*.prisma,**/migrations/*.sql"
description: "Database and Prisma conventions"
---

# Database Rules

## Query Layer

- All queries go through repository functions in `lib/db/`
- One file per entity: `lib/db/users.ts`, `lib/db/orders.ts`
- Export named functions, not a class
- Functions take a Prisma client or transaction as the first argument for testability

```ts
import { PrismaClient, Prisma } from '@prisma/client';

export async function findUserByEmail(
  db: PrismaClient | Prisma.TransactionClient,
  email: string
) {
  return db.user.findUnique({ where: { email } });
}
```

## Transactions

- Use transactions for any multi-step write
- Never rely on application-level "rollback" — use DB transactions

```ts
await db.$transaction(async (tx) => {
  const user = await createUser(tx, userData);
  await createProfile(tx, user.id, profileData);
  await logAudit(tx, 'user.created', user.id);
});
```

## Schema Rules

Every table must have:

- `id` — primary key, `@default(cuid())` unless there is a business reason otherwise
- `createdAt` — `DateTime @default(now())`
- `updatedAt` — `DateTime @updatedAt`

Index:

- All foreign keys
- All columns used in `WHERE` clauses
- Columns used in `ORDER BY`

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  orders    Order[]

  @@index([createdAt])
}
```

## Migrations

- Name migrations descriptively: `add_user_email_index`, not `update_schema`
- Never modify a migration after it has been applied to any environment
- Test migrations on a copy of production data for destructive operations
- Include both "up" and "down" where possible (goose-style)

## Error Handling

- Catch `Prisma.PrismaClientKnownRequestError` for expected errors (unique constraint, not found)
- Re-throw unknown errors for the top-level handler to log and return 500

```ts
try {
  await db.user.create({ data });
} catch (e) {
  if (e instanceof Prisma.PrismaClientKnownRequestError && e.code === 'P2002') {
    throw new AppError('CONFLICT', 'Email already exists');
  }
  throw e;
}
```

## What NOT to Do

- Do not import `@prisma/client` in routes or components (use the repository layer)
- Do not use raw SQL unless there is no alternative (and document why)
- Do not add `onDelete: NoAction` without understanding the implications
- Do not change enum values in migrations — add new ones instead
- Do not remove columns without a phased deprecation

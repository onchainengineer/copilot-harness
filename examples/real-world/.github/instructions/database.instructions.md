---
applyTo: "lib/db/**/*.ts,prisma/**/*.prisma"
description: "Database conventions"
---

# Database Rules

- All queries go through repository functions in `lib/db/`
- Use transactions for multi-step writes
- Every table has `id`, `createdAt`, `updatedAt`
- Index all foreign keys and WHERE columns
- Handle `PrismaClientKnownRequestError` explicitly
- Never import `@prisma/client` outside `lib/db/`
- Name migrations descriptively: `add_user_email_index`
- Never modify applied migrations

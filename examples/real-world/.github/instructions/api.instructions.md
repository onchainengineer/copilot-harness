---
applyTo: "app/api/**/*.ts"
description: "API route conventions"
---

# API Route Rules

- Validate all input with Zod `safeParse`
- Call `requireAuth()` at the top of protected routes
- Errors return `{ error: { code, message } }` with proper HTTP status
- Log requests with `lib/logger.ts`
- Business logic goes in service layer, not handlers
- Database queries go through repository layer in `lib/db/`
- Rate limit sensitive operations via `lib/rate-limit.ts`

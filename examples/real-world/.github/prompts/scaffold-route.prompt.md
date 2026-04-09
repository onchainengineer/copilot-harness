---
description: "Scaffold a new API route"
name: scaffold-route
agent: agent
argument-hint: "HTTP method and path (e.g., POST /api/users)"
---

Scaffold a new API route: `${input:route:e.g., POST /api/users}`

## Generate

1. Route handler in `app/api/...` following Next.js App Router convention
2. Zod schema for request validation (inline in the route file)
3. Service function in `lib/services/` if business logic is non-trivial
4. Integration test in the same directory

## Requirements

Follow `.github/instructions/api.instructions.md`:

- Validate input with Zod `safeParse`
- Call `requireAuth()` if protected
- Use structured error responses
- Log with `lib/logger.ts`
- Use repository functions for DB access (do not import Prisma directly)

## After Generating

- Run `npm run typecheck` to verify types
- Run the specific test to verify it passes
- Report the created files

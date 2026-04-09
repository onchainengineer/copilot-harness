---
applyTo: "app/api/**/*.ts,src/api/**/*.ts"
description: "API route conventions"
---

# API Route Rules

## Structure

Every route file contains:

1. Zod schema for input validation
2. The handler function
3. Any helper functions used only by this route

```ts
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';
import { requireAuth } from '@/lib/auth';
import { logger } from '@/lib/logger';

const schema = z.object({
  name: z.string().min(1).max(100),
  email: z.string().email(),
});

export async function POST(req: NextRequest) {
  const user = await requireAuth(req);

  const body = await req.json();
  const parsed = schema.safeParse(body);
  if (!parsed.success) {
    return NextResponse.json(
      { error: { code: 'INVALID_INPUT', message: parsed.error.message } },
      { status: 400 }
    );
  }

  logger.info('creating user', { userId: user.id });

  // ... business logic via service layer
}
```

## Authentication

- Use `requireAuth()` from `lib/auth.ts` at the top of every protected route
- Public routes must be explicitly marked in a comment
- Never trust `req.headers.get('user-id')` — always verify tokens

## Validation

- Every request body must be validated with Zod
- Every query parameter must be validated if used
- Use `safeParse` to get structured errors, not `parse` which throws

## Errors

- All errors return `{ error: { code, message } }` with appropriate HTTP status
- Use error codes (strings), not numeric codes
- Never expose stack traces or internal details to the client
- Log errors with context before returning

Standard error codes:
- `INVALID_INPUT` — 400
- `UNAUTHORIZED` — 401
- `FORBIDDEN` — 403
- `NOT_FOUND` — 404
- `CONFLICT` — 409
- `RATE_LIMITED` — 429
- `INTERNAL` — 500

## Logging

- Log every request start and completion
- Include `userId`, `requestId`, and relevant resource IDs
- Never log passwords, tokens, or PII
- Use `logger.error(msg, { error })` for errors, `logger.info(msg, {...})` for success

## Rate Limiting

- Sensitive operations (login, signup, password reset) must have rate limiting
- Use `rateLimit()` helper from `lib/rate-limit.ts`

## What NOT to Do

- Do not put business logic in route handlers (use service layer)
- Do not query the database directly (use repository layer)
- Do not call external APIs without timeout and retry config
- Do not catch errors silently — log and re-throw or return error response

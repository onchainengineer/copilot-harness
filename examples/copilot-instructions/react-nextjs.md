# Example: copilot-instructions.md for a Next.js + React project

> Copy this to `.github/copilot-instructions.md` and customize.

---

# Acme Dashboard

## Overview

Customer analytics dashboard built with Next.js 15 (App Router), TypeScript, Prisma, and PostgreSQL. Deployed on Vercel. Serves enterprise customers managing product usage metrics.

## Tech Stack

- **Framework**: Next.js 15 with App Router (no Pages Router)
- **Language**: TypeScript 5.x strict mode
- **Database**: PostgreSQL 16 with Prisma ORM
- **Styling**: Tailwind CSS 4
- **UI Components**: Radix UI primitives with custom wrappers in `components/ui/`
- **Forms**: react-hook-form + Zod resolvers
- **Testing**: Vitest + React Testing Library + Playwright (E2E)
- **Deployment**: Vercel with preview deployments per PR

## Commands

| Command | Purpose |
|---------|---------|
| `npm install` | Install dependencies |
| `npm run dev` | Start dev server on port 3000 |
| `npm test` | Run Vitest unit tests |
| `npm run test:e2e` | Run Playwright E2E tests |
| `npm run lint` | ESLint + Prettier check |
| `npm run typecheck` | TypeScript compiler (no emit) |
| `npm run build` | Production build |
| `npx prisma migrate dev` | Create and apply migration |
| `npx prisma generate` | Regenerate Prisma client |

## Architecture

- `app/` — Next.js App Router pages, layouts, and API routes
  - `app/api/` — REST API routes (one file per endpoint)
  - `app/(dashboard)/` — Authenticated dashboard routes
  - `app/(marketing)/` — Public marketing pages
- `components/` — React components
  - `ui/` — Primitives (Button, Input, Modal)
  - `features/` — Feature-specific components
- `lib/` — Utilities, API clients, database
  - `lib/db.ts` — Prisma client singleton
  - `lib/auth.ts` — Clerk authentication helpers
  - `lib/logger.ts` — Structured logging
- `prisma/` — Schema and migrations

## Global Conventions

- Server components by default, `"use client"` only when needed
- All API input validated with Zod schemas (define inline in route files)
- Database queries go through `lib/db.ts`, never import `@prisma/client` in components
- Error boundaries at route level in `error.tsx`
- Loading UI in `loading.tsx`
- Named exports only, no default exports (except Next.js conventions like `page.tsx`)
- Conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`

## Testing Rules

- Unit tests: Vitest, co-located as `*.test.ts` or `*.test.tsx`
- E2E tests: Playwright in `e2e/` directory
- Test user behavior, not implementation details
- Use `@testing-library/react` queries (`getByRole`, `getByLabelText`)
- Mock external services with `vi.mock()`

## Before Declaring Work Complete

- Run `npm test` and verify all tests pass
- Run `npm run lint` and fix any errors
- Run `npm run typecheck` and fix any type errors
- Verify the dev server still starts without warnings

## Things to Avoid

- Do not use `useEffect` for data fetching (use server components or SWR)
- Do not use `any` type (use `unknown` and narrow)
- Do not import from `@prisma/client` directly in components
- Do not add new npm dependencies without discussing in an issue first
- Do not use `React.FC` type (prefer explicit prop types)
- Do not import from `@radix-ui/*` directly (use wrapped components in `components/ui/`)
- Do not use inline styles (use Tailwind classes)
- Do not commit `.env` files or secrets

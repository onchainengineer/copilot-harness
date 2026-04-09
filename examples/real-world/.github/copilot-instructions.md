# Acme Dashboard

## Overview

Customer analytics dashboard built with Next.js 15 (App Router), TypeScript, Prisma, and PostgreSQL.

## Tech Stack

- Next.js 15 with App Router
- TypeScript 5.x strict mode
- Prisma 5 with PostgreSQL 16
- Tailwind CSS 4
- Vitest + React Testing Library
- Zod for validation

## Commands

- `npm run dev` — Dev server on port 3000
- `npm test` — Vitest unit tests
- `npm run lint` — ESLint + Prettier
- `npm run typecheck` — TypeScript check
- `npm run build` — Production build
- `npx prisma migrate dev` — Create migration

## Architecture

- `app/` — Next.js App Router pages and API routes
- `components/` — React components (ui/ primitives, features/ specific)
- `lib/` — Shared utilities, database client, API helpers
- `prisma/` — Schema and migrations

## Global Rules

- Server components by default, `"use client"` only when needed
- All API input validated with Zod
- Database queries go through `lib/db.ts`
- Named exports only, no default exports (except Next.js conventions)
- Conventional commits: feat, fix, docs, chore, refactor, test

## Before Declaring Work Complete

- Run `npm test` and verify tests pass
- Run `npm run lint` and fix errors
- Run `npm run typecheck` and fix type errors

## Things to Avoid

- Do not use `useEffect` for data fetching
- Do not use `any` type
- Do not import from `@prisma/client` directly in components
- Do not use inline styles (Tailwind only)

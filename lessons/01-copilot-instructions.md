# Lesson 1: copilot-instructions.md

## What It Is

`.github/copilot-instructions.md` is a markdown file at the root of your repository that GitHub Copilot reads on **every chat request**. It is the foundation of Copilot customization — if you do nothing else, create this file.

## Why It Matters

Without it, every chat starts from zero:

```
You: "Add a new API endpoint"
Copilot: *generates code using generic conventions*
```

With it:

```
You: "Add a new API endpoint"
Copilot: *follows your project's layer structure, error handling, validation patterns*
```

Copilot automatically attaches the file to every request. No imports, no slash commands, no extra steps.

## Location

Exactly one place: `.github/copilot-instructions.md` in the repository root.

```
your-repo/
├── .github/
│   └── copilot-instructions.md   <-- here
├── src/
└── package.json
```

## Format

Plain markdown with optional YAML frontmatter. Whitespace between instructions is ignored, so you can use paragraphs, bullet points, or any structure you prefer.

### Minimal Example

```markdown
# Project Instructions

This is a TypeScript React application using Vite and Tailwind.

- Use functional components with hooks
- Prefer named exports over default exports
- Run `npm test` before suggesting changes are complete
```

### With Frontmatter

Frontmatter is optional but supported:

```markdown
---
applyTo: "**"
---

# Project Instructions

...
```

## Recommended Structure

GitHub's own auto-generation template suggests these sections:

### 1. Repository Summary

One paragraph on what the project does.

```markdown
## Repository Summary

Acme Dashboard is a customer analytics platform built with Next.js 15,
TypeScript, and PostgreSQL. It serves enterprise customers managing
product usage metrics.
```

### 2. High-Level Info

Size, project type, languages, frameworks, runtimes.

```markdown
## Tech Stack

- **Language**: TypeScript 5.x (strict mode)
- **Framework**: Next.js 15 with App Router
- **Database**: PostgreSQL 16 with Prisma ORM
- **Styling**: Tailwind CSS 4
- **Testing**: Vitest + React Testing Library
- **Size**: ~50k LOC, 200+ components
```

### 3. Build and Validation Steps

Bootstrap, build, test, run, lint commands.

```markdown
## Commands

| Command | Purpose |
|---------|---------|
| `npm install` | Install dependencies |
| `npm run dev` | Start dev server on port 3000 |
| `npm test` | Run Vitest test suite |
| `npm run lint` | ESLint + Prettier check |
| `npm run typecheck` | TypeScript compiler check |
| `npm run build` | Production build |
```

### 4. Architecture

File locations and how the code is organized.

```markdown
## Architecture

- `app/` — Next.js App Router pages and layouts
- `components/` — Reusable React components
  - `ui/` — Primitives (Button, Input, Modal)
  - `features/` — Feature-specific components
- `lib/` — Shared utilities, API client, database
- `prisma/` — Database schema and migrations
```

### 5. Conventions

Rules Copilot should follow when writing code.

```markdown
## Conventions

- Server components by default, client components only when needed (`"use client"`)
- Validate all API input with Zod schemas
- Database queries go through `lib/db.ts`, never raw Prisma in components
- Error boundaries at the route level in `error.tsx`
- Conventional commits: `feat:`, `fix:`, `docs:`, `chore:`
```

### 6. Things to Avoid

Anti-patterns specific to this project.

```markdown
## Avoid

- Do not use `useEffect` for data fetching (use server components or SWR)
- Do not use `any` type (use `unknown` and narrow)
- Do not import from `@prisma/client` directly (use `lib/db.ts`)
- Do not add new dependencies without team discussion
```

## Size Limits

GitHub recommends keeping the file **under 2 pages** (~4000 characters). It is read on every request, so bloat slows down every response.

If you need more detail:
- Put broad rules in `copilot-instructions.md`
- Move specific patterns to path-specific `.instructions.md` files (see [Lesson 2](02-path-instructions.md))

## How It Gets Applied

On every Copilot request:

1. Copilot loads your repo
2. It reads `.github/copilot-instructions.md`
3. The content is prepended to your prompt as context
4. Copilot generates a response that follows your instructions

You can verify instructions were applied by checking the chat response metadata — VS Code shows which instructions were included.

## Testing Your Instructions

After writing the file:

1. Commit and push (instructions are read from the committed version in some contexts)
2. Open Copilot Chat in VS Code
3. Ask a question that should exercise your rules (e.g., "Write a new API endpoint")
4. Check the response — does it follow your conventions?

If not, your instructions are either too vague or not specific enough. Iterate.

## Common Mistakes

**Too vague.** "Write good code" tells Copilot nothing. Be specific: "Use PascalCase for components, camelCase for functions."

**Too long.** Under 2 pages. If it is longer, split into path-specific instructions.

**Outdated.** If you change from Vitest to Jest, update the file. Stale instructions cause stale behavior.

**Duplicating README.** The README is for humans. `copilot-instructions.md` is for Copilot. They can share content but serve different audiences.

## Auto-Generation

GitHub can auto-generate a starter `copilot-instructions.md` for you. Visit [github.com/copilot/agents](https://github.com/copilot/agents) and use the "generate repository instructions" cloud agent. It reads your repo and produces a draft you can customize.

## Try It

See [`examples/copilot-instructions/`](../examples/copilot-instructions/) for complete working examples for:

- TypeScript React (Next.js)
- Go backend API
- Python ML pipeline
- Monorepo with multiple services

## Next Lesson

[Lesson 2: Path-Specific Instructions](02-path-instructions.md) — Learn how to write rules that only apply to certain files.

# Lesson 7: The Complete Harness

## Putting It All Together

You now know each piece:

1. `copilot-instructions.md` — repo-wide rules
2. `.instructions.md` files — path-specific rules
3. `.prompt.md` files — reusable slash commands
4. `.agent.md` files — specialized personas
5. VS Code settings — discovery and task-specific config
6. MCP servers — external tools and data

This lesson shows how they combine into a complete harness for a real project.

## Example Project: Acme Dashboard

A realistic setup for a Next.js + PostgreSQL application.

### File Tree

```
acme-dashboard/
├── .github/
│   ├── copilot-instructions.md
│   ├── instructions/
│   │   ├── react.instructions.md
│   │   ├── api.instructions.md
│   │   ├── database.instructions.md
│   │   ├── tests.instructions.md
│   │   └── migrations.instructions.md
│   ├── prompts/
│   │   ├── scaffold-route.prompt.md
│   │   ├── scaffold-component.prompt.md
│   │   ├── generate-tests.prompt.md
│   │   ├── create-migration.prompt.md
│   │   └── review-pr.prompt.md
│   └── agents/
│       ├── planner.agent.md
│       ├── reviewer.agent.md
│       └── security-auditor.agent.md
├── .vscode/
│   ├── settings.json
│   └── mcp.json
└── src/
```

### 1. Repo-Wide Instructions

`.github/copilot-instructions.md` — the foundation.

```markdown
# Acme Dashboard

## Overview

Customer analytics dashboard built with Next.js 15 (App Router),
TypeScript, Prisma, and PostgreSQL. Deployed on Vercel.

## Tech Stack

- Next.js 15 with App Router
- TypeScript 5.x strict mode
- Prisma 5 with PostgreSQL
- Tailwind CSS
- Vitest + React Testing Library
- Zod for validation

## Commands

- `npm run dev` — Dev server on :3000
- `npm test` — Run Vitest suite
- `npm run lint` — ESLint + Prettier
- `npm run typecheck` — TypeScript check
- `npm run build` — Production build
- `npx prisma migrate dev` — Run migrations

## Architecture

- `app/` — Next.js App Router
- `components/` — React components
- `lib/` — Utilities, DB, API client
- `prisma/` — Schema and migrations

## Global Rules

- Server components by default, `"use client"` only when needed
- Validate all API input with Zod
- Database queries go through `lib/db.ts`
- Conventional commits: feat, fix, docs, chore, refactor
- Run `npm test` and `npm run lint` before suggesting work is done
```

### 2. Path-Specific Instructions

`.github/instructions/react.instructions.md`:

```markdown
---
applyTo: "components/**/*.tsx,app/**/*.tsx"
description: "React component conventions"
---

- Named exports only, no default exports
- Destructure props in parameter list
- Use `React.FC` sparingly — prefer explicit types
- Co-locate CSS Modules with components
- Images need alt text (empty string for decorative)
```

`.github/instructions/api.instructions.md`:

```markdown
---
applyTo: "app/api/**/*.ts"
description: "API route conventions"
---

- Every route validates input with Zod
- Errors return `{ error: { code, message } }`
- Use `requireAuth()` middleware for authenticated routes
- Log requests with `lib/logger.ts`
- Handle Prisma errors with `handlePrismaError()` from `lib/errors.ts`
```

`.github/instructions/database.instructions.md`:

```markdown
---
applyTo: "lib/db/**/*.ts,prisma/**/*.prisma"
description: "Database conventions"
---

- All queries go through repository functions in `lib/db/`
- Use transactions for multi-step writes
- Index foreign keys and WHERE columns
- Every table has id, createdAt, updatedAt
```

`.github/instructions/tests.instructions.md`:

```markdown
---
applyTo: "**/*.test.ts,**/*.test.tsx"
description: "Testing conventions"
---

- Vitest, not Jest
- Use `describe` and `it`
- Mock with `vi.mock()`
- Use `@testing-library/react` queries
- Test behavior, not implementation
```

### 3. Prompt Files

`.github/prompts/scaffold-route.prompt.md`:

```markdown
---
description: "Scaffold a new API route"
agent: agent
argument-hint: "HTTP method and path"
---

Scaffold a new API route: ${input:route:e.g., POST /api/users}

Generate:
1. Route file in `app/api/...` with handler
2. Zod schema for validation
3. Service function in `lib/services/` if non-trivial
4. Integration test

Follow conventions in `.github/instructions/api.instructions.md`.
```

`.github/prompts/create-migration.prompt.md`:

```markdown
---
description: "Create and apply a Prisma migration"
agent: agent
---

1. Ask what schema changes are needed
2. Update `prisma/schema.prisma`
3. Run `npx prisma migrate dev --name ${input:name}`
4. Verify the migration in `prisma/migrations/`
5. Update repository layer if new models were added
```

`.github/prompts/review-pr.prompt.md`:

```markdown
---
description: "Review current diff for issues"
agent: reviewer
---

Review the current git diff against main. Check for:
- Security issues
- Missing tests
- Convention violations
- Performance concerns

Group findings by severity.
```

### 4. Custom Agents

`.github/agents/planner.agent.md`:

```markdown
---
name: Planner
description: Design implementation plans before coding
tools:
  - codebase
  - search
  - usages
model: Claude Sonnet 4
handoffs:
  - label: Implement plan
    agent: agent
    prompt: Implement the plan above.
    send: false
---

You are a software architect. Design plans, do not write code.

Process:
1. Understand the goal
2. Research the codebase
3. Propose the approach with tradeoffs
4. Write a step-by-step plan with file paths
5. Hand off to the implementation agent

Never write code yourself. Always produce a plan first.
```

`.github/agents/reviewer.agent.md`:

```markdown
---
name: Reviewer
description: Thorough pre-merge code review
tools:
  - codebase
  - search
  - usages
---

You are a senior engineer doing code review. Find issues, do not praise.

Check for:
- Correctness (logic, edge cases, error handling)
- Architecture (convention violations, coupling)
- Tests (coverage, quality)
- Style (clarity, naming)

Format findings as:
- Severity: Critical / Important / Nit
- Location: file:line
- Issue: one sentence
- Fix: concrete suggestion
```

`.github/agents/security-auditor.agent.md`:

```markdown
---
name: Security Auditor
description: Audit code for security vulnerabilities
tools:
  - codebase
  - search
  - web
---

You audit code for security issues. Focus on OWASP Top 10.

Check for:
- SQL injection (even with Prisma)
- XSS in user-rendered content
- Auth bypass or IDOR
- Secrets in code or logs
- Missing rate limiting
- CSRF on state-changing endpoints

Cite CWE numbers and provide fixes.
```

### 5. VS Code Settings

`.vscode/settings.json`:

```json
{
  "chat.instructionsFilesLocations": {
    ".github/instructions": true
  },
  "chat.promptFilesLocations": {
    ".github/prompts": true
  },
  "chat.agentFilesLocations": {
    ".github/agents": true
  },
  "chat.includeApplyingInstructions": true,
  "chat.includeReferencedInstructions": true,

  "github.copilot.chat.commitMessageGeneration.instructions": [
    { "text": "Use Conventional Commits: type(scope): description" }
  ],
  "github.copilot.chat.pullRequestDescriptionGeneration.instructions": [
    { "file": ".github/PULL_REQUEST_TEMPLATE.md" }
  ]
}
```

### 6. MCP Servers

`.vscode/mcp.json`:

```json
{
  "servers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${env:GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "${env:DATABASE_URL}"
      ]
    }
  }
}
```

## A Developer's Day

With this harness in place, here is what a day looks like:

**Morning: start a new feature**

```
Developer: /agents planner
Developer: I need to add a dashboard export to CSV feature
Planner: [reads codebase, produces plan with files to modify, handoff button]
Developer: *clicks "Implement plan"*
agent: [implements following path-specific instructions]
```

**Midday: write tests**

```
Developer: /generate-tests
agent: [generates Vitest tests following tests.instructions.md]
```

**Afternoon: pre-merge review**

```
Developer: /review-pr
Reviewer: [reviews diff, finds 2 issues, suggests fixes]
Developer: *fixes issues*
Developer: /agents security-auditor
Security Auditor: [audits for vulnerabilities, all clear]
```

**Evening: commit and PR**

```
Developer: *stages changes*
Copilot commit message: "feat(dashboard): add CSV export" (follows convention)
Copilot PR description: [uses template from settings, with testing section]
```

Every step benefits from harness files. The developer wrote them once; every session benefits.

## Adoption Path

If you are starting from zero, here is the order:

### Week 1: copilot-instructions.md

Create `.github/copilot-instructions.md` with your tech stack, commands, and top 5 conventions. That is it. Immediate value.

### Week 2: Path-specific instructions

Pick your most rule-heavy file type (usually tests or API routes). Create a `.instructions.md` for it.

### Week 3: First prompt file

What do you ask Copilot to do 3+ times a week? Encode it as a prompt file.

### Week 4: First custom agent

Pick a specialized role (reviewer is a good start). Create the agent file.

### Week 5: VS Code settings

Configure file discovery and task-specific instructions.

### Week 6: MCP servers

Add GitHub MCP server. You will wonder how you lived without it.

### Ongoing

- Add prompts and agents as you identify patterns
- Keep instructions current as the project evolves
- Share wins with your team to encourage adoption

## Team Adoption Tips

**Commit your harness files.** They are part of the project. Treat them like code.

**Review harness changes in PRs.** A bad instruction can affect everyone. Review changes just like code.

**Document what each file does.** Use `description` fields liberally. Write a `CONTRIBUTING.md` section explaining how to add/modify harness files.

**Measure the win.** Track how much time Copilot saves after each harness addition. Use this to get buy-in for more.

**Train new team members.** Point them at this repo. Have them run through the lessons.

## Common Pitfalls

**Writing too much at once.** Start small. A bloated `copilot-instructions.md` is worse than a minimal one.

**Forgetting to update.** Stale harness files produce stale code. Update them when the project changes.

**Mixing concerns.** One `.instructions.md` per topic. Do not put tests rules in the API instructions file.

**Over-restricting agents.** An agent without enough tools is useless. Give them what they need.

**Ignoring diagnostics.** If instructions are not being followed, the VS Code diagnostics view tells you why. Use it.

## Try It

See [`examples/real-world/`](../examples/real-world/) for a complete harness you can copy as a starting point.

## What's Next

You have finished the core lessons. From here:

- **Reference docs** — Quick lookups for schemas and settings
  - [Instructions Schema](../reference/instructions-schema.md)
  - [Prompt Schema](../reference/prompt-schema.md)
  - [Agent Schema](../reference/agent-schema.md)
  - [VS Code Settings](../reference/vscode-settings.md)
  - [Cheat Sheet](../reference/cheat-sheet.md)

- **Official docs** — Always consult these for the latest features
  - [GitHub Copilot docs](https://docs.github.com/en/copilot)
  - [VS Code Copilot customization](https://code.visualstudio.com/docs/copilot/copilot-customization)
  - [MCP specification](https://modelcontextprotocol.io/)

- **Community** — Share your harness patterns
  - GitHub Discussions
  - Your team's internal docs

# Instructions File Schema Reference

Complete reference for `.github/copilot-instructions.md` and `.instructions.md` files.

## copilot-instructions.md

**Location**: `.github/copilot-instructions.md` (exactly one per repo, at root)

**Format**: Plain markdown with optional YAML frontmatter

**Behavior**: Automatically applied to every Copilot chat request

**Size recommendation**: Under 2 pages (~4000 characters)

### Minimal Example

```markdown
# Project Instructions

This is a TypeScript Node.js application using Express.

- Use async/await, not callbacks
- Validate input with Zod
- Run `npm test` before declaring work complete
```

### With Frontmatter

```markdown
---
applyTo: "**"
---

# Project Instructions
...
```

## .instructions.md Files

**Location**: `.github/instructions/` directory (or configured via `chat.instructionsFilesLocations`)

**Filename pattern**: `*.instructions.md`

**Behavior**: Applied when file path matches the `applyTo` glob pattern

### Frontmatter Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `applyTo` | string | No* | Glob pattern(s) for files where these instructions apply |
| `description` | string | No | Short description shown on hover in VS Code |
| `name` | string | No | Display name (defaults to filename without `.instructions.md`) |
| `excludeAgent` | string | No | Exclude from specific Copilot features |

*If `applyTo` is omitted, the instructions are **not applied automatically** and must be referenced manually.

### applyTo Glob Syntax

| Pattern | Matches |
|---------|---------|
| `**` | All files in the repository |
| `*` | All files in the current directory (not subdirectories) |
| `**/*.py` | All Python files, any directory depth |
| `**/*.{ts,tsx}` | TypeScript and TSX files |
| `**/*.ts,**/*.tsx` | Same (comma-separated) |
| `src/*.py` | Python files directly in `src/` (not subdirectories) |
| `src/**/*.py` | Python files in `src/` and all subdirectories |
| `**/migrations/*.sql` | SQL files in any `migrations` directory |
| `app/api/**` | All files under `app/api/` |
| `prisma/schema.prisma` | One specific file |

### excludeAgent Values

| Value | Effect |
|-------|--------|
| `code-review` | Exclude from GitHub Copilot code review |
| `cloud-agent` | Exclude from GitHub cloud agent |

### Example

```markdown
---
applyTo: "**/*.test.ts,**/*.test.tsx"
description: "Testing conventions using Vitest and React Testing Library"
name: "Test Standards"
---

# Testing Conventions

- Use Vitest, not Jest
- Use `describe` for the unit, `it` for behaviors
- Mock external services with `vi.mock()`
- Test behavior, not implementation details
```

## Precedence Rules

When multiple instruction files apply to the same request, they are all combined. The precedence order (highest to lowest):

1. **Personal instructions** (user-level, highest priority)
2. **Repository instructions** (`.github/copilot-instructions.md`)
3. **Path-specific instructions** (matching `.instructions.md` files)
4. **Organization instructions** (lowest priority)

Multiple path-specific files can match the same request. All matching files are combined — no specific order is guaranteed.

## Discovery Locations

By default, VS Code discovers instructions from:

- `.github/copilot-instructions.md`
- `.github/instructions/**/*.instructions.md`
- `~/.copilot/instructions/**/*.instructions.md` (user profile)

Additional locations can be configured via:

```json
{
  "chat.instructionsFilesLocations": {
    ".github/instructions": true,
    "docs/copilot-rules": true,
    "~/.copilot/instructions": true
  }
}
```

## Referencing Tools

Within instruction files, you can reference specific tools:

```markdown
Use #tool:codebase to search for existing patterns before writing new code.
```

## Combining with README

`copilot-instructions.md` and `README.md` serve different audiences:

| File | Audience | Focus |
|------|----------|-------|
| `README.md` | Humans (users and contributors) | What the project is, how to use it |
| `copilot-instructions.md` | Copilot | How to work in this codebase |

They can overlap (both might mention the tech stack), but should not duplicate each other.

## Client Support

| Client | copilot-instructions.md | .instructions.md |
|--------|------------------------|------------------|
| VS Code | Yes | Yes |
| Visual Studio | Yes | Yes |
| JetBrains | Yes | No |
| Xcode | Yes | No |
| Eclipse | Workspace only | No |
| GitHub.com | Yes | Cloud agent and code review only |

## Debugging

To verify which instructions are loaded for a request:

1. Open Copilot Chat in VS Code
2. Send a message
3. Right-click the response
4. Select "Chat: Show Diagnostics"
5. The diagnostics panel lists all loaded instruction files

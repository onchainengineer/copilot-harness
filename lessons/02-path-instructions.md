# Lesson 2: Path-Specific Instructions

## The Problem with One Big File

`.github/copilot-instructions.md` applies to every request. But many rules only matter for certain files:

- Test files need rules about mocking, fixtures, and assertion style
- API routes need rules about validation, authentication, error format
- Database queries need rules about indexing, migrations, transactions
- React components need rules about props, state, accessibility

Stuffing all of this into one file makes it too long and unfocused. Path-specific instructions solve this.

## What They Are

Files named `*.instructions.md` in `.github/instructions/` that apply **only when Copilot is working on matching files**.

```
.github/
├── copilot-instructions.md              # Always applied
└── instructions/
    ├── typescript.instructions.md       # Applied to TS files
    ├── tests.instructions.md            # Applied to test files
    ├── api.instructions.md              # Applied to API routes
    └── database.instructions.md         # Applied to DB code
```

Copilot reads the frontmatter of each file, checks if the current file matches, and applies the instructions that match.

## File Format

Each file has YAML frontmatter and markdown body:

```markdown
---
applyTo: "**/*.test.ts,**/*.test.tsx"
description: "Testing conventions"
---

# Testing Conventions

- Use Vitest, not Jest
- Use `describe` for component/function, `it` for behavior
- Mock external services with `vi.mock()`
- Never test implementation details, test behavior
- Assert user-visible outcomes, not internal state
```

## Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `applyTo` | No* | Glob pattern(s) matching files where these instructions apply |
| `description` | No | Short description shown in VS Code hover |
| `name` | No | Display name (defaults to filename) |
| `excludeAgent` | No | Exclude from specific Copilot features (`code-review`, `cloud-agent`) |

*If `applyTo` is omitted, the instructions are **not applied automatically**. You must reference them manually.

## Glob Patterns

The `applyTo` field uses glob syntax. Examples:

| Pattern | Matches |
|---------|---------|
| `**` | Every file in the repo |
| `**/*.ts` | All TypeScript files, any directory |
| `**/*.{ts,tsx}` | TypeScript and TSX files |
| `**/*.ts,**/*.tsx` | Same (comma-separated list) |
| `src/**/*.py` | Python files under `src/` at any depth |
| `app/api/**/*.ts` | TypeScript files under `app/api/` |
| `**/*.test.ts` | All test files |
| `**/migrations/*.sql` | SQL files in any migrations directory |
| `prisma/schema.prisma` | A single specific file |

### Multiple Patterns

Use commas to match multiple patterns:

```yaml
applyTo: "**/*.test.ts,**/*.test.tsx,**/*.spec.ts"
```

## Real Examples

### Example 1: React Component Rules

```markdown
---
applyTo: "src/components/**/*.tsx"
description: "React component conventions"
---

# Component Rules

- Use functional components with TypeScript
- Destructure props in the parameter list
- Define prop types inline or in a `Props` type above the component
- Use `React.FC` sparingly — prefer explicit prop types
- Co-locate styles with components using CSS Modules
- Avoid default exports; use named exports

## Accessibility

- Every interactive element needs a keyboard handler
- Images need `alt` text (empty string for decorative)
- Form fields need associated labels
- Use semantic HTML over divs with roles
```

### Example 2: Test Rules

```markdown
---
applyTo: "**/*.test.ts,**/*.test.tsx"
description: "Vitest testing conventions"
---

# Testing Rules

## Setup

- Test files live next to the code they test: `Button.tsx` → `Button.test.tsx`
- Import testing utilities from `@testing-library/react` and `vitest`
- Use `describe` blocks for the unit under test
- Use `it` for individual behaviors, not `test`

## Assertions

- Use `expect(...).toBe(...)` for primitives
- Use `expect(...).toEqual(...)` for objects and arrays
- Use `@testing-library` queries like `getByRole` — avoid `querySelector`
- Prefer `userEvent` over `fireEvent` for user interactions

## Mocking

- Mock external services with `vi.mock()` at the top of the file
- Mock timer with `vi.useFakeTimers()` when testing delays
- Reset mocks in `afterEach` blocks

## What to Test

- User-visible behavior, not implementation details
- Edge cases: empty states, error states, loading states
- Accessibility: keyboard navigation, screen reader support

## What NOT to Test

- Do not test third-party library internals
- Do not test private methods — test through the public API
- Do not test styles or exact DOM structure
```

### Example 3: Database Rules

```markdown
---
applyTo: "src/lib/db/**/*.ts,prisma/**/*.prisma"
description: "Database and Prisma conventions"
---

# Database Rules

## Queries

- All queries go through the repository layer in `src/lib/db/`
- Never import `@prisma/client` directly in components or routes
- Use transactions for multi-step writes
- Always handle `PrismaClientKnownRequestError` explicitly

## Schema

- Every table needs `id`, `createdAt`, `updatedAt` columns
- Use `@default(cuid())` for IDs
- Foreign keys use `onDelete: Cascade` unless business logic requires otherwise
- Index all foreign keys and columns used in `WHERE` clauses

## Migrations

- Name migrations descriptively: `add_user_email_index`
- Never modify existing migrations after they ship
- Test migrations on a copy of production data before deploying
```

### Example 4: Rust Safety Rules

```markdown
---
applyTo: "**/*.rs"
description: "Rust safety and idiomatic conventions"
---

# Rust Rules

- Use `Result<T, E>` for recoverable errors, `panic!` only for bugs
- Prefer `?` operator over match chains for error propagation
- Use `thiserror` for error types, not manual impls
- Never `.unwrap()` in production code — use `.expect()` with a message or propagate
- Use `&str` for function parameters, `String` for owned data
- Lifetimes should be explicit when non-obvious
```

## Combining with Repo-Wide Instructions

Both files apply at the same time. For a test file:

1. `.github/copilot-instructions.md` applies (repo-wide rules)
2. `.github/instructions/typescript.instructions.md` applies (if `applyTo` matches)
3. `.github/instructions/tests.instructions.md` applies (if `applyTo` matches)

All three sets of instructions are combined into the context sent to Copilot.

## Client Support

| Client | Path-Specific Instructions |
|--------|---------------------------|
| VS Code | Yes |
| Visual Studio | Yes |
| JetBrains | No |
| Xcode | No |
| GitHub.com | Cloud agent and code review only |

If your team uses JetBrains, stick to `copilot-instructions.md` for maximum compatibility.

## Tips

**Start small.** Create one `.instructions.md` file for your most specialized domain (tests, API, database). Expand over time.

**Use `description`.** VS Code shows it on hover, making it easier to remember what each file does.

**Test your globs.** A glob that matches nothing gives you silent failures. Check VS Code's diagnostics view (right-click chat → Diagnostics) to see which instructions were loaded.

**Keep files focused.** One topic per file. `tests.instructions.md` should not contain database rules.

## Try It

See [`examples/path-instructions/`](../examples/path-instructions/) for complete working examples.

## Next Lesson

[Lesson 3: Prompt Files](03-prompt-files.md) — Build reusable slash commands for common tasks.

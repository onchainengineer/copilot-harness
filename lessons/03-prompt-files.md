# Lesson 3: Prompt Files

## What They Are

Prompt files (`.prompt.md`) are reusable prompts you invoke with a slash command in Copilot Chat. Think of them as saved recipes for tasks you do often:

- `/scaffold-component` — generate a new React component with tests
- `/review-pr` — review the current diff for issues
- `/generate-tests` — generate tests for the selected code
- `/api-security-audit` — audit an API endpoint for security issues

Type `/` in chat and your prompt files appear as selectable commands.

## Why Use Them

**Repeatability.** Instead of re-typing "Generate a React component with TypeScript, styled with Tailwind, using our form library..." every time, save it once.

**Sharing.** Prompt files live in your repo. Your whole team gets the same slash commands.

**Consistency.** Everyone on the team generates code the same way.

**Complex instructions.** Prompt files can include detailed requirements, examples, and references that would be painful to type every time.

## File Format

```markdown
---
description: "Generate a new React form component"
name: scaffold-form
agent: agent
model: GPT-4o
tools:
  - codebase
  - search
argument-hint: "Component name and fields"
---

Your goal is to generate a new React form component based on our form library.

## Requirements

- Use TypeScript with explicit prop types
- Use our form design system components from `src/components/forms/`
- Use `react-hook-form` for form state management
- Define a Zod schema for validation
- Export the component with a named export

## Steps

1. Ask me for the component name if I did not provide one
2. Ask me for the fields (name, email, etc.) if I did not provide them
3. Generate the component file in `src/components/forms/`
4. Generate a test file next to it
5. Update `src/components/forms/index.ts` to export the new component
```

## Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `description` | No | Brief description shown in the slash command menu |
| `name` | No | Command name (defaults to filename without `.prompt.md`) |
| `agent` | No | Which agent runs the prompt: `ask`, `agent`, `plan`, or a custom agent name |
| `model` | No | Which model to use (e.g., `GPT-4o`, `Claude Sonnet 4`) |
| `tools` | No | Array of tools or tool sets available during execution |
| `argument-hint` | No | Hint text shown in the chat input when the prompt is selected |

## Invocation

Three ways to run a prompt file:

### 1. Slash Command in Chat

Type `/` in Copilot Chat and select your prompt. You can pass arguments:

```
/scaffold-form name=LoginForm fields=email,password
```

### 2. Command Palette

Press `Ctrl+Shift+P` (`Cmd+Shift+P` on Mac) and run `Chat: Run Prompt`, then select your file.

### 3. From the Prompt File Itself

Open the `.prompt.md` file in VS Code and click the play button in the title area.

## Location

Prompt files live in:

```
.github/prompts/              # Workspace prompts (committed, shared with team)
~/.copilot/prompts/           # User profile prompts (personal, not shared)
```

Additional locations can be configured via the `chat.promptFilesLocations` setting.

## Variables

Prompt files support variable substitution:

| Variable | Description |
|----------|-------------|
| `${input:varName}` | Prompt the user for input with label `varName` |
| `${input:varName:placeholder}` | Same, with placeholder text |
| `${workspaceFolder}` | Current workspace path |
| `${file}` | Currently open file path |
| `${selection}` | Currently selected text |

Example with user input:

```markdown
---
description: "Generate migration file"
---

Create a Prisma migration named `${input:migrationName:e.g., add_user_email_index}`.

The migration should:
1. Follow our naming convention (snake_case)
2. Include both `up` and `down` operations
3. Add an index on the specified column
```

## Referencing Tools

Use `#tool:<tool-name>` in the body to reference specific tools:

```markdown
---
description: "Research library and summarize"
agent: ask
tools:
  - web
---

Use #tool:web to search for the latest version of the library I mention.
Then summarize the key changes in the last 3 releases.
```

## Real Examples

### Example 1: Generate Tests

```markdown
---
description: "Generate tests for the selected code"
name: generate-tests
agent: agent
argument-hint: "(optional) specific scenarios to test"
---

Generate comprehensive tests for ${selection}.

## Requirements

- Use Vitest, not Jest
- Follow the patterns in existing test files in the same directory
- Cover happy path, edge cases, and error scenarios
- Mock external dependencies using `vi.mock()`
- Use `@testing-library/react` for component tests

## Output

Create the test file next to the source file with `.test.ts` or `.test.tsx` extension.
If the test file already exists, add new test cases without removing existing ones.
```

### Example 2: PR Review

```markdown
---
description: "Review the current git diff for issues"
name: review-pr
agent: ask
---

Review the current git diff against main branch. Look for:

## Critical Issues

- Security vulnerabilities (SQL injection, XSS, auth bypass)
- Data loss risks (missing transactions, destructive migrations)
- Breaking changes to public APIs

## Code Quality

- Logic errors or incorrect behavior
- Missing error handling
- Missing tests for new code
- Style inconsistencies with project conventions

## Suggestions

- Potential performance improvements
- Better naming
- Simpler implementations

Provide feedback grouped by severity: Critical, Important, Nit.
For each issue, cite the file and line number, explain the problem,
and suggest a fix.
```

### Example 3: API Endpoint Scaffolder

```markdown
---
description: "Scaffold a new REST API endpoint"
name: scaffold-endpoint
agent: agent
argument-hint: "HTTP method and path, e.g. POST /api/users"
---

Scaffold a new REST API endpoint: ${input:endpoint:POST /api/users}

## Generate

1. **Route handler** in `app/api/...` following Next.js App Router convention
2. **Zod schema** for request validation in the same file
3. **Service function** in `lib/services/` if business logic is non-trivial
4. **Integration test** in the same directory as the route

## Requirements

- Validate all input with Zod
- Return structured errors: `{ error: { code, message } }`
- Log requests with structured logging from `lib/logger.ts`
- Check authentication via `requireAuth()` middleware
- Handle Prisma errors and return appropriate HTTP status codes
- Include rate limiting if the endpoint handles sensitive operations
```

### Example 4: Database Migration

```markdown
---
description: "Create and apply a database migration"
name: create-migration
agent: agent
---

Create a new Prisma migration.

1. Ask me what schema changes I need
2. Update `prisma/schema.prisma` with the changes
3. Run `npx prisma migrate dev --name ${input:migrationName}`
4. Verify the migration file in `prisma/migrations/`
5. Update the repository layer in `src/lib/db/` if new models were added
```

## Combining with Custom Agents

Prompt files can specify a custom agent in the `agent` field:

```yaml
agent: security-auditor  # References .github/agents/security-auditor.agent.md
```

The prompt runs inside that agent's persona with its specific tools and rules. See [Lesson 4](04-custom-agents.md).

## Client Support

| Client | Prompt Files |
|--------|-------------|
| VS Code | Yes |
| Visual Studio | Yes |
| JetBrains | Yes |
| Xcode | No |
| GitHub.com | No |

## Tips

**Start with your most repeated task.** What do you ask Copilot to do over and over? Make that your first prompt file.

**Be explicit.** Prompt files are longer than casual chat messages. Use them to be specific about formats, libraries, and conventions.

**Include examples.** If you want a specific output format, show an example inline.

**Keep them updated.** If your project changes, update your prompts. Outdated prompts generate outdated code.

**Use `argument-hint`.** It tells users what to type when they select the command.

## Try It

See [`examples/prompts/`](../examples/prompts/) for ready-to-use prompt files.

## Next Lesson

[Lesson 4: Custom Agents](04-custom-agents.md) — Create specialized personas with dedicated tools and rules.

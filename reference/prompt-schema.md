# Prompt File Schema Reference

Complete reference for `.prompt.md` files.

## File Format

**Location**: `.github/prompts/` directory (or configured via `chat.promptFilesLocations`)

**Filename pattern**: `*.prompt.md`

**Behavior**: Invoked as a slash command in Copilot Chat

## Frontmatter Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `description` | string | No | Brief description shown in slash command menu |
| `name` | string | No | Command name (defaults to filename without extension) |
| `agent` | string | No | Which agent runs the prompt |
| `model` | string | No | Which model to use |
| `tools` | array | No | Tools/toolsets available during execution |
| `argument-hint` | string | No | Hint text shown in chat input when prompt is selected |

### agent

| Value | Description |
|-------|-------------|
| `ask` | Read-only mode, no file editing |
| `agent` | Full agent with file editing |
| `plan` | Planning mode |
| `<custom-name>` | Reference a custom agent by name |

### model

Common values:

- `GPT-4o`
- `GPT-4`
- `Claude Sonnet 4`
- `Claude Opus 4`
- `o1-preview`

Omit to use the currently selected model.

### tools

An array of tool or toolset names:

```yaml
tools:
  - codebase
  - search
  - usages
  - web
  - edit
  - github/list_issues       # Specific MCP tool
  - github/*                  # All tools from an MCP server
```

## Variables

Prompt files support variable substitution in the body:

| Variable | Description |
|----------|-------------|
| `${input:varName}` | Prompt user for input with label `varName` |
| `${input:varName:placeholder}` | Same, with placeholder text |
| `${workspaceFolder}` | Current workspace path |
| `${file}` | Currently open file path |
| `${selection}` | Currently selected text |
| `${env:VAR}` | Environment variable |

## Tool References in Body

Reference a specific tool inline:

```markdown
Use #tool:codebase to search the repository.
```

## Complete Example

```markdown
---
description: "Generate a React component with tests"
name: scaffold-component
agent: agent
model: Claude Sonnet 4
argument-hint: "Component name"
tools:
  - codebase
  - search
  - edit
---

Scaffold a new React component named `${input:componentName:e.g., UserCard}`.

## Generate

1. Component file at `src/components/${input:componentName}.tsx`
2. Test file at `src/components/${input:componentName}.test.tsx`

## Requirements

Use #tool:codebase to find similar components and follow their patterns.

- Functional component with TypeScript
- Named export, no default export
- Tailwind for styling
- Vitest + React Testing Library for tests

## Steps

1. Ask what props the component needs if not obvious
2. Generate the files
3. Run `npm run typecheck` to verify
4. Report the created files
```

## Invocation

Three ways to run a prompt file:

### 1. Slash Command in Chat

```
/scaffold-component
/scaffold-component componentName=UserCard
```

### 2. Command Palette

Press `Ctrl+Shift+P` / `Cmd+Shift+P` → `Chat: Run Prompt` → select file

### 3. From the File

Open the `.prompt.md` file in VS Code and click the play button in the title area

## Discovery Locations

| Scope | Default Location |
|-------|------------------|
| Workspace | `.github/prompts/` |
| User profile | `~/.copilot/prompts/` |

Configure additional locations:

```json
{
  "chat.promptFilesLocations": {
    ".github/prompts": true,
    "docs/prompts": true
  }
}
```

## Client Support

| Client | Prompt Files |
|--------|-------------|
| VS Code | Yes |
| Visual Studio | Yes |
| JetBrains | Yes |
| Xcode | No |
| GitHub.com | No |

## Tips

- **Use `argument-hint`** to guide users when they select the command
- **Keep prompts specific** — vague prompts give vague results
- **Reference conventions** from your `.instructions.md` files to reinforce consistency
- **Include example output format** when the format matters
- **Use `${input:}` for variable parts** so one prompt handles many cases

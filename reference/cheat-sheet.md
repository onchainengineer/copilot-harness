# Copilot Harness Cheat Sheet

One-page reference for every Copilot configuration file.

---

## File Map

```
your-repo/
├── .github/
│   ├── copilot-instructions.md           # Always applied, repo-wide
│   ├── instructions/
│   │   └── *.instructions.md              # Path-specific, applied by glob
│   ├── prompts/
│   │   └── *.prompt.md                    # Slash commands
│   └── agents/
│       └── *.agent.md                     # Custom personas
└── .vscode/
    ├── settings.json                      # VS Code Copilot settings
    └── mcp.json                           # MCP server config
```

---

## copilot-instructions.md

```markdown
# Project Name

## Overview
One paragraph summary.

## Tech Stack
- Language, framework, database, etc.

## Commands
- install / dev / test / lint / build commands

## Architecture
Directory structure.

## Conventions
Rules Copilot should follow.

## Things to Avoid
Anti-patterns specific to this project.
```

**Location**: `.github/copilot-instructions.md`
**Size limit**: ~4000 chars recommended

---

## .instructions.md

```markdown
---
applyTo: "**/*.test.ts,**/*.test.tsx"
description: "Testing conventions"
---

# Testing Rules
- Use Vitest
- ...
```

**Location**: `.github/instructions/*.instructions.md`
**Key field**: `applyTo` (glob pattern)

### Glob Quick Reference

| Pattern | Matches |
|---------|---------|
| `**` | All files |
| `**/*.ts` | All TS files |
| `src/**/*.py` | Python under src/ |
| `**/*.test.ts` | Test files |
| `a,b` | Pattern a OR b |

---

## .prompt.md

```markdown
---
description: "What it does"
name: my-command
agent: agent
tools: [codebase, search]
---

Your prompt body here.
Use ${input:varName} for user input.
Use ${selection} for selected text.
```

**Location**: `.github/prompts/*.prompt.md`
**Invoke**: `/my-command` in Copilot Chat

---

## .agent.md

```markdown
---
name: Reviewer
description: Code review persona
tools: [codebase, search, usages]
model: Claude Sonnet 4
---

You are a senior engineer doing code review.
You find issues. You do not praise code.
```

**Location**: `.github/agents/*.agent.md`
**Activate**: Select from agent dropdown in Chat

---

## .vscode/settings.json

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
  "github.copilot.chat.commitMessageGeneration.instructions": [
    { "text": "Use Conventional Commits" }
  ],
  "github.copilot.chat.pullRequestDescriptionGeneration.instructions": [
    { "file": ".github/PULL_REQUEST_TEMPLATE.md" }
  ]
}
```

---

## .vscode/mcp.json

```json
{
  "servers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${env:GITHUB_TOKEN}"
      }
    }
  }
}
```

---

## Precedence (High to Low)

1. Personal/user instructions
2. `.github/copilot-instructions.md`
3. Matching `.instructions.md` files
4. Organization instructions

All matching sources are **combined**, not replaced.

---

## Client Support

| Feature | VS Code | VS | JetBrains | Xcode | GH.com |
|---------|---------|----|----|-------|--------|
| copilot-instructions.md | ✓ | ✓ | ✓ | ✓ | ✓ |
| .instructions.md | ✓ | ✓ | ✗ | ✗ | Limited |
| .prompt.md | ✓ | ✓ | ✓ | ✗ | ✗ |
| .agent.md | ✓ | ✗ | ✗ | ✗ | ✗ |
| MCP | ✓ | ~ | ~ | ✗ | ✗ |

---

## Variables (prompt files)

| Variable | Use |
|----------|-----|
| `${input:name}` | Ask user for input |
| `${input:name:hint}` | Ask with placeholder |
| `${selection}` | Selected text |
| `${file}` | Current file path |
| `${workspaceFolder}` | Workspace root |
| `${env:VAR}` | Env variable |

---

## Agent Tools

| Tool | Purpose |
|------|---------|
| `codebase` | Read/search workspace files |
| `search` | Text search |
| `usages` | Find symbol usages |
| `web` | Web fetch/search |
| `edit` | Modify files |
| `agent` | Invoke subagents |
| `mcp/*` | All MCP server tools |
| `mcp/tool` | Specific MCP tool |

---

## Adoption Order

1. **Week 1**: `copilot-instructions.md` with top 5 conventions
2. **Week 2**: One `.instructions.md` for your most rule-heavy file type
3. **Week 3**: One `.prompt.md` for your most repeated task
4. **Week 4**: One `.agent.md` (start with Code Reviewer)
5. **Week 5**: `.vscode/settings.json` with task-specific instructions
6. **Week 6**: GitHub MCP server in `mcp.json`

---

## Debugging

Right-click any Copilot Chat response → **"Chat: Show Diagnostics"** to see:

- Which instruction files were loaded
- Which path-specific rules matched
- Which tools and agents are available
- The full context sent to the model

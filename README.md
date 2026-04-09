# Copilot Harness

**A complete guide to configuring GitHub Copilot with custom instructions, prompt files, custom agents, and VS Code settings.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub Copilot](https://img.shields.io/badge/GitHub-Copilot-24292e.svg)](https://github.com/features/copilot)

---

## What This Repo Teaches

GitHub Copilot is more than autocomplete. With the right configuration files, it becomes a specialized assistant that knows your codebase, follows your conventions, and executes repeatable workflows with a single slash command.

This repo teaches the full **Copilot customization stack**:

| Layer | What It Does |
|-------|-------------|
| `.github/copilot-instructions.md` | Repo-wide instructions Copilot reads on every request |
| `.github/instructions/*.instructions.md` | Path-specific rules that apply to matching files |
| `.github/prompts/*.prompt.md` | Reusable slash commands for common tasks |
| `.github/agents/*.agent.md` | Custom agents (formerly "chat modes") with their own tools and personas |
| `.vscode/settings.json` | VS Code settings for Copilot behavior, MCP servers, and file discovery |
| `.vscode/mcp.json` | Model Context Protocol servers that extend Copilot's capabilities |

Every concept has working examples you can copy into your repo.

---

## Quick Start

Create your first instructions file in 60 seconds:

```bash
mkdir -p .github
cat > .github/copilot-instructions.md << 'EOF'
# Project Instructions

This is a TypeScript React application.

- Use functional components with hooks
- Prefer named exports over default exports
- All API calls go through src/lib/api.ts
- Tests live next to the code they test (*.test.ts)
- Run `npm test` before suggesting changes are complete
EOF
```

Commit the file and open any chat with Copilot in VS Code. It now knows your conventions.

---

## Learning Path

Work through the lessons in order. Each builds on the previous one.

| # | Lesson | What You Learn |
|---|--------|---------------|
| 1 | [copilot-instructions.md](lessons/01-copilot-instructions.md) | Repo-wide instructions — the foundation |
| 2 | [Path-Specific Instructions](lessons/02-path-instructions.md) | `.instructions.md` files with `applyTo` glob patterns |
| 3 | [Prompt Files](lessons/03-prompt-files.md) | Reusable slash commands with `.prompt.md` |
| 4 | [Custom Agents](lessons/04-custom-agents.md) | Specialized personas with `.agent.md` (formerly chat modes) |
| 5 | [VS Code Settings](lessons/05-vscode-settings.md) | Configure instruction discovery, task-specific rules |
| 6 | [MCP Servers](lessons/06-mcp-servers.md) | Extend Copilot with external tools via Model Context Protocol |
| 7 | [Complete Harness](lessons/07-complete-harness.md) | Put it all together for a real project |

---

## Working Examples

Copy-paste ready examples for every pattern:

### Custom Instructions
- [`examples/copilot-instructions/`](examples/copilot-instructions/) — Full `copilot-instructions.md` examples for React, Go, Python, and monorepos

### Path-Specific Instructions
- [`examples/path-instructions/`](examples/path-instructions/) — `.instructions.md` files for tests, API routes, database code, and more

### Prompt Files
- [`examples/prompts/`](examples/prompts/) — Ready-to-use `.prompt.md` files for scaffolding, reviewing PRs, generating tests

### Custom Agents
- [`examples/agents/`](examples/agents/) — `.agent.md` files for code review, planning, security audit, documentation

### VS Code Settings
- [`examples/vscode-settings/`](examples/vscode-settings/) — Complete `settings.json` configurations

### MCP Servers
- [`examples/mcp/`](examples/mcp/) — `mcp.json` configurations for GitHub, filesystem, databases

### Real-World Harness
- [`examples/real-world/`](examples/real-world/) — A full harness for a realistic project combining all patterns

---

## Quick Reference

| Reference | Purpose |
|-----------|---------|
| [Instructions Schema](reference/instructions-schema.md) | Complete `.instructions.md` frontmatter fields |
| [Prompt File Schema](reference/prompt-schema.md) | Complete `.prompt.md` frontmatter fields |
| [Agent Schema](reference/agent-schema.md) | Complete `.agent.md` frontmatter fields |
| [VS Code Settings Reference](reference/vscode-settings.md) | All Copilot-related VS Code settings |
| [Cheat Sheet](reference/cheat-sheet.md) | One-page summary of everything |

---

## File Locations Cheat Sheet

```
your-repo/
├── .github/
│   ├── copilot-instructions.md           # Repo-wide, always applied
│   ├── instructions/
│   │   ├── typescript.instructions.md     # applyTo: "**/*.ts,**/*.tsx"
│   │   ├── tests.instructions.md          # applyTo: "**/*.test.ts"
│   │   └── api.instructions.md            # applyTo: "src/api/**"
│   ├── prompts/
│   │   ├── scaffold-component.prompt.md   # Invoke with /scaffold-component
│   │   ├── review-pr.prompt.md            # Invoke with /review-pr
│   │   └── generate-tests.prompt.md       # Invoke with /generate-tests
│   └── agents/
│       ├── planner.agent.md               # "Planner" persona in agent dropdown
│       ├── security-auditor.agent.md      # "Security Auditor" persona
│       └── code-reviewer.agent.md         # "Code Reviewer" persona
└── .vscode/
    ├── settings.json                      # Copilot behavior config
    └── mcp.json                           # MCP server definitions
```

---

## Precedence and Discovery

When Copilot processes a request, it combines instructions in this order:

1. **Personal instructions** (user-level, highest priority)
2. **Repository instructions** (`.github/copilot-instructions.md`)
3. **Path-specific instructions** (matching `.instructions.md` files)
4. **Organization instructions** (lowest priority)

Multiple path-specific files can match the same request and are combined.

---

## Supported IDEs

Not all features work everywhere. Reference:

| Feature | VS Code | Visual Studio | JetBrains | Xcode | GitHub.com |
|---------|---------|--------------|-----------|-------|------------|
| `copilot-instructions.md` | Yes | Yes | Yes | Yes | Yes |
| Path-specific `.instructions.md` | Yes | Yes | No | No | Cloud agent + code review only |
| Prompt files `.prompt.md` | Yes | Yes | Yes | No | No |
| Custom agents `.agent.md` | Yes | No | No | No | No |
| MCP servers | Yes | Limited | Limited | No | No |

For the full matrix, see the [official docs](https://docs.github.com/en/copilot).

---

## Who Is This For?

- **Developers** using GitHub Copilot who want more than autocomplete
- **Team leads** standardizing Copilot behavior across a team
- **Enterprise users** whose org only allows GitHub Copilot (not Claude, Cursor, etc.)
- **Anyone** moving from "prompting manually" to "configuring once, benefiting forever"

---

## License

MIT. See [LICENSE](LICENSE).

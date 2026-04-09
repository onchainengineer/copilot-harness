# Real-World Harness Example

A complete Copilot harness for a realistic Next.js + PostgreSQL project. Copy the files into your own project as a starting point.

## Structure

```
real-world/
├── .github/
│   ├── copilot-instructions.md        # Repo-wide rules
│   ├── instructions/
│   │   ├── react.instructions.md      # React/TSX rules
│   │   ├── api.instructions.md         # API route rules
│   │   ├── database.instructions.md    # DB/Prisma rules
│   │   └── tests.instructions.md       # Vitest rules
│   ├── prompts/
│   │   ├── scaffold-route.prompt.md    # /scaffold-route
│   │   ├── generate-tests.prompt.md    # /generate-tests
│   │   └── review-pr.prompt.md         # /review-pr
│   └── agents/
│       ├── planner.agent.md            # Planner persona
│       └── reviewer.agent.md           # Code reviewer persona
└── .vscode/
    ├── settings.json                   # Discovery and task instructions
    └── mcp.json                        # GitHub + Postgres MCP servers
```

## How to Use

1. **Copy the `.github/` directory** to your project root
2. **Copy the `.vscode/` directory** to your project root
3. **Customize** the files for your specific project:
   - Update tech stack, commands, and architecture in `copilot-instructions.md`
   - Update path globs in `.instructions.md` files
   - Update prompts with your specific workflows
4. **Set environment variables** for MCP servers:
   ```bash
   export GITHUB_TOKEN=ghp_your_token_here
   export DATABASE_URL=postgresql://...
   ```
5. **Open in VS Code** and verify Copilot picks up the files:
   - Open Copilot Chat
   - Type `/` and see your prompts listed
   - Click the agent dropdown and see your custom agents
   - Right-click a chat response → Diagnostics to verify instructions loaded

## Adapting to Your Project

### Different tech stack?

Replace the content of `copilot-instructions.md` with your stack. Use the templates in `examples/copilot-instructions/` (React/Next.js, Go, Python, Monorepo) as starting points.

### Different directory structure?

Update the `applyTo` globs in `.instructions.md` files. For example, change `"src/components/**/*.tsx"` to match where your components live.

### No database?

Delete `database.instructions.md` and the Postgres MCP server from `mcp.json`.

### Team shares settings?

Commit `.vscode/settings.json` to the repo. That way every team member gets the same configuration automatically.

## Verifying It Works

After copying the files:

1. Restart VS Code to pick up new settings
2. Open Copilot Chat
3. Ask a question that should exercise your rules: "Create a new API endpoint for listing users"
4. Check the response — does it follow your conventions?
5. If not, right-click the response → "Show Diagnostics" to see which instructions were loaded

## Next Steps

- [Lesson 7: The Complete Harness](../../lessons/07-complete-harness.md) — walkthrough of this example
- [Cheat Sheet](../../reference/cheat-sheet.md) — quick reference for all files

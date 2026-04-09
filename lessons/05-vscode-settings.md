# Lesson 5: VS Code Settings

## Where Settings Go

VS Code settings for Copilot live in:

```
.vscode/settings.json          # Workspace (committed, shared with team)
~/.config/Code/User/settings.json   # User (personal, all projects)
```

Workspace settings override user settings for that project. Use workspace settings to enforce team-wide behavior.

## Key Settings for Copilot Customization

### File Discovery

Control where Copilot looks for custom instructions, prompts, and agents:

```json
{
  "chat.instructionsFilesLocations": {
    ".github/instructions": true,
    ".claude/rules": false,
    "~/.copilot/instructions": true
  },
  "chat.promptFilesLocations": {
    ".github/prompts": true,
    "~/.copilot/prompts": true
  },
  "chat.agentFilesLocations": {
    ".github/agents": true,
    "~/.copilot/agents": true
  }
}
```

Each key is a directory path. Set to `true` to enable discovery, `false` to disable.

### Parent Repository Lookup

For monorepos, enable discovery in parent directories:

```json
{
  "chat.useCustomizationsInParentRepositories": true
}
```

With this enabled, a sub-project can inherit instructions from the parent repo.

### Include Instructions by Pattern

Control whether instructions with `applyTo` patterns are automatically included:

```json
{
  "chat.includeApplyingInstructions": true
}
```

### Include Referenced Instructions

Copilot can follow markdown links in instructions to load additional files:

```json
{
  "chat.includeReferencedInstructions": true
}
```

With this, you can write:

```markdown
<!-- In copilot-instructions.md -->
For testing patterns, see [test guidelines](./docs/test-guide.md).
```

And Copilot will load `test-guide.md` as additional context.

### AGENTS.md Support

VS Code can read `AGENTS.md` as a cross-tool instructions file:

```json
{
  "chat.useAgentsMdFile": true,
  "chat.useNestedAgentsMdFiles": true
}
```

- `useAgentsMdFile` — load `AGENTS.md` from the workspace root
- `useNestedAgentsMdFiles` — load `AGENTS.md` files from subdirectories (experimental)

## Task-Specific Instructions

These settings inject instructions into specific Copilot features:

### Code Review Instructions

```json
{
  "github.copilot.chat.reviewSelection.instructions": [
    { "text": "Focus on security and performance implications" },
    { "file": "docs/review-checklist.md" }
  ]
}
```

When you right-click code and select "Review", these instructions apply.

### Commit Message Generation

```json
{
  "github.copilot.chat.commitMessageGeneration.instructions": [
    { "text": "Use Conventional Commits format" },
    { "text": "Reference the issue number if present in the branch name" }
  ]
}
```

When Copilot generates a commit message (via the source control panel), these instructions apply.

### PR Description Generation

```json
{
  "github.copilot.chat.pullRequestDescriptionGeneration.instructions": [
    { "text": "Include a 'Testing' section with manual QA steps" },
    { "file": ".github/PULL_REQUEST_TEMPLATE.md" }
  ]
}
```

When Copilot generates a PR description, these instructions apply.

### Setting Format

Each instruction entry is an object with one of:

```json
{ "text": "Inline instruction text" }
```

or

```json
{ "file": "path/to/instructions.md" }
```

You can mix both in the same array.

## Permissions

### Telemetry

```json
{
  "telemetry.telemetryLevel": "off"
}
```

Disables all VS Code telemetry. Organizations with strict privacy requirements should consider this.

### Completions Enable/Disable

Disable Copilot for specific languages:

```json
{
  "github.copilot.enable": {
    "*": true,
    "plaintext": false,
    "markdown": true,
    "scminput": false,
    "yaml": false
  }
}
```

Useful for avoiding Copilot suggestions in sensitive files.

## MCP Server Configuration

MCP servers extend Copilot with external capabilities. Configured in a separate file:

```json
// .vscode/mcp.json
{
  "servers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "${workspaceFolder}"]
    }
  }
}
```

See [Lesson 6](06-mcp-servers.md) for full details.

## Complete Example: Team Standard settings.json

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
  "chat.useCustomizationsInParentRepositories": true,
  "chat.includeApplyingInstructions": true,
  "chat.includeReferencedInstructions": true,
  "chat.useAgentsMdFile": true,

  "github.copilot.chat.reviewSelection.instructions": [
    { "file": "docs/review-checklist.md" }
  ],
  "github.copilot.chat.commitMessageGeneration.instructions": [
    { "text": "Use Conventional Commits format: type(scope): description" }
  ],
  "github.copilot.chat.pullRequestDescriptionGeneration.instructions": [
    { "file": ".github/PULL_REQUEST_TEMPLATE.md" }
  ],

  "github.copilot.enable": {
    "*": true,
    "yaml": false,
    "plaintext": false
  }
}
```

## Checking What Is Loaded

VS Code provides a Chat Diagnostics view:

1. Open Copilot Chat
2. Right-click a response
3. Select "Chat: Show Diagnostics"

The diagnostics panel shows:
- Which instructions files were loaded
- Which path-specific instructions matched
- Which tools and agents were available
- The full context sent to the model

Use this to debug "why isn't Copilot following my rule?" issues.

## Settings vs Files

You can specify the same rules in either settings or files. When to use which:

| Use settings for | Use files for |
|-----------------|---------------|
| Team-wide personal preferences | Project conventions |
| Short, simple rules | Long, structured guidance |
| Task-specific overrides | General instructions |
| User-level (not shared) | Repo-level (shared) |

The files approach is usually better because:
- Markdown is easier to write than JSON
- Files can be organized by topic
- Files support frontmatter with `applyTo` patterns
- Files are easier to review in PRs

## Tips

**Check in `.vscode/settings.json`.** Your team should share the same Copilot config. Do not put team settings in user settings.

**Keep `.vscode/settings.json` minimal.** Put most rules in `.github/instructions/` files. Use settings only for VS Code-specific behavior.

**Disable Copilot for sensitive files.** Add `"scminput": false` to avoid suggestions in commit messages (use the commit message generation instruction instead).

**Use diagnostics to debug.** If a rule is not being followed, check the diagnostics view first.

## Try It

See [`examples/vscode-settings/`](../examples/vscode-settings/) for complete working configurations.

## Next Lesson

[Lesson 6: MCP Servers](06-mcp-servers.md) — Extend Copilot with external tools via Model Context Protocol.

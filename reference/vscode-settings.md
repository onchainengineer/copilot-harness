# VS Code Settings Reference

All Copilot-related VS Code settings for harness configuration.

## File Discovery Settings

### chat.instructionsFilesLocations

Where to look for `.instructions.md` files.

```json
{
  "chat.instructionsFilesLocations": {
    ".github/instructions": true,
    "docs/copilot-rules": true,
    "~/.copilot/instructions": true
  }
}
```

- Key: directory path
- Value: `true` to enable, `false` to disable

### chat.promptFilesLocations

Where to look for `.prompt.md` files.

```json
{
  "chat.promptFilesLocations": {
    ".github/prompts": true,
    "~/.copilot/prompts": true
  }
}
```

### chat.agentFilesLocations

Where to look for `.agent.md` files.

```json
{
  "chat.agentFilesLocations": {
    ".github/agents": true,
    "~/.copilot/agents": true
  }
}
```

## Instruction Behavior Settings

### chat.includeApplyingInstructions

Enable automatic inclusion of instructions with matching `applyTo` patterns.

```json
{
  "chat.includeApplyingInstructions": true
}
```

Default: `true`. Disable only for debugging.

### chat.includeReferencedInstructions

Allow instructions to reference other files via markdown links, which are then loaded as additional context.

```json
{
  "chat.includeReferencedInstructions": true
}
```

Example usage in an instructions file:

```markdown
For detailed testing patterns, see [test guide](./docs/test-guide.md).
```

### chat.useCustomizationsInParentRepositories

For monorepos, enable discovery from parent directories.

```json
{
  "chat.useCustomizationsInParentRepositories": true
}
```

With this enabled, a nested workspace can inherit instructions from the parent repository.

### chat.useAgentsMdFile

Enable loading `AGENTS.md` as a cross-tool instructions file.

```json
{
  "chat.useAgentsMdFile": true
}
```

### chat.useNestedAgentsMdFiles

Experimental: load `AGENTS.md` files from subdirectories.

```json
{
  "chat.useNestedAgentsMdFiles": true
}
```

### chat.useClaudeMdFile

Enable loading `CLAUDE.md` as an instructions file (for teams that use both Claude Code and Copilot).

```json
{
  "chat.useClaudeMdFile": false
}
```

Set to `false` if your org only uses Copilot and does not want Claude-specific files loaded.

## Task-Specific Instructions

These settings inject instructions into specific Copilot features. Each takes an array of `{ text }` or `{ file }` entries.

### github.copilot.chat.reviewSelection.instructions

Applied when Copilot reviews a selection (right-click → Review).

```json
{
  "github.copilot.chat.reviewSelection.instructions": [
    { "text": "Focus on security and performance" },
    { "file": "docs/review-checklist.md" }
  ]
}
```

### github.copilot.chat.commitMessageGeneration.instructions

Applied when Copilot generates commit messages from the source control panel.

```json
{
  "github.copilot.chat.commitMessageGeneration.instructions": [
    { "text": "Use Conventional Commits: type(scope): description" },
    { "text": "Reference issue number if present in branch name" }
  ]
}
```

### github.copilot.chat.pullRequestDescriptionGeneration.instructions

Applied when Copilot generates a PR description.

```json
{
  "github.copilot.chat.pullRequestDescriptionGeneration.instructions": [
    { "file": ".github/PULL_REQUEST_TEMPLATE.md" },
    { "text": "Include a Testing section with manual QA steps" }
  ]
}
```

### Deprecated as of v1.102

The following task-specific settings are **deprecated for code and test generation**. Use instruction files with `applyTo` patterns instead:

- ~~`github.copilot.chat.codeGeneration.instructions`~~
- ~~`github.copilot.chat.testGeneration.instructions`~~

They still work but are no longer recommended.

## Copilot Enable/Disable Settings

### github.copilot.enable

Enable or disable Copilot per language.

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

| Key | Scope |
|-----|-------|
| `*` | Default for all languages |
| `<language-id>` | Specific language (e.g., `python`, `typescript`) |
| `scminput` | Source control commit message input |
| `plaintext` | Plain text files |
| `markdown` | Markdown files |

## Privacy Settings

### telemetry.telemetryLevel

Disable VS Code telemetry.

```json
{
  "telemetry.telemetryLevel": "off"
}
```

Values: `all`, `error`, `crash`, `off`.

## Complete Example

Team-standard `settings.json`:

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
  "chat.useCustomizationsInParentRepositories": true,
  "chat.useAgentsMdFile": true,
  "chat.useClaudeMdFile": false,

  "github.copilot.chat.commitMessageGeneration.instructions": [
    { "text": "Use Conventional Commits: type(scope): description" }
  ],
  "github.copilot.chat.pullRequestDescriptionGeneration.instructions": [
    { "file": ".github/PULL_REQUEST_TEMPLATE.md" }
  ],
  "github.copilot.chat.reviewSelection.instructions": [
    { "file": "docs/review-checklist.md" }
  ],

  "github.copilot.enable": {
    "*": true,
    "scminput": false,
    "plaintext": false
  }
}
```

## Debugging

To verify which instructions and tools were loaded:

1. Open Copilot Chat
2. Right-click any response
3. Select "Chat: Show Diagnostics"
4. Review the loaded instructions, agents, and tools

Use this panel to debug why a rule is not being followed or why an agent is not appearing.

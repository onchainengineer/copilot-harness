# Custom Agent Schema Reference

Complete reference for `.agent.md` files (formerly `.chatmode.md`).

## File Format

**Location**: `.github/agents/` directory (or configured via `chat.agentFilesLocations`)

**Filename pattern**: `*.agent.md`

**Behavior**: Appears in the agent dropdown in Copilot Chat

> **Note**: Custom agents were previously called "custom chat modes" and used `.chatmode.md` files. The functionality is the same. Existing `.chatmode.md` files should be renamed to `.agent.md`.

## Frontmatter Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | No | Display name (defaults to filename) |
| `description` | string | No | Shown as placeholder text in chat input |
| `tools` | array | No | Available tools/toolsets for this agent |
| `model` | string or array | No | AI model(s) — array = fallback priority |
| `agents` | array | No | Subagents this agent can delegate to |
| `user-invocable` | boolean | No | If `false`, hides from dropdown (default `true`) |
| `disable-model-invocation` | boolean | No | Prevents being called as subagent |
| `handoffs` | array | No | Workflow transitions to other agents |
| `hooks` | object | No | Hook commands scoped to this agent (Preview) |
| `target` | string | No | `vscode` or `github-copilot` |
| `argument-hint` | string | No | Hint text in chat input |

### tools

Array of tools the agent can use. Common values:

| Tool | Purpose |
|------|---------|
| `codebase` | Search and read workspace files |
| `search` | Text search across files |
| `usages` | Find symbol usages |
| `web` | Web search and fetch |
| `edit` | File editing |
| `agent` | Invoke other agents as subagents |
| `mcp-server/*` | All tools from an MCP server |
| `mcp-server/tool` | Specific tool from an MCP server |

### model

Single model:

```yaml
model: Claude Sonnet 4
```

Model with fallback:

```yaml
model:
  - Claude Sonnet 4
  - GPT-4o
```

If the first model is unavailable, fallback to the next.

### handoffs

Handoffs let this agent transition to another agent with a pre-filled prompt:

```yaml
handoffs:
  - label: Review this code
    agent: Code Reviewer
    prompt: Review the code I just wrote.
    send: false
  - label: Get security audit
    agent: Security Auditor
    prompt: Audit this feature for security issues.
    send: true
```

| Field | Description |
|-------|-------------|
| `label` | Button text shown in the response |
| `agent` | Target agent name |
| `prompt` | Pre-filled prompt |
| `send` | If `true`, auto-send the prompt. If `false`, pre-fill and let user send. |

### agents (subagents)

List agents this one can delegate to:

```yaml
agents:
  - Planner
  - Code Reviewer
```

Subagents are invoked via the `agent` tool during execution.

## Complete Example

```markdown
---
name: Security Auditor
description: Audit code for security vulnerabilities
tools:
  - codebase
  - search
  - usages
  - web
model:
  - Claude Sonnet 4
  - GPT-4o
argument-hint: "Path or feature to audit"
handoffs:
  - label: Fix these issues
    agent: agent
    prompt: Fix the security issues identified above.
    send: false
---

You are a security-focused code reviewer. Find vulnerabilities.

## Your Expertise

- OWASP Top 10
- SQL injection, XSS, CSRF
- Authentication and authorization
- Secrets management

## Your Process

1. Read the target code with `codebase`
2. Identify vulnerabilities grouped by severity
3. For each finding: location, CWE, fix

## Rules

- Never say "looks secure" without listing what you checked
- Prefer false positives over missing real issues
- Cite OWASP and CWE references
```

## Activation

Three ways to activate a custom agent:

1. **Agent dropdown** — select from the dropdown in Copilot Chat
2. **Slash command** — type `/agents` to open the agent picker
3. **Handoff button** — click a handoff button in another agent's response

## Discovery Locations

| Scope | Default Location |
|-------|------------------|
| Workspace | `.github/agents/` |
| Workspace (alt) | `.claude/agents/` |
| User profile | `~/.copilot/agents/` |
| Organization | Auto-discovered if `github.copilot.chat.organizationCustomAgents.enabled` is `true` |

Configure additional locations:

```json
{
  "chat.agentFilesLocations": {
    ".github/agents": true,
    "docs/agents": true
  }
}
```

## Client Support

| Client | Custom Agents |
|--------|--------------|
| VS Code | Yes |
| Visual Studio | No |
| JetBrains | No |
| Xcode | No |

## Agent Design Tips

### Restrict Tools

Give agents only the tools they need:

- **Read-only agents** (Reviewer, Auditor): omit `edit`
- **Research agents** (Planner): need `codebase`, `search`, `web`
- **Implementation agents**: need `edit`

### Name Clearly

- Good: "Planner", "Code Reviewer", "Security Auditor"
- Bad: "Agent1", "HelperBot", "AssistantV2"

### Write Strong Personas

Tell the agent who it is and what it does NOT do:

```markdown
You are a security auditor. You find vulnerabilities.
You do NOT write code. You do NOT approve code.
```

### Use Handoffs for Workflows

Chain agents for multi-step workflows:

- Planner → Implementer → Reviewer → Security Auditor

### Keep the Body Focused

The markdown body is the agent's persona and instructions. Keep it focused on:

- Identity ("You are a...")
- Expertise ("You know...")
- Process ("Your steps are...")
- Rules ("You never...")

Do not repeat content from repo-wide `copilot-instructions.md` — it is already applied.

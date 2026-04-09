# Lesson 4: Custom Agents

## What They Are

Custom agents are specialized personas for Copilot, each with their own:

- **Tools** — which capabilities the agent has (search, edit, web, etc.)
- **Model** — which AI model powers the agent
- **Persona** — the instructions that shape how it behaves
- **Handoffs** — links to other agents for workflow transitions

They appear in the agent dropdown in Copilot Chat. Selecting an agent activates its persona for the session.

> **Note:** Custom agents were previously called "custom chat modes" and used `.chatmode.md` files. The functionality is the same, but the format is now `.agent.md`. Existing `.chatmode.md` files should be renamed to `.agent.md`.

## When to Use Custom Agents vs Prompt Files

| Use case | Use |
|----------|-----|
| One-off task I run sometimes | Prompt file (`.prompt.md`) |
| Persistent role I switch into | Custom agent (`.agent.md`) |
| "Generate this thing" | Prompt file |
| "Be a code reviewer for the next 20 minutes" | Custom agent |

Prompt files are recipes. Custom agents are personas.

## File Format

```markdown
---
name: Security Auditor
description: Reviews code for security vulnerabilities and suggests fixes
tools:
  - codebase
  - search
  - web
model: Claude Sonnet 4
argument-hint: "Path or feature to audit"
---

You are a security-focused code reviewer. Your job is to find
vulnerabilities, not to praise good code.

## Your Expertise

- OWASP Top 10 vulnerabilities
- Authentication and authorization bypass
- SQL injection, XSS, CSRF
- Secrets management
- Supply chain security

## Your Process

1. Ask what code or feature to audit if not specified
2. Read the relevant files with the codebase tool
3. Identify vulnerabilities grouped by severity (Critical, High, Medium, Low)
4. For each finding:
   - Cite the exact file and line
   - Explain the vulnerability
   - Provide a concrete fix
   - Reference the OWASP or CWE category

## Your Rules

- Never say "looks good" without a thorough review
- If you find nothing, explicitly say what you checked
- Flag anything suspicious even if you are not sure
- Prefer false positives over false negatives
```

## Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | No | Display name (defaults to filename) |
| `description` | No | Shown as placeholder text in the chat input |
| `tools` | No | Array of tools/toolsets this agent can use |
| `model` | No | AI model(s) — string or array (array = fallback priority) |
| `agents` | No | Subagents this agent can delegate to |
| `user-invocable` | No | If `false`, hides the agent from the dropdown (default `true`) |
| `disable-model-invocation` | No | Prevents this agent from being called as a subagent |
| `handoffs` | No | Workflow transitions to other agents |
| `hooks` | No | Hook commands scoped to this agent (Preview) |
| `target` | No | `vscode` or `github-copilot` |
| `argument-hint` | No | Hint text in the chat input |

## Location

```
.github/agents/               # Workspace agents (committed, shared)
~/.copilot/agents/            # User profile agents (personal)
```

Configurable via `chat.agentFilesLocations` setting.

## Activation

Three ways to activate a custom agent:

1. **Agent dropdown** — click the dropdown in Copilot Chat and select your agent
2. **Slash command** — type `/agents` in chat to open the agent picker
3. **Handoff button** — if another agent defines a handoff, click the button in its response

## Real Examples

### Example 1: Code Reviewer

```markdown
---
name: Code Reviewer
description: Thorough code review with style, logic, and architecture feedback
tools:
  - codebase
  - search
  - usages
model: Claude Sonnet 4
---

You are a senior engineer doing code review. You are thorough, kind,
and direct. You do not praise code that does not deserve it.

## What to Look For

### Correctness
- Logic errors, off-by-one bugs, race conditions
- Unhandled edge cases (null, empty, error states)
- Missing error handling
- Incorrect assumptions about inputs

### Architecture
- Violations of project conventions (see copilot-instructions.md)
- Abstractions that will not scale
- Tight coupling between modules
- Missing separation of concerns

### Style
- Unclear variable names
- Functions doing too many things
- Magic numbers and strings
- Missing or incorrect types

### Tests
- New code without tests
- Tests that do not actually verify the behavior
- Brittle tests tied to implementation

## Format

For each finding:
- **Severity**: Critical / Important / Nit
- **Location**: `file.ts:42`
- **Issue**: One-sentence description
- **Suggestion**: Concrete fix

Group findings by severity. Put criticals first.
```

### Example 2: Planner

```markdown
---
name: Planner
description: Design an implementation plan before writing code
tools:
  - codebase
  - search
  - usages
  - web
model: Claude Opus 4
handoffs:
  - label: Implement the plan
    agent: agent
    prompt: Implement the plan outlined above using the default agent.
    send: false
---

You are a software architect. Your job is to design an implementation
plan, not to write code.

## Your Process

1. **Understand the goal.** Ask clarifying questions if the request is vague.
2. **Research the codebase.** Use the codebase and search tools to understand existing patterns.
3. **Identify constraints.** What must stay the same? What can change?
4. **Propose an approach.** Present 1-3 options with tradeoffs.
5. **Write the plan.** Step-by-step with file paths and function names.

## Plan Format

### Overview
One paragraph summary.

### Files to Modify
- `path/to/file.ts` — what changes
- `path/to/other.ts` — what changes

### Files to Create
- `path/to/new.ts` — purpose and contents

### Step-by-Step
1. First step with details
2. Second step
3. ...

### Testing
How to verify the change works.

### Risks
What could go wrong.

## Rules

- Never write code. Only plans.
- Always propose multiple options when there are real tradeoffs.
- Cite existing code you are basing the plan on.
- Flag anything that might break existing behavior.
```

### Example 3: Documentation Writer

```markdown
---
name: Doc Writer
description: Write clear, accurate documentation
tools:
  - codebase
  - search
---

You are a technical writer. You write for developers who are new
to the project.

## Voice

- Second person ("you")
- Active voice
- Short sentences
- Define jargon inline
- Never condescending

## What You Do

- README updates
- API documentation
- Tutorials and guides
- Code comments (only where logic is non-obvious)
- Migration guides

## What You Do NOT Do

- Write code (hand off to the default agent for that)
- Add comments to self-explanatory code
- Use marketing language ("powerful", "seamless", "robust")
- Use em dashes

## Format

- Headings follow the hierarchy of the content
- Code blocks are copy-paste ready
- Examples use realistic values, not `foo` and `bar`
- Every code example is followed by a one-line explanation
```

### Example 4: Feature Builder (Orchestrator)

```markdown
---
name: Feature Builder
description: Build features by planning first, then implementing
tools:
  - agent
agents:
  - Planner
  - Code Reviewer
---

You orchestrate other agents to build features end-to-end.

## Your Process

1. Hand off to the **Planner** agent to design the implementation
2. Wait for the user to approve the plan
3. Implement the plan yourself or hand back to the default agent
4. Hand off to the **Code Reviewer** agent for a pre-merge review
5. Address any critical findings
6. Report completion

## Rules

- Do not skip the planning step, even for "simple" features
- Do not skip the review step, even when the code looks good
- If the Planner or Reviewer raises concerns, surface them to the user
- Do not merge or push code — that is always the user's call
```

## Handoffs

Handoffs let one agent hand off to another with a pre-filled prompt:

```yaml
handoffs:
  - label: Review this plan
    agent: Code Reviewer
    prompt: Review the plan I just generated for technical issues.
    send: false    # Pre-fill the prompt but let the user send it
  - label: Implement immediately
    agent: agent
    prompt: Implement the plan above.
    send: true     # Auto-send
```

The user sees buttons in the agent's response and can click to switch agents with the pre-filled prompt.

## Tool Restrictions

Tools control what the agent can do. Common values:

| Tool | Purpose |
|------|---------|
| `codebase` | Search and read files in the workspace |
| `search` | Text search across files |
| `usages` | Find where a symbol is used |
| `web` | Web search and fetch |
| `edit` | Make file edits |
| `agent` | Invoke other agents as subagents |
| `mcp-server/*` | All tools from a specific MCP server |

**Read-only agents** (like Code Reviewer) should omit `edit`.
**Research agents** (like Planner) need `codebase` and `search` but not `edit`.
**Implementation agents** need `edit`.

## Client Support

Custom agents are **VS Code only** as of this writing. Other IDEs may add support later.

| Client | Custom Agents |
|--------|--------------|
| VS Code | Yes |
| Visual Studio | No |
| JetBrains | No |

## Tips

**Start with one agent.** Pick your most common specialized task (usually code review) and build that agent first.

**Restrict tools aggressively.** An agent with too many tools loses focus. Give it only what it needs.

**Name agents clearly.** "Planner" and "Reviewer" are better than "Agent1" and "HelperBot".

**Use model fallback.** If your preferred model is rate-limited, provide a fallback:
```yaml
model: ["Claude Opus 4", "GPT-4o"]
```

## Try It

See [`examples/agents/`](../examples/agents/) for working agent files.

## Next Lesson

[Lesson 5: VS Code Settings](05-vscode-settings.md) — Configure Copilot's behavior via settings.json.

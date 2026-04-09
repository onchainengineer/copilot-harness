# Lesson 6: MCP Servers

## What Is MCP?

Model Context Protocol (MCP) is an open standard for giving AI models access to external tools and data. Copilot supports MCP servers, which means you can extend it with:

- **Databases** — query your Postgres, MySQL, or MongoDB
- **APIs** — fetch data from GitHub, Jira, Linear, Slack
- **Filesystem** — access files outside the workspace
- **Custom tools** — run your own scripts and return results
- **Documentation** — query internal docs, wikis, knowledge bases

An MCP server is a small program that exposes tools, resources, and prompts. Copilot connects to it and can invoke its capabilities during chat.

## Configuration

MCP servers are configured in `.vscode/mcp.json`:

```json
{
  "servers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "${workspaceFolder}"
      ]
    }
  }
}
```

Each entry defines:
- **Key** — the server name (used in tool references)
- **command** — the executable to run
- **args** — arguments to pass
- **env** — optional environment variables

## Example: GitHub MCP Server

Give Copilot access to your GitHub issues, PRs, and repos:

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

After enabling, Copilot can:
- List open issues and PRs
- Read issue comments and descriptions
- Search code across repos
- Create issues and comments
- Check workflow run status

## Example: Filesystem MCP Server

Access files outside the workspace:

```json
{
  "servers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/me/docs",
        "/Users/me/notes"
      ]
    }
  }
}
```

Copilot can now read files in `/Users/me/docs` and `/Users/me/notes` without them being in your workspace.

## Example: PostgreSQL MCP Server

Query a Postgres database directly:

```json
{
  "servers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://user:pass@localhost:5432/mydb"
      ]
    }
  }
}
```

Now Copilot can:
- List tables and their schemas
- Run SELECT queries (read-only by default)
- Explain query plans
- Suggest indexes

## Example: Multiple Servers

Combine multiple servers in one config:

```json
{
  "servers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${env:GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "${env:DATABASE_URL}"
      ]
    },
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "${env:SLACK_TOKEN}",
        "SLACK_TEAM_ID": "${env:SLACK_TEAM_ID}"
      }
    }
  }
}
```

## Environment Variables

Use `${env:VARIABLE_NAME}` to reference environment variables:

```json
{
  "env": {
    "API_KEY": "${env:MY_API_KEY}"
  }
}
```

**Never** hardcode secrets in `mcp.json`. The file is committed to the repo. Always use environment variables.

## Restricting Tools in Agents

Custom agents can restrict which MCP tools they have access to:

```markdown
---
name: Issue Researcher
description: Research GitHub issues and provide context
tools:
  - codebase
  - github/list_issues
  - github/get_issue
  - github/search_code
---

You research GitHub issues to help the user understand context before
making changes.
```

Use `server-name/tool-name` to reference specific tools, or `server-name/*` to include all tools from a server.

## Restricting Tools in Prompts

Same syntax works in prompt files:

```markdown
---
description: "Find related issues for current work"
tools:
  - github/search_issues
  - github/list_issues
---

Search GitHub for issues related to the current file and summarize them.
```

## Popular MCP Servers

Official and community MCP servers for common use cases:

| Server | Purpose |
|--------|---------|
| `@modelcontextprotocol/server-filesystem` | Access files outside workspace |
| `@modelcontextprotocol/server-github` | GitHub API (issues, PRs, code search) |
| `@modelcontextprotocol/server-postgres` | PostgreSQL queries |
| `@modelcontextprotocol/server-sqlite` | SQLite queries |
| `@modelcontextprotocol/server-slack` | Slack messages and channels |
| `@modelcontextprotocol/server-memory` | Persistent memory across sessions |
| `@modelcontextprotocol/server-puppeteer` | Web browsing and screenshots |
| `@modelcontextprotocol/server-fetch` | HTTP requests |

Browse the full registry at [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers).

## Writing Your Own MCP Server

You can write a custom MCP server for internal tools. The protocol supports:

- **Tools** — functions Copilot can call (like `search_tickets(query)`)
- **Resources** — data Copilot can read (like file contents, database rows)
- **Prompts** — reusable prompt templates

Languages with SDKs: TypeScript, Python, Rust, Go.

Minimal TypeScript example:

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server({ name: "my-tool", version: "1.0.0" });

server.setRequestHandler("tools/list", async () => ({
  tools: [
    {
      name: "get_deployment_status",
      description: "Check the current deployment status",
      inputSchema: {
        type: "object",
        properties: { environment: { type: "string" } },
      },
    },
  ],
}));

server.setRequestHandler("tools/call", async (request) => {
  if (request.params.name === "get_deployment_status") {
    const env = request.params.arguments.environment;
    const status = await checkDeployStatus(env);
    return { content: [{ type: "text", text: status }] };
  }
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

Register it in `mcp.json`:

```json
{
  "servers": {
    "deploy-tool": {
      "command": "node",
      "args": ["./scripts/mcp-deploy.js"]
    }
  }
}
```

## Security Considerations

MCP servers can be powerful — and powerful tools can be dangerous.

**Safe patterns:**
- Database servers: use read-only credentials by default
- Filesystem servers: restrict paths to specific directories
- API servers: use tokens with minimal scopes
- Custom servers: validate all inputs, log all actions

**Avoid:**
- Giving MCP servers access to production databases without confirmation steps
- Storing credentials in `mcp.json` (use environment variables)
- Enabling write operations in servers used during unattended chat sessions
- Running untrusted MCP servers from unknown sources

## Checking MCP Status

In VS Code:

1. Open the Copilot Chat view
2. Click the tool icon (shows available tools)
3. You will see a list grouped by MCP server
4. Click to enable/disable individual tools

Tools not shown here are not available to Copilot. If your MCP server is not listed, check the VS Code output panel for errors.

## Common Issues

**Server not appearing.** Check that `mcp.json` is in `.vscode/`, not the repo root. Restart VS Code after changes.

**Authentication errors.** MCP servers often need tokens. Check the server's documentation for required environment variables.

**Too many tools.** If a server exposes 50+ tools, Copilot might not pick the right one. Restrict tools in your agents or prompts.

**Slow responses.** MCP servers run as separate processes. Some take seconds to start up. Check server logs in VS Code's output panel.

## Try It

See [`examples/mcp/`](../examples/mcp/) for working MCP configurations.

## Next Lesson

[Lesson 7: Complete Harness](07-complete-harness.md) — Put it all together for a real project.

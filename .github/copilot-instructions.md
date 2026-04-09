# Copilot Harness

## Overview

A documentation-only repository teaching how to configure GitHub Copilot with custom instructions, prompt files, custom agents, and VS Code settings. This repo is itself an example of every pattern it teaches.

## Tech Stack

- Markdown only (no application code)
- No build system, no package manager
- CI: markdown linting and link checking

## Commands

```bash
npx markdownlint-cli2 "**/*.md"    # Lint markdown
npx lychee "**/*.md"               # Check for broken links
```

## Structure

- `lessons/` — 7 progressive lessons from `copilot-instructions.md` to full harness
- `examples/` — Working examples of every pattern
  - `copilot-instructions/` — Repo-wide instruction examples
  - `path-instructions/` — `.instructions.md` files
  - `prompts/` — `.prompt.md` files
  - `agents/` — `.agent.md` files
  - `vscode-settings/` — `settings.json` examples
  - `mcp/` — `mcp.json` examples
  - `real-world/` — A complete harness for a realistic project
- `reference/` — Schema references and cheat sheet
- `.github/` — The repo's own Copilot config (dogfooding)

## Conventions

- American English, second person ("you"), active voice
- ATX headings (`#`, not underlines)
- Tables for reference content, bullets for lists
- Define technical terms on first use
- Code examples must be copy-paste ready
- Conventional commits: `docs:`, `fix:`, `feat:`, `chore:`

## Content Guidelines

- Every lesson ends with a "Next Lesson" link
- Every example is self-contained and runnable
- Reference docs follow a consistent structure: fields table → glob/value reference → example → client support
- Never use marketing language ("powerful", "seamless", "robust")
- Never use em dashes in source

## Before Declaring Work Complete

- All markdown renders without syntax errors
- All internal links point to existing files
- All YAML frontmatter is valid
- All code examples are syntactically correct

## Things to Avoid

- Do not add application code or build systems
- Do not use jargon without defining it
- Do not duplicate content across lessons (link instead)
- Do not reference tools or features from other AI products (Claude Code, Cursor) — this repo is Copilot-only
- Do not use smart quotes or em dashes
- Do not add dependencies

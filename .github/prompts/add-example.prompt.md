---
description: "Add a new working example to the examples directory"
name: add-example
agent: agent
argument-hint: "Type of example (instructions, prompt, agent, etc.)"
---

Add a new example of type `${input:type}` to the examples directory.

## Process

1. Ask me what the example should demonstrate
2. Determine the correct subdirectory:
   - `copilot-instructions/` — full `copilot-instructions.md` examples
   - `path-instructions/` — `.instructions.md` files
   - `prompts/` — `.prompt.md` files
   - `agents/` — `.agent.md` files
   - `vscode-settings/` — `settings.json` examples
   - `mcp/` — `mcp.json` examples
3. Create the file following `.github/instructions/examples.instructions.md`
4. Update the lesson(s) that reference this example type to mention the new file
5. Update `README.md` if appropriate

## Rules

- File must be self-contained and copy-ready
- Use realistic project names and paths
- YAML frontmatter must be valid
- Content must match existing examples in style and depth

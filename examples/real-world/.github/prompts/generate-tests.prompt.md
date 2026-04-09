---
description: "Generate tests for the selected code or current file"
name: generate-tests
agent: agent
---

Generate tests for `${selection}` or the currently open file.

## Requirements

Follow `.github/instructions/tests.instructions.md`:

- Vitest with `describe` and `it`
- `@testing-library/react` + `userEvent` for components
- Mock external dependencies with `vi.mock()`
- Co-locate the test file next to the source

## Coverage

Cover:
1. Happy path
2. Edge cases (empty, null, boundary values)
3. Error cases
4. User interactions (for components)

## After Generating

- Run the new test file and verify it passes
- Fix any failures before reporting completion

---
description: "Generate comprehensive tests for the selected code"
name: generate-tests
agent: agent
---

Generate comprehensive tests for `${selection}` or the file I am currently viewing if nothing is selected.

## Requirements

Follow the conventions in `.github/instructions/tests.instructions.md`:

- Use Vitest (not Jest)
- Use `describe` and `it` blocks
- Mock external dependencies with `vi.mock()`
- For components, use `@testing-library/react` and `userEvent`
- Test behavior, not implementation details

## Coverage Goals

Cover these cases:

1. **Happy path** — expected inputs produce expected outputs
2. **Edge cases** — empty inputs, null, undefined, boundary values
3. **Error cases** — invalid inputs, thrown errors, rejected promises
4. **State transitions** — if the code has state, test each transition
5. **Interactions** — for components, test user interactions with `userEvent`

## Output

- Create the test file next to the source file with `.test.ts` or `.test.tsx` extension
- If the test file already exists, add new test cases without removing existing ones
- Do not modify the code being tested

## Before Finishing

- Run `npm test -- <new-test-file>` to verify the tests pass
- If any test fails, debug and fix before reporting completion
- Report the list of test cases added

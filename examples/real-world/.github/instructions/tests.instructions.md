---
applyTo: "**/*.test.ts,**/*.test.tsx"
description: "Vitest testing rules"
---

# Test Rules

- Vitest, not Jest (import from `vitest`)
- Use `describe` and `it`
- Co-located with source files
- Mock with `vi.mock()`, reset in `beforeEach`
- Use `@testing-library/react` and `userEvent` for components
- Test behavior, not implementation
- Cover happy path, edge cases, and errors
- Never test private methods or internal state

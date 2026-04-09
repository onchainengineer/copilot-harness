---
applyTo: "**/*.test.ts,**/*.test.tsx,**/*.spec.ts"
description: "Vitest testing conventions"
---

# Testing Rules

## Setup

- Test files live next to the code they test
- Use Vitest, not Jest
- Import from `vitest`, not `@jest/globals`
- Use `describe` for the unit under test, `it` for individual behaviors

## Structure

```ts
import { describe, it, expect, beforeEach, vi } from 'vitest';

describe('UserService', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  describe('createUser', () => {
    it('creates a user with valid input', async () => {
      // Arrange
      // Act
      // Assert
    });

    it('throws when email is invalid', async () => {
      // ...
    });
  });
});
```

## Assertions

- `expect(x).toBe(y)` for primitives
- `expect(x).toEqual(y)` for objects and arrays
- `expect(fn).toHaveBeenCalledWith(...)` for mock calls
- `expect(fn).rejects.toThrow()` for async errors
- Avoid snapshot tests except for intentionally stable output

## Mocking

- `vi.mock('./module')` for module mocks
- `vi.fn()` for function mocks
- `vi.useFakeTimers()` for time-dependent code
- Reset mocks in `beforeEach` or `afterEach`
- Mock at the module boundary, not internal functions

## Component Tests

- Use `@testing-library/react`
- Prefer `getByRole`, `getByLabelText`, `getByText` over `getByTestId`
- Use `userEvent` (not `fireEvent`) for interactions
- Wrap in `render()` — do not manually mount

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

it('calls onClick when button is clicked', async () => {
  const onClick = vi.fn();
  render(<Button onClick={onClick}>Click me</Button>);
  await userEvent.click(screen.getByRole('button'));
  expect(onClick).toHaveBeenCalledOnce();
});
```

## What to Test

- User-visible behavior
- Edge cases (empty, null, error states)
- Accessibility (keyboard navigation, ARIA attributes)
- Integration between modules

## What NOT to Test

- Implementation details (internal state, private methods)
- Third-party library internals
- Styles or exact DOM structure
- Generated code

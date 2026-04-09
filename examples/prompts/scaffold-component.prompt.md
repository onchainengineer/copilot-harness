---
description: "Scaffold a new React component with types, styles, and tests"
name: scaffold-component
agent: agent
argument-hint: "Component name (e.g., UserCard)"
---

Scaffold a new React component named `${input:componentName:e.g., UserCard}`.

## Generate

1. **Component file** at `src/components/${input:componentName}.tsx`
2. **Test file** at `src/components/${input:componentName}.test.tsx`
3. **Story file** at `src/components/${input:componentName}.stories.tsx` (if Storybook is present)

## Requirements

Follow the conventions in `.github/instructions/react.instructions.md`:

- Functional component with explicit `Props` type
- Named export, no default export
- Tailwind classes for styling
- Co-located test file using Vitest + React Testing Library

## Component Template

```tsx
type Props = {
  // Ask me what props are needed if not obvious
};

export function ${input:componentName}(props: Props) {
  return (
    <div className="...">
      {/* content */}
    </div>
  );
}
```

## Test Template

```tsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { ${input:componentName} } from './${input:componentName}';

describe('${input:componentName}', () => {
  it('renders', () => {
    render(<${input:componentName} />);
    // Add meaningful assertions
  });
});
```

## Steps

1. Ask me what props the component needs if I did not provide them
2. Generate all files
3. Update `src/components/index.ts` to re-export the new component (if the index file exists)
4. Run `npm run typecheck` to verify the component compiles
5. Report the created files

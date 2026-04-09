---
applyTo: "src/components/**/*.tsx,app/**/*.tsx"
description: "React component conventions"
---

# React Component Rules

## Structure

- Functional components only (no class components)
- Named exports, no default exports
- One component per file (exceptions: tightly coupled subcomponents)
- File name matches the component name: `UserCard.tsx` exports `UserCard`

## Props

- Define a `Props` type above the component
- Destructure props in the parameter list
- Do not use `React.FC` (it adds implicit children and is unnecessary)
- Use `PropsWithChildren<Props>` when you need children

```tsx
type Props = {
  title: string;
  onClose: () => void;
};

export function Modal({ title, onClose }: Props) {
  return <div>...</div>;
}
```

## State

- Use `useState` for component-local state
- Use Zustand for cross-component state (stores in `src/stores/`)
- Use Tanstack Query for server state (never `useEffect` for fetching)
- Derive values during render, not in state

## Styling

- Tailwind classes only
- No inline styles
- No CSS modules (project standardized on Tailwind)
- Use `clsx` or `cn()` utility for conditional classes

## Accessibility

- Every interactive element must be keyboard accessible
- Images need `alt` text (empty string for decorative images)
- Form inputs need associated labels (use `htmlFor`)
- Use semantic HTML (`button`, `nav`, `main`) over generic `div` with roles
- Focus states must be visible

## What to Avoid

- Do not use `any` type
- Do not use `React.FC`
- Do not fetch data in `useEffect`
- Do not use inline event handlers that cause re-renders
- Do not suppress ESLint warnings without a comment explaining why

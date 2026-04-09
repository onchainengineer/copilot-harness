---
applyTo: "examples/**/*.md"
description: "Rules for example files"
---

# Example File Rules

## Self-Contained

- Every example must work standalone
- Include all required frontmatter fields
- Include the filename in a heading or comment at the top when the file would live in a specific location

## Realistic Content

- Use realistic project names (Acme Dashboard, Service API)
- Use realistic file paths (`src/components/UserCard.tsx`, not `foo/bar.js`)
- Use realistic conventions developers actually follow

## Frontmatter Validity

- All YAML frontmatter must be valid
- Required fields must be present
- `applyTo` patterns must be syntactically correct globs

## No Cross-References to Tool Guides

Example files should be copy-ready. Do not reference this repo's lessons or other examples from inside an example file — someone copying the example should not need to pull other files.

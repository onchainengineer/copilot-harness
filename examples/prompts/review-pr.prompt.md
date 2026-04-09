---
description: "Review the current git diff for issues"
name: review-pr
agent: ask
---

Review the current git diff against the main branch. Focus on issues that matter.

## Check for These

### Critical

- Security vulnerabilities (SQL injection, XSS, auth bypass, secrets in code)
- Data loss risks (missing transactions, unsafe migrations, destructive operations)
- Breaking changes to public APIs without versioning
- Race conditions or concurrency bugs

### Important

- Logic errors or incorrect behavior
- Missing error handling
- Missing tests for new functionality
- Violations of project conventions (see `.github/instructions/`)
- Performance regressions (N+1 queries, unnecessary re-renders, large bundle additions)

### Nits

- Unclear variable names
- Code that duplicates existing utilities
- Comments that restate the code
- Inconsistent style

## Process

1. Run `git diff origin/main...HEAD` to get the diff
2. Read the changed files in context (not just the diff hunks)
3. Identify issues grouped by severity
4. For each issue:
   - Cite the file and line number
   - Explain the problem in one sentence
   - Suggest a concrete fix

## Format

```
## Critical (n)

### file.ts:42
Issue: [one sentence]
Fix: [concrete suggestion or code snippet]

## Important (n)

...

## Nits (n)

...

## Summary

[One paragraph overview and recommendation: merge, fix-then-merge, or hold]
```

## Rules

- Do not praise code that is fine. Only point out problems.
- If the diff looks good, say "No blocking issues found" with a brief note on what you checked.
- Never hide concerns. If something looks wrong but you are not sure, surface it as "worth double-checking".

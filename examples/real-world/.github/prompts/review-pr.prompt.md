---
description: "Review current diff for issues"
name: review-pr
agent: Reviewer
---

Review the current git diff against `main`. Find issues grouped by severity:

- **Critical**: security, data loss, breaking changes
- **Important**: logic errors, missing tests, convention violations
- **Nits**: style, naming, minor improvements

For each finding: cite `file:line`, explain the issue in one sentence, suggest a fix.

If nothing is wrong, state explicitly what you checked.

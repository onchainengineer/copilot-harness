---
description: "Add a new lesson to the copilot-harness repo"
name: add-lesson
agent: agent
argument-hint: "Lesson topic"
---

Add a new lesson about `${input:topic}` to the copilot-harness repo.

## Process

1. Determine the lesson number (highest existing + 1)
2. Create `lessons/NN-topic-slug.md`
3. Follow the structure in `.github/instructions/lessons.instructions.md`
4. Update `README.md` to include the new lesson in the learning path table
5. Update `lessons/07-complete-harness.md` or another "Next lesson" link if needed

## Lesson Structure

- Title: `# Lesson N: Topic`
- "What is it?" section
- "Why it matters" section
- Main content with examples
- "Try it" pointing to an example directory
- "Next lesson" link at bottom

## Before Finishing

- Verify all internal links resolve
- Run `npx markdownlint-cli2 lessons/` to lint
- Report the created file path

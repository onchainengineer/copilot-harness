# Contributing to Copilot Harness

Thank you for helping improve this guide! Contributions of all sizes are welcome, from typo fixes to new lessons.

## Quick Start

```bash
git clone https://github.com/YOUR-USERNAME/copilot-harness.git
cd copilot-harness
git checkout -b my-contribution
# Make your changes
git commit -m "docs: describe your change"
git push origin my-contribution
# Open a PR on GitHub
```

## What to Contribute

### Easy

- Fix typos, grammar, or broken links
- Improve explanations (clearer wording, better examples)
- Add realistic values to examples that use placeholders

### Medium

- Add a new example file (instruction, prompt, or agent)
- Translate a lesson into another language
- Add a `copilot-instructions.md` example for a new tech stack

### Harder

- Write a new lesson on a topic not yet covered
- Add a new reference doc
- Improve the real-world example

## Writing Style

This repo uses a consistent voice defined in `.github/copilot-instructions.md`:

- Second person ("you"), active voice
- Short sentences, short paragraphs
- Define technical terms on first use
- American English
- No em dashes, no marketing language

If you use GitHub Copilot to help you write, the voice will be applied automatically because Copilot reads `.github/copilot-instructions.md`.

## Verify Your Changes

Before opening a PR:

```bash
# Lint markdown
npx markdownlint-cli2 "**/*.md"

# Check for broken links
npx lychee "**/*.md"
```

## Commit Convention

Use Conventional Commits:

- `docs:` — Documentation changes (most common)
- `fix:` — Fix an error in existing content
- `feat:` — Add a new lesson, example, or reference
- `chore:` — Non-content changes (CI, config)

Examples:

- `docs: clarify applyTo glob syntax in lesson 2`
- `fix: correct broken link to prompt schema reference`
- `feat: add Ruby on Rails copilot-instructions example`

## Getting Help

Stuck? Open an issue with the `question` label and we will help.

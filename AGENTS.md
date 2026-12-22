# AGENTS.md

Instructions for coding agents (Claude, Codex) working in this repo.

This is a public repo of reusable PM tools: eval rubrics, experiment plans (fake-door tests, A/A checks), templates and small scripts.

## Working here

- Everything here is public. Use only general or made-up examples. No former-employer internals, no client data.
- Prefer plain Markdown and small, dependency-free scripts that someone can read in one sitting.
- Each tool gets a short README: what it's for, when to use it, an example.

## Review guidelines

Claude writes the code here; a second model reviews every PR. Reviewers: flag real problems, not style.

- Bugs first: wrong logic, off-by-one, unhandled None/empty cases, wrong return types, broken error paths.
- Anything that would leak a secret, API key, phone number or personal data into the repo, logs or a commit.
- Tests: new behavior needs a test; a changed test must still test something real. Never accept a skipped or deleted test that hides a failure.
- Changes outside what the PR says it does.
- Keep comments short and actionable. Mark each as must-fix or nit. Skip pure formatting nits.
- Flag anything that reads like a former employer's internal data, metrics or names.

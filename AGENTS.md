# Global knowledge

Durable, project-agnostic knowledge for DSH sessions is stored at `~/.dshlyn/`.

## Before substantive work

Before planning, implementing, debugging, or reviewing work that involves a
language, library, framework, tool, or engineering practice, check whether the
store covers it:

1. Read `~/.dshlyn/INDEX.md`.
2. If a matching domain exists, read its README and the relevant topic notes
   before acting.
3. If the store does not cover the domain, continue normally.

Notes are distilled guidance, not authority over current code, current
official documentation, or the user's instructions. Verify version-specific
claims when it matters.

## When to learn

Add or update knowledge only when the user explicitly asks to learn, study,
research, or remember something. Use the `learn` skill for that workflow.
Do not record new lessons during ordinary work.

If a note is directly contradicted by current code or an authoritative
source, correct that specific factual error immediately and report it in
the final response.

## Boundaries

- The store is project-agnostic. Store only reusable knowledge; flag
  project-specific material instead of adding it here.
- Never store secrets, credentials, tokens, or confidential project internals.

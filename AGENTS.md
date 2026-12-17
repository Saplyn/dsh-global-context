# Global knowledge

Durable, project-agnostic knowledge for DSH sessions is stored at `~/.dshlyn/`.
Layout, conventions, and sync rules are documented in
`~/.dshlyn/AGENT_README.md`.

## Before substantive work

Before planning, implementing, debugging, or reviewing work that involves a
language, library, framework, tool, or engineering practice, check whether the
store covers it:

1. Read `~/.dshlyn/INDEX.md`.
2. If a matching domain exists, read its README and the relevant topic notes
   before acting.
3. Compare the project's actual versions (manifests, lockfiles, runtime,
   package metadata) with the note's `Applies to` line and last-verified date.
   If the project is materially newer — a new major version, or several minor
   releases — check the current official documentation and release notes
   first. If the note is stale, update it (and its header) before relying on
   it, then report the refresh. Fast-moving ecosystems such as JavaScript/web
   require this check often.
4. If the store does not cover the domain, continue normally.

Notes are distilled guidance, not authority over current code, current
official documentation, or the user's instructions. Verify version-specific
claims when it matters.

## When to learn

Add or update knowledge when:

- the user explicitly asks to learn, study, research, or remember something
  (use the `learn` skill);
- a version refresh is required by step 3 above; or
- a note is directly contradicted by current code or an authoritative source
  (correct that specific error).

Do not record unrelated new lessons during ordinary work. When refreshing a
note, update only what current sources show is stale, and report what changed.

After any store update, commit and push to `origin` using Conventional Commits:
`docs(<domain>)` for knowledge notes, `fix(<domain>)` for verified factual
corrections, `docs(workflow)` for agent instructions, and `chore(store)` for
maintenance (see `~/.dshlyn/knowledge/git/conventional-commits.md`). Do not
force-push unless the user explicitly requests a history rewrite; when asked,
verify the remote and use `--force-with-lease`. If the push fails, leave the
commit local and report it.

## Boundaries

- The store is project-agnostic. Store only reusable knowledge; flag
  project-specific material instead of adding it here.
- Never store secrets, credentials, tokens, or confidential project internals.

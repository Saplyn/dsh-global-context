# Global knowledge

This is the standalone router. The checkout containing this file is the store
root (normally `~/.dshlyn/knowledge/`). Paths below are relative to that root.
See `AGENT_README.md` for layout, conventions and sync rules. If the
`dsh-knowledge` tools are present, `knowledge_status` identifies the active
checkout; use its rules and never publish changes to another checkout.

## Before substantive work

Before planning, implementing, debugging, or reviewing work that involves a
language, library, framework, tool, or engineering practice, check whether the
store covers it:

1. Search with `knowledge_search` or, without the plugin, read `INDEX.md`.
2. Read the matching domain guide and relevant notes via `knowledge_read`
   or, in standalone mode, directly from `knowledge/<domain>/`.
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
  (use the `learn` skill when the `dsh-knowledge` plugin is installed;
  otherwise follow `AGENT_README.md`);
- a version refresh is required by step 3 above; or
- a note is directly contradicted by current code or an authoritative source
  (correct that specific error).

Do not record unrelated new lessons during ordinary work. When refreshing a
note, update only what current sources show is stale, and report what changed.

With the plugin, always preview and save notes via `knowledge_update`. Never
edit indexes by hand or work around a rejected or unavailable write tool.
After updating this store, commit and push to `origin` using Conventional Commits:
`docs(<domain>)` for knowledge notes, `fix(<domain>)` for verified factual
corrections, `docs(workflow)` for agent instructions, and `chore(store)` for
maintenance (see [Conventional Commits](knowledge/git/conventional-commits.md)). Do not
force-push unless the user explicitly requests a history rewrite; when asked,
verify the remote and use `--force-with-lease`. If the push fails, leave the
commit local and report it.

## Boundaries

- The store is project-agnostic. Store only reusable knowledge; flag
  project-specific material instead of adding it here.
- Never store secrets, credentials, tokens, or confidential project internals.

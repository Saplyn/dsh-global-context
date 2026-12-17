---
name: learn
description: Use when the user explicitly asks to learn, study, research, or remember something for the global DSH knowledge store. Researches primary sources, writes or updates curated notes under ~/.dshlyn/knowledge/, updates indexes, and commits the result. Not for project-specific facts or ordinary work.
---

# Learn

Maintain the global knowledge store at `~/.dshlyn`. Invoke only for explicit
learning requests. Ordinary work must not add knowledge, except for correcting
a directly verified factual error in an existing note (see
`~/.dshlyn/AGENTS.md`).

## Ground rules

- Store only reusable, project-agnostic knowledge. Project-specific
  architecture, internal APIs, and one-project setup do not belong here; a
  user-global environment or toolchain fact that affects work across projects
  may be recorded in the relevant domain note.
- Never write secrets, credentials, tokens, or confidential project internals.
- Write notes in English. Technical names, code, errors, and quotations stay
  as-is.
- Default to a focused survey: official documentation and a few strong
  sources, then a domain README and a handful of focused topic notes. Go
  deeper only when the user asks.
- Notes are conclusions, not research dumps. No raw search results, no long
  excerpts from copyrighted sources.
- Do not create new DSH skills unless the user asks. Notes are the default
  product.

## Scope, structure, and sources

- Treat the user's suggested links as starting points, not as boundaries. Use
  other credible primary sources when they improve the notes, and record which
  sources were added.
- You choose the structure. Split, merge, or reorganize notes when that makes
  them easier to retrieve; update the domain README and `INDEX.md` after a
  reorganization.
- Add adjacent topics that clearly improve the requested domain. For a
  substantial adjacent subject (a new note, tool, or library), flag it in the
  report or ask the user before doing a deep study.
- Record every resource the user suggested in the domain README, even if the
  first pass only summarizes it.
- If you discover a worthwhile tool or topic the user did not mention, mention
  it in the report as a candidate for a later study rather than silently
  expanding the scope.
- Durable machine or toolchain facts that affect commands (for example, a Node
  version manager) belong in the relevant domain note, not in project notes.

## Workflow

1. **Scope.** Identify the domain (language, library, tool, or practice) and
   the topic. If it is clearly project-specific, stop and flag it. Ask the
   user only if the target or scope is genuinely ambiguous.
2. **Check what exists.** With `dsh-knowledge`, use `knowledge_status` or
   `knowledge_search`, then `knowledge_read` for `domain/README` and relevant
   `domain/topic` IDs. Without those tools, read `~/.dshlyn/INDEX.md`, the
   matching domain `README.md` and topic notes directly. Update existing
   files instead of creating duplicates. For a project request, compare the
   project's actual versions with the existing notes; a materially newer
   version triggers the version-drift refresh in `~/.dshlyn/AGENTS.md`.
3. **Research.** Use web search/fetch when available. Prefer primary sources:
   official documentation, source repositories, RFCs, release notes, and
   official guides. Use secondary sources only for context. When sources
   conflict, prefer the current official source and state the uncertainty.
   Note versions and dates. If you cannot verify something, mark it
   `needs-recheck` rather than asserting it.
4. **Write the notes.** Create or update files under
   `~/.dshlyn/knowledge/<domain>/`. Give each topic a `# Title` followed by:

   ```markdown
   > Last verified: YYYY-MM-DD · Applies to: <versions or "any"> · Status: verified
   > Sources: [title](url), [title](url)
   ```

   Use `needs-recheck` for unverified or version-sensitive claims. Cite
   specific claims inline when non-obvious. Keep each note focused; split
   broad subjects into several topic files. Use relative links to related
   notes. Update `Last verified` when you re-verify a note.
   If `knowledge_update` is available for this store, validate the complete
   note with `dryRun: true`, using `revision` from a full `knowledge_read`
   (follow pagination) or `new` for a new topic. Supply `summary` for the
   topic and `covers` for the entire domain when adding or changing those
   cells. Check the paths, then repeat with the original revision and
   `dryRun: false`. Re-read and reconcile conflicts. Never bypass a file
   policy denial. Without the plugin, edit the Markdown directly.
5. **Update indexes.** Check the plugin-maintained entries or, for manual
   edits, add or update the domain's `README.md` (scope plus a
   topic table) and the matching row in `~/.dshlyn/INDEX.md`. Domain READMEs
   link topic files relative to the domain directory; `INDEX.md` links domain
   READMEs relative to the store root. The `Covers` column should include the
   terms a future session might use. Keep both indexes accurate.
6. **Promote procedures only on request.** If the user asks for the learned
   material to be available as a DSH skill, create
   `~/.dshlyn/skills/<name>/SKILL.md` with frontmatter `name` and `description`
   (kebab-case name; the description says when to use it), a concise procedure,
   and links to the supporting notes. Do not create skills unprompted.
7. **Commit and push.** The plugin never runs Git. Unless the user specifies
   otherwise, review the diff in `~/.dshlyn`, stage only this session's
   intended changes, and commit using
   [Conventional Commits](../../knowledge/git/conventional-commits.md).
   Use `docs(<domain>): add <topic> notes` or
   `docs(<domain>): refresh <topic> for <version>` for knowledge,
   `fix(<domain>): ...` for verified factual corrections, `docs(workflow): ...`
   for agent-instruction updates, and `chore(store): ...` for maintenance.
   Make one commit per learning session. Push to `origin` (the public GitHub
   repository). If the push is rejected because the remote moved, reconcile
   before retrying; do not force-push unless the user explicitly requests a
   history rewrite. When asked to rewrite, verify the remote and use
   `--force-with-lease`. If the push fails, report it and leave the commit
   local for a retry.
8. **Report.** In the final response give: the key takeaways (brief), files
   added/updated, commit hash and push status, sources worth remembering,
   anything marked `needs-recheck`, any project-specific material you declined
   to store, and optional follow-up topics you discovered.

See `~/.dshlyn/AGENT_README.md` for the store's full conventions.

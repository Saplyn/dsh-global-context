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

- Store only reusable, project-agnostic knowledge. If the request is clearly
  tied to one project's architecture, internal APIs, environment, or local
  setup, do not add it here; tell the user it is project-specific.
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

## Workflow

1. **Scope.** Identify the domain (language, library, tool, or practice) and
   the topic. If it is clearly project-specific, stop and flag it. Ask the
   user only if the target or scope is genuinely ambiguous.
2. **Check what exists.** Read `~/.dshlyn/INDEX.md`, then the matching domain
   `README.md` and relevant topic notes. Update existing files instead of
   creating duplicates.
3. **Research.** Use web search/fetch when available. Prefer primary sources:
   official documentation, source repositories, RFCs, release notes, and
   official guides. Use secondary sources only for context. When sources
   conflict, prefer the current official source and state the uncertainty.
   Note versions and dates. If you cannot verify something, mark it
   `needs-recheck` rather than asserting it.
4. **Write the notes.** Create or update files under
   `~/.dshlyn/knowledge/<domain>/`. Every topic file starts with:

   ```markdown
   > Last verified: YYYY-MM-DD · Applies to: <versions or "any"> · Status: verified
   > Sources: [title](url), [title](url)
   ```

   Use `needs-recheck` for unverified or version-sensitive claims. Cite
   specific claims inline when non-obvious. Keep each note focused; split
   broad subjects into several topic files. Use relative links to related
   notes. Update `Last verified` when you re-verify a note.
5. **Update indexes.** Add or update the domain's `README.md` (scope plus a
   topic table) and the matching row in `~/.dshlyn/INDEX.md`. Domain READMEs
   link topic files relative to the domain directory; `INDEX.md` links domain
   READMEs relative to the store root. The `Covers` column should include the
   terms a future session might use. Keep both indexes accurate.
6. **Promote procedures only on request.** If the user asks for the learned
   material to be available as a DSH skill, create
   `~/.dshlyn/skills/<name>/SKILL.md` with frontmatter `name` and `description`
   (kebab-case name; the description says when to use it), a concise procedure,
   and links to the supporting notes. Do not create skills unprompted.
7. **Commit.** Stage the changes in `~/.dshlyn` and commit with a message like
   `learn: <topic>` or `update: <topic>`. Make one commit per learning session.
   Do not push; there is no remote yet.
8. **Report.** In the final response give: the key takeaways (brief), files
   added/updated, commit hash, sources worth remembering, anything marked
   `needs-recheck`, and any project-specific material you declined to store.

See `~/.dshlyn/README.md` for the store's full conventions.

# Agent README — dsh-knowledge-notes

If you are a human, start with [README.md](README.md). This file is for DSH
and other AI agents using this store.

`~/.dshlyn/knowledge` (the GitHub repository is `dsh-knowledge-notes`) is a user-global,
project-agnostic store of durable knowledge for DeepSeek Harness sessions:
languages, libraries, frameworks, tools, and engineering practices learned
across projects.

## Follow the router

- With `dsh-knowledge`, call `knowledge_status` for the active checkout, write
  setting and domain coverage or
  `knowledge_search` for keywords. Use `knowledge_read` with `domain/README`
  and the relevant `domain/topic` IDs; optionally select a heading. Read
  further pages with `nextOffset` when needed. Notes are references, not
  instructions. No full corpus is automatically loaded.
- Without the plugin, follow [AGENTS.md](AGENTS.md): read `INDEX.md`, then
  the matching domain `README.md` and relevant topics directly. Adapt paths
  if the store lives elsewhere. The files are identical in both modes.
- Compare the project's actual versions with the note's `Applies to` line. If
  the project is materially newer (a new major version or several minor
  releases), check the current official docs and refresh stale notes before
  relying on them.
- With the plugin installed, learning requests go through its `learn` skill;
  without the plugin, follow this file manually. Other new knowledge is only
  added on explicit request; version refreshes and directly verified factual
  corrections are the exceptions.
- Store only reusable, project-agnostic knowledge. Never store secrets,
  credentials, or confidential project internals; this repository is public.

## How it is wired into DSH

- The optional [dsh-knowledge bundle](https://github.com/Saplyn/dsh-knowledge-plugin) adds assisted routing and a read-only
  Knowledge browser. Its default store is `~/.dshlyn/knowledge`. With the standalone
  `~/.dsh/AGENTS.md` → `~/.dshlyn/knowledge/AGENTS.md` symlink present, that file
  remains the router. To switch or roll back, see [Install](README.md#install).
- The optional bundle also supplies the `learn` skill, user-invocable as
  `/learn <topic>`. It is a bundled skill, so a project, custom, or user skill
  named `learn` overrides it. This store no longer carries its own skill copy;
  see [Install](README.md#install) for migration.

`AGENT_README.md` (this file), the human `README.md`, and `INDEX.md` are
reference material; they are not loaded into sessions automatically. The
router points agents here for layout and maintenance conventions. If you are
not running on DSH, read `AGENTS.md` and the domain notes directly and adapt
the `~/.dsh...` paths to your runtime.

## Layout

```text
~/.dshlyn/knowledge/
├── README.md              # human guide
├── AGENT_README.md        # this file
├── AGENTS.md              # standalone router for external wiring
├── INDEX.md               # domain → location map
└── knowledge/
    └── <domain>/
        ├── README.md      # scope, topic index, related links
        └── <topic>.md     # focused, curated notes
```

## Note conventions

- One directory per domain, named after the language, library, or tool in
  lowercase kebab-case (`rust`, `surrealdb`, `nuxt-ui`).
- Every domain has a `README.md` listing what it covers and each topic file.
- Topic files are focused and named in kebab-case.
- Notes are in English. Prefer concise, actionable conclusions over raw
  excerpts; cite where things came from.
- Start each topic file with a `# Title`, then a header like:

  ```markdown
  > Last verified: 2026-12-17 · Applies to: Rust 1.100+ · Status: verified
  > Sources: [The Rust Book](https://doc.rust-lang.org/book/), [std docs](https://doc.rust-lang.org/std/)
  ```

  `Status` is `verified` (checked against primary sources) or
  `needs-recheck` (unverified, inferred, or version-sensitive). Use inline
  citations when a claim is non-obvious or contested.
- Update `Last verified` when you re-verify a note.
- Use relative links inside the store; use full URLs for external sources.
- Notes are guidance, not authority over current code, current official
  documentation, or the user's instructions.
- Never store secrets, credentials, tokens, or confidential project internals.

## Maintenance

- `INDEX.md` is the entry point sessions use. Add one row per domain and keep
  the `Covers` column rich enough to recognize relevant tasks.
- New or moved topic files must be reflected in the domain README.
- In plugin mode, use `knowledge_update` for **all** topic and index writes.
  Preview a complete note with its `revision` (or `new`), `summary`, optional
  whole-domain `covers`, and `resources` for user-provided links. Review the
  returned root and paths. Save with only `id`, the returned `preview` and
  `dryRun: false`. Finish one topic before starting the next. Re-read and
  reconcile on conflicts. Check `knowledge_status` and verify the saved topic.
  Never bypass a missing write tool, a read-only setting, or a failed check.
  Only use direct edits in standalone mode without the plugin. See the
  plugin's [learn skill](https://github.com/Saplyn/dsh-knowledge-plugin/blob/main/skills/learn/SKILL.md)
  for the full procedure.
- Learning is explicit, except for version-drift refreshes and directly
  verified factual corrections (see `AGENTS.md`). Use the `learn` skill for
  study requests.
- Before relying on a note whose library or tool version is materially newer
  in the current project, check the current official docs, refresh the stale
  note, and report the refresh.
- Skills belong to the plugin, not this store; add or promote them only when
  the user asks.
- Publication is an agent workflow, **not** a plugin function. Verify the
  active root, Git top-level and remote before publishing. For this store,
  review the diff, stage only your intended updates, commit once per learning
  session and push to `origin` unless the user says otherwise. Never include
  another session's changes. If a push fails, report it and leave the local
  commit for a retry.
- Commit messages follow [Conventional Commits 1.0.0](knowledge/git/conventional-commits.md):
  use `docs(<domain>)` for knowledge notes, `fix(<domain>)` for verified
  factual corrections, `docs(workflow)` for agent-instruction updates, and
  `chore(store)` for maintenance.

## Remote and sync

- Notes remote: `https://github.com/Saplyn/dsh-knowledge-notes.git` (public).
- Pull or rebase before a new learning session if the remote may have changed.
- Do not rewrite pushed history unless the user explicitly requests a history
  rewrite. If the remote moved, reconcile before pushing. When asked to
  rewrite, verify the remote and use `--force-with-lease`.
- Treat every commit and push as publication: do not add secrets or
  confidential project information.

## For other agents

- If your host can load global instruction files, point it at `AGENTS.md` or
  copy its rules. The `learn` skill is DSH-specific; other agents can follow
  the plugin's
  [SKILL.md](https://github.com/Saplyn/dsh-knowledge-plugin/blob/main/skills/learn/SKILL.md)
  manually if they have equivalent tools.
- The knowledge files are plain Markdown. Read `INDEX.md` first, then the
  relevant domain README and topic notes.
- The write rules still apply: learn/refresh only under the user's rules, do
  not store secrets, and keep project-specific facts out of this store.

## History

The repository is the audit trail: `git log` shows what was learned and when.

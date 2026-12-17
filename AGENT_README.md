# Agent README — dsh-global-context

If you are a human, start with [README.md](README.md). This file is for DSH
and other AI agents using this store.

`~/.dshlyn` (the GitHub repository is `dsh-global-context`) is a user-global,
project-agnostic store of durable knowledge for DeepSeek Harness sessions:
languages, libraries, frameworks, tools, and engineering practices learned
across projects.

## Follow the router

- `~/.dshlyn/AGENTS.md` is the always-loaded router. Follow it before
  substantive work on a covered technology.
- Read `~/.dshlyn/INDEX.md`, then the matching domain `README.md` and the
  relevant topic notes before acting.
- Compare the project's actual versions with the note's `Applies to` line. If
  the project is materially newer (a new major version or several minor
  releases), check the current official docs and refresh stale notes before
  relying on them.
- Learning requests go through the `learn` skill. Other new knowledge is only
  added on explicit request; version refreshes and directly verified factual
  corrections are the exceptions.
- Store only reusable, project-agnostic knowledge. Never store secrets,
  credentials, or confidential project internals; this repository is public.

## How it is wired into DSH

- `~/.dsh/AGENTS.md` → `~/.dshlyn/AGENTS.md`: the router loaded into every
  session. It says when to consult this store and when writing is allowed.
- `~/.dsh/skills` → `~/.dshlyn/skills`: DSH's global skill root. Skills here
  are advertised to every session; `learn` is the entry point for study
  requests and is user-invocable as `/learn <topic>`.

`AGENT_README.md` (this file), the human `README.md`, and `INDEX.md` are
reference material; they are not loaded into sessions automatically. The
router points agents here for layout and maintenance conventions. If you are
not running on DSH, read `AGENTS.md` and the domain notes directly and adapt
the `~/.dsh...` paths to your runtime.

## Layout

```text
~/.dshlyn/
├── README.md              # human guide
├── AGENT_README.md        # this file
├── AGENTS.md              # always-loaded router
├── INDEX.md               # domain → location map
├── knowledge/
│   └── <domain>/
│       ├── README.md      # scope, topic index, related links
│       └── <topic>.md     # focused, curated notes
└── skills/
    ├── learn/SKILL.md     # research → notes → index → commit → push
    └── <procedure>/SKILL.md   # promoted procedural skills (on request)
```

## Note conventions

- One directory per domain, named after the language, library, or tool in
  lowercase kebab-case (`rust`, `surrealdb`, `nuxt-ui`).
- Every domain has a `README.md` listing what it covers and each topic file.
- Topic files are focused and named in kebab-case.
- Notes are in English. Prefer concise, actionable conclusions over raw
  excerpts; cite where things came from.
- Start each topic file with a header like:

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
- Learning is explicit, except for version-drift refreshes and directly
  verified factual corrections (see `AGENTS.md`). Use the `learn` skill for
  study requests.
- Before relying on a note whose library or tool version is materially newer
  in the current project, check the current official docs, refresh the stale
  note, and report the refresh.
- Skills are advertised to every session. Add or promote them only when the
  user asks.
- After any store update, commit and push it to `origin`. Make one commit per
  learning session. If a push fails, report it and leave the local commit for a
  retry.
- Commit messages follow [Conventional Commits 1.0.0](knowledge/git/conventional-commits.md):
  use `docs(<domain>)` for knowledge notes, `fix(<domain>)` for verified
  factual corrections, `docs(workflow)` for agent-instruction updates, and
  `chore(store)` for maintenance.

## Remote and sync

- Remote: `https://github.com/Saplyn/dsh-global-context.git` (public).
- Pull or rebase before a new learning session if the remote may have changed.
- Do not rewrite pushed history unless the user explicitly requests a history
  rewrite. If the remote moved, reconcile before pushing. When asked to
  rewrite, verify the remote and use `--force-with-lease`.
- Treat every commit and push as publication: do not add secrets or
  confidential project information.

## For other agents

- If your host can load global instruction files, point it at `AGENTS.md` or
  copy its rules. The `learn` skill is DSH-specific; other agents can follow
  [skills/learn/SKILL.md](skills/learn/SKILL.md) manually if they have
  equivalent tools.
- The knowledge files are plain Markdown. Read `INDEX.md` first, then the
  relevant domain README and topic notes.
- The write rules still apply: learn/refresh only under the user's rules, do
  not store secrets, and keep project-specific facts out of this store.

## History

The repository is the audit trail: `git log` shows what was learned and when.

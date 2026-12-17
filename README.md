# dshlyn — global DSH knowledge store

`~/.dshlyn` is a user-global, project-agnostic store of durable knowledge for
DeepSeek Harness sessions: languages, libraries, frameworks, tools, and
engineering practices learned across projects.

## How it is wired into DSH

- `~/.dsh/AGENTS.md` → `~/.dshlyn/AGENTS.md`: the router loaded into every
  session. It says when to consult this store and when writing is allowed.
- `~/.dsh/skills` → `~/.dshlyn/skills`: DSH's global skill root. Skills here
  are advertised to every session; `learn` is the entry point for study
  requests and is user-invocable as `/learn <topic>`.

`README.md` and `INDEX.md` are reference material; they are not loaded into
sessions automatically.

## Layout

```text
~/.dshlyn/
├── AGENTS.md              # always-loaded router
├── README.md              # this file
├── INDEX.md               # domain → location map; read by sessions
├── knowledge/
│   └── <domain>/
│       ├── README.md      # scope, topic index, related links
│       └── <topic>.md     # focused, curated notes
└── skills/
    ├── learn/SKILL.md     # research → notes → index → commit workflow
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
  > Last verified: 2026-12-17 · Applies to: Rust 1.85+ · Status: verified
  > Sources: [The Rust Book](https://doc.rust-lang.org/book/), [std docs](https://doc.rust-lang.org/std/)
  ```

  `Status` is `verified` (checked against primary sources) or
  `needs-recheck` (unverified, inferred, or version-sensitive). Use inline
  citations when a claim is non-obvious or contested.
- Update `Last verified` when you re-verify a note.
- Use relative links inside the store; use full URLs for external sources.
- Notes are guidance, not authority over current code or official docs.
- Never store secrets, credentials, tokens, or confidential project internals.

## Maintenance

- `INDEX.md` is the entry point sessions use. Add one row per domain and keep
  the `Covers` column rich enough to recognize relevant tasks.
- New or moved topic files must be reflected in the domain README.
- Learning is explicit, except for version-drift refreshes and directly
  verified factual corrections (see `AGENTS.md`). Use the `learn` skill for
  study requests.
- Before relying on a note whose library or tool version is materially newer
  in the current project (a new major or several minor releases), check the
  current official docs, refresh the stale note, and report the refresh.
- Skills are advertised to every session. Add or promote them only when the
  user asks.
- Each learning session should commit its changes. The repository is local
  for now; a remote will be added later.

## History

The repository is the audit trail: `git log` shows what was learned and when.

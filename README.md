# dsh-global-context

A persistent, user-global knowledge base for DeepSeek Harness (DSH).

DSH sessions constantly learn from official documentation. This repository keeps
that reusable knowledge in one place, so future sessions can apply what earlier
sessions studied instead of starting from zero. It is plain Markdown plus one
small DSH skill; Git is the history. The local checkout is normally
`~/.dshlyn` (the directory name predates the repository name).

**This file is for humans.** If you are an AI agent, read
[AGENT_README.md](AGENT_README.md) instead.

## What it does

- Stores project-agnostic notes about languages, libraries, tools, and
  engineering practices. The current domains are Rust, Tauri, SQL/SQLite, web
  development, and Git conventions.
- Gives agents a choice of two ways to find notes: the optional `dsh-knowledge`
  plugin or the standalone [router](AGENTS.md). Both keep the Markdown files
  as the source of truth.
- Provides a `/learn` skill. Ask the agent to learn something and it researches
  official sources, writes focused notes, updates the indexes, commits, and
  pushes.
- Refreshes stale notes when a project uses a materially newer version of a
  covered library or tool, before the agent relies on the old notes.
- Keeps this knowledge separate from project-specific memory. Project
  architecture, internal APIs, and deployment details belong in that project's
  own notes, not here.

## Install

Clone the store with Git. If you plan to publish your own edits, clone your
fork instead. The examples use a shell with symlink support (Linux, macOS,
or WSL); an agent with direct file access can also read the notes as-is.

```bash
git clone https://github.com/Saplyn/dsh-global-context.git ~/.dshlyn
```

If `~/.dshlyn` is already a checkout, use `git pull --ff-only` there instead.
For `/learn`, link the skills directory **once**, with either setup below:

```bash
mkdir -p ~/.dsh
ln -s ~/.dshlyn/skills ~/.dsh/skills
```

Check existing paths first. If you already have a skills directory, link only
`skills/learn` into it. Don't replace existing skills or global instructions.

### Option A: DSH with the dsh-knowledge plugin

In DSH Web, open **Plugins → Add plugin** and select a local checkout of the
separate `dsh-knowledge` bundle. It reads `~/.dshlyn` by default. Open
**Knowledge** in the sidebar to search notes, browse by domain, inspect sources
and see validation issues. The panel is read-only; agent tools can also
validate and save notes. The plugin never runs Git or publishes anything.

Ask the agent to run `knowledge_status` and read a known topic. Once verified,
if `~/.dsh/AGENTS.md` is a symlink to this store's `AGENTS.md`, move just that
link aside as a backup. The plugin then supplies routing guidance in sessions
with its tools. Keep the skills link. Start a fresh session to check the switch.

### Option B: DSH without the plugin

If the path is free, link the standalone router (or merge its instructions
into your existing global instructions):

```bash
ln -s ~/.dshlyn/AGENTS.md ~/.dsh/AGENTS.md
```

Start a new session. The router points agents to [INDEX.md](INDEX.md), then
the relevant domain and topic files. To roll back from the plugin, restore
the original router link or use the command above, then disable the plugin.
No conversion, database, or plugin-specific export is required.

## Use

Ask the agent to learn something, with natural language or the skill:

```text
/learn Rust patterns
```

```text
learn the current Vue Router API
```

The agent will research current official documentation, write or update notes
under `knowledge/<domain>/`, update the indexes, and commit the result. You can
also ask the agent to update a specific note or to re-check a version.

You do not need a special command to recall knowledge. For substantive work on
a covered technology, the global router makes the agent read the relevant
domain notes before planning or editing code.

You can edit the Markdown files directly; they are ordinary notes. If you
change files by hand, commit and push them like any other change.

## How updates work

- Explicit learning requests are written through the `learn` skill.
- If a project uses a major version or several minor releases newer than a
  note's documented version, the agent checks current official docs and
  refreshes the stale note before relying on it.
- A directly verified factual error in a note may be corrected immediately.
- The agent following this store's `/learn` workflow reviews, commits and
  pushes its intended changes separately from the plugin. If a push fails,
  the commit remains local for a retry.
- Commit messages follow Conventional Commits 1.0.0 (documented in the
  [Git notes](knowledge/git/README.md)). History rewrites and force-pushes
  happen only when you explicitly request them.
- The repository is public. Do not ask this store to learn secrets, credentials,
  or confidential project internals.

## Repository layout

```text
~/.dshlyn/
├── README.md              # this human guide
├── AGENT_README.md        # agent-facing conventions and maintenance
├── AGENTS.md              # standalone router for external wiring
├── INDEX.md               # domain → location map
├── knowledge/
│   └── <domain>/
│       ├── README.md      # scope and topic index
│       └── <topic>.md     # focused, curated notes
└── skills/
    ├── learn/SKILL.md     # research → notes → index → commit → push
    └── <procedure>/SKILL.md   # promoted procedural skills, on request
```

The current domain notes are:

| Domain | Notes |
|---|---|
| Tauri | [Tauri README](knowledge/tauri/README.md) — Rust and webviews, frontend integration, IPC, permissions, distribution |
| Rust | [Rust README](knowledge/rust/README.md) — language, ownership, errors, patterns, async, Cargo, unsafe, edition 2024, resources |
| SQL / SQLite | [SQL README](knowledge/sql/README.md) — SQL fundamentals, design/indexing, SQLite, extensions (FTS5, R*Tree, Vec1), Rust/Python/JS/Go bindings |
| Git | [Git README](knowledge/git/README.md) — Conventional Commits, commit types and scopes, breaking changes, footers, SemVer mapping |
| Web development | [Web README](knowledge/web/README.md) — Vue/Nuxt, runtimes and packages, Vite, TypeScript, testing, Tailwind, Nuxt UI, browser automation, visuals |

## Using it with another agent

The knowledge is plain Markdown, so other agents can read it directly. Point
your agent's global instruction loader at `AGENTS.md` (or copy its rules), and
give it access to `INDEX.md` and `knowledge/`. The `learn` workflow is written
as a DSH skill; other agents can still follow
[skills/learn/SKILL.md](skills/learn/SKILL.md) manually if they have equivalent
tools.

## Using it as your own

This is a personal knowledge base, but the structure is portable. Fork the
repository, change the remote, and let your own DSH sessions grow it. The
content is ordinary Markdown, so you can remove domains, add your own, or edit
the router. Keep the local checkout at `~/.dshlyn` unless you also update the
paths in `AGENTS.md`, `AGENT_README.md`, and the skills.

Agent-facing conventions and maintenance rules are in
[AGENT_README.md](AGENT_README.md).

# Conventional Commits

> Last verified: 2026-12-17 · Applies to: Conventional Commits 1.0.0 · Status: verified
> Sources: [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/), [specification source](https://github.com/conventional-commits/conventionalcommits.org), [Semantic Versioning](https://semver.org/), [git interpret-trailers](https://git-scm.com/docs/git-interpret-trailers)

Conventional Commits is a lightweight convention for commit messages. It adds
machine-readable meaning (type, scope, breaking changes) on top of ordinary
commit messages and is designed to work with Semantic Versioning. It is a
team/tooling convention, not a Git feature.

## Format

```text
<type>[(scope)][!]: <description>

[optional body]

[optional footer(s)]
```

- `type` is required: a noun such as `feat`, `fix`, or `docs`.
- `scope` is optional: a noun in parentheses describing the affected section,
  for example `fix(parser): ...`.
- `!` is optional and goes immediately before the colon. It marks a breaking
  change.
- `description` is required and immediately follows the colon and space. It is
  a short summary of the change.
- `body` is optional and free-form. It starts one blank line after the
  description and may have multiple paragraphs.
- `footer(s)` are optional. They start one blank line after the body (or after
  the description if there is no body). A footer is a token, then either
  `:<space>` or `<space>#`, then a value.
- Footer tokens use `-` instead of whitespace (`Acked-by`). `BREAKING CHANGE`
  is the special two-word token; `BREAKING-CHANGE` is a synonym.
- Parsing is case-insensitive except for footer `BREAKING CHANGE`, which must be
  uppercase. Pick one casing style and be consistent.

## Types and SemVer

The specification explicitly defines two types:

| Type | Meaning | SemVer effect |
|---|---|---|
| `feat` | Adds a new feature | MINOR |
| `fix` | Fixes a bug | PATCH |
| Any type with `!` or `BREAKING CHANGE:` | Breaking change | MAJOR |

- Other types are allowed and have no implicit SemVer effect. The
  `@commitlint/config-conventional` convention (Angular-derived) commonly
  recommends `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`,
  `chore`, and `revert`.
- A breaking change can be any type. Use `!` in the prefix or a
  `BREAKING CHANGE:` footer (or both). If `!` carries the explanation, the
  footer may be omitted.
- Scope naming is a team choice. Choose a small, stable vocabulary
  (`api`, `parser`, `rust`, `web`) rather than one-off scopes.

## Examples

```text
docs: correct spelling of CHANGELOG
```

```text
feat(lang): add Polish language
```

```text
fix: prevent racing of requests

Introduce a request id and reference the latest request. Ignore
responses from older requests.

Reviewed-by: Z
Refs: #123
```

```text
feat(api)!: send an id with every response

BREAKING CHANGE: clients must now handle the `id` field.
```

## Why use it

- Generate changelogs from commit history.
- Determine semantic-version bumps from commit types.
- Communicate the nature of changes to teammates and users.
- Trigger build and publish workflows.
- Make history and contributions easier to scan.

## Practical rules and FAQ

- If a commit fits multiple types, split it into focused commits. For example,
  a bug fix and a refactor should not be hidden inside a `feat` commit.
- If you use the wrong type, fix it before merging/releasing where practical;
  after release, cleanup depends on the project/tooling. A non-conforming
  commit is not fatal, but tools based on the convention may ignore it.
- A squash-merge workflow can let maintainers rewrite the final commit message;
  not every contributor has to hand-craft Conventional Commits if the maintainer
  owns the merge message.
- Revert behavior is not explicitly defined by the specification. A common
  recommendation is a `revert` type with a footer referencing the reverted
  commit SHAs:

  ```text
  revert: undo the experimental cache change

  Refs: 676104e, a215868
  ```

- During initial development, behave as if the project is already released:
  consumers and future tooling benefit from clear history from the start.
- The description is a short summary; imperative mood is common but not
  mandated by the specification. Pick a team style and keep it consistent.
- Tools such as commitlint, conventional-changelog, and release automation
  parse this format. Use enforcement in CI or git hooks if consistency matters.

## Use in this store

This repository uses Conventional Commits for its own history:

- `docs(<domain>): add ...` or `docs(<domain>): refresh ...` for knowledge
  notes.
- `fix(<domain>): ...` for corrections verified against current sources.
- `docs(workflow): ...` for changes to agent instructions, the router, or the
  learn skill.
- `chore(store): ...` for maintenance that does not change knowledge content.
- Use `!` or a `BREAKING CHANGE:` footer for a breaking change to store layout,
  conventions, or integrations.

Do not use ad-hoc prefixes such as `learn:` or `update:`: they do not identify
a Conventional Commits type and are not recognized by its tooling.

Rewriting already-pushed history is an explicit destructive action. Only do it
when the user asks, verify the remote first, and prefer
`git push --force-with-lease` over an unconditional force push.

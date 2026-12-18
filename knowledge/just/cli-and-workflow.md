# Just CLI, listing, and workflow

> Last verified: 2026-12-18 · Applies to: just 1.59.0 · Status: verified
> Sources: [Just Programmer's Manual](https://just.systems/man/en/), [casey/just README](https://github.com/casey/just), [just releases](https://github.com/casey/just/releases)

Language and configuration details live in [justfile syntax](justfile-syntax.md) and [configuration](configuration.md); practical pitfalls are in [patterns and gotchas](patterns-and-gotchas.md).

## Invocation

- Usage is `just [OPTIONS] [ARGUMENTS]...`. Run multiple recipes in order: `just build test`; dependencies run before their dependents.
- With no arguments, `just` runs the default recipe (or lists recipes when `set default-list` is enabled).
- Variable overrides go before recipe names: `just mode=release test` or `just --set mode release test`.
- `just sub/recipe` or `just dir/` searches for a justfile starting in that directory.
- `just --justfile PATH` / `-f` chooses the file (`-f -` reads stdin). `-d DIR` / `--working-directory DIR` sets just's working directory, which is used for discovery and as the default recipe directory; `invocation_directory()` still reports the process's original directory.
- `just --init` creates a justfile in the project root. `just --edit` / `-e` opens it in `$VISUAL` or `$EDITOR` (fallback `vim`).
- `just --command CMD...` / `-c` runs an arbitrary command with the working directory, dotenv, variable overrides, and exports applied.
- `just -g` / `--global-justfile` uses a personal global justfile (search order below).
- `set fallback` makes a missing recipe fall back to justfiles in parent directories; `--ceiling DIR` caps the upward search.
- `--justfile-name NAME` searches for a custom filename; repeatable and comma-separated.

## Listing and inspecting

| Command | Use |
|---|---|
| `just --list` / `-l` | List available recipes; `just --list MODULE` or `module::sub` lists a submodule |
| `just --summary` | Print recipe names on one line; `--unsorted` keeps source order |
| `just --groups` | List recipe groups |
| `just --show RECIPE` / `-s` | Print a recipe definition |
| `just --usage [RECIPE]` | Print generated usage for a recipe or module |
| `just --evaluate [NAME]` | Evaluate and print all variables or one value; `--evaluate-format shell` prints shell assignments |
| `just --variables` | List variable names |
| `just --dump` / `--json` | Print the justfile (JSON via `--dump-format json` or `--json`) |
| `just --fmt` | Format the justfile in place; `just --fmt --check` exits 1 with a diff when formatting differs |
| `just --man` | Print the man page |
| `just --completions SHELL` | Print a completion script for bash, zsh, fish, elvish, nushell, or powershell |

- `--list` is alphabetical by default; use `--unsorted` for source order. `--list-heading`, `--list-prefix`, `--no-aliases`, `--alias-style`, `--group`, and `--list-submodules` customize output.
- Documentation comments immediately above a recipe appear in `--list`; `[doc('...')]` overrides them and `[doc]` suppresses a comment. `[group('name')]` groups recipes or modules.
- Private recipes and aliases start with `_` or carry `[private]`; they are omitted from `--list` and `--summary`. Define aliases with `alias b := build`.
- Inspect without running: `--show RECIPE`, `--evaluate NAME`, `--usage RECIPE`, and `--dump` (or `--json`) for the parsed structure. `--usage` also prints `[arg(..., help='...')]` text.

## Execution control

- `--dry-run` / `-n` prints commands without executing them; `--quiet` / `-q` suppresses output; `-v` increases verbosity.
- `--one` rejects more than one parsed command-line recipe invocation. It does not prevent a recipe's parameters from consuming following tokens: `just build serve` can still invoke `build` with argument `serve`.
- `--no-deps` skips recipe dependencies; `--no-cache` bypasses the unstable recipe cache; `--clean` clears cached recipe entries.
- `[confirm]` or `[confirm('prompt')]` requires confirmation before a recipe runs; `--yes` auto-confirms.
- `--jobs N` limits parallel dependencies; `--timestamp` / `--timestamp-format` add command timestamps; `--time` prints recipe execution time; `--explain` prints a recipe's doc comment before running it.
- `--color` and `--highlight` control output styling; `--command-color` colors echoed recipe lines.
- `--choose` selects recipes through a chooser that reads recipe names on stdin and writes selected names to stdout. The default chooser is `fzf`; override with `--chooser` or `JUST_CHOOSER`. Recipes that require arguments, private recipes, and aliases are not offered.
- `--unstable` enables unstable language features, equivalent to `JUST_UNSTABLE=1`.

## Options via environment variables

Many CLI options have `JUST_*` environment equivalents, listed in `just --help` (for example `JUST_UNSTABLE`, `JUST_CHOOSER`, `JUST_WORKING_DIRECTORY`, `JUST_JUSTFILE`, `JUST_DRY_RUN`, `JUST_TIMESTAMP`, `JUST_JOBS`, `JUST_YES`, `JUST_COLOR`). Options set through environment variables are inherited by recursive `just` invocations; command-line options are not. `--shell` / `--shell-arg` override any shell settings in the justfile.

## Global justfile, completions, and integrations

- `just -g` searches, in order: `$XDG_CONFIG_HOME/just/justfile`, `$HOME/.config/just/justfile`, `$HOME/justfile`, `$HOME/.justfile`.
- For always-available personal commands, a forwarding shell alias keeps the invocation directory: `alias .j='just --justfile ~/.user.justfile --working-directory .'`. Alternatively generate one alias per recipe from `just --summary`.
- Install completion scripts with `just --completions SHELL`; release archives also include them. Common locations: `~/.local/share/bash-completion/completions/just`, `~/.config/fish/completions/just.fish`, and the zsh completion directory.
- A quick chooser default:

```just
default:
  @just --choose
```

- To rerun a recipe when files change, wrap it: `watchexec just foo`. `just` is not a file watcher.
- `just --justfile README.md` extracts unindented `just` fenced code blocks from Markdown (1.53.0).

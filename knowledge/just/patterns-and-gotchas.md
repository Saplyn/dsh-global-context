# Just patterns, pitfalls, and make migration

> Last verified: 2026-12-18 · Applies to: just 1.59.0 · Status: verified
> Sources: [Just Programmer's Manual](https://just.systems/man/en/), [casey/just README](https://github.com/casey/just), [just releases](https://github.com/casey/just/releases)

Language and CLI details live in [justfile syntax](justfile-syntax.md), [CLI and workflow](cli-and-workflow.md), and [configuration](configuration.md).

## Execution-model pitfalls

- Each non-shebang line runs in a fresh shell. `cd`, `export`, and shell variables set on one line do not affect the next. Combine work on one line (`cd dir && cmd`) or use a shebang/script recipe for state.
- The default shell is `sh -cu`; `-u` makes references to unset variables fail. Do not rely on `$missing` expanding to empty; use `${missing:-}` or choose `set shell := ["sh", "-c"]` deliberately.
- Shell recipe parameters are not shell variables unless exported. Reference them as `{{param}}`, `$param` (with `$param` parameter syntax or `set export`), or positional `$1`.
- For bash scripts, use a shebang with `set -euxo pipefail`. For Python/Node/other interpreters, prefer `[script]` over writing a shebang by hand.
- A recipe stops at the first failing line. Use `-` for a line whose failure is tolerable, and `set guards` plus `?` when a recipe should stop on exit code 1 without failing other recipes.

## Quoting and argument handling

- `{{arg}}` is raw text substituted before shell parsing. Quote it, use `quote()`, or pass arguments positionally:
  - `rm '{{path}}'` breaks if the path contains a single quote.
  - `rm {{quote(path)}}` shell-quotes arbitrary values.
  - `set positional-arguments` lets recipes use `"$1"` / `"$@"`; this is the most robust approach for forwarding argv.
- Example of safe variadic forwarding:

```just
[positional-arguments]
lint *FILES:
  eslint "$@"
```

- Regular string literals do not interpolate `{{...}}`; use `f'Hello {{name}}'` (1.44) or concatenate expressions.
- Complex strings: prefer `printf %s "$VAR"` over `echo` to avoid escape processing. Exporting a triple-quoted string and referencing `"$FOO"` preserves text verbatim.
- A recipe with parameters consumes following command-line tokens as arguments. `just build serve` runs `build` with `serve` as its first argument when `build` takes a parameter; use `just build debug serve` to pass the argument and then invoke `serve`, and use `--one` to reject genuinely multiple recipe invocations. `--one` does not undo argument consumption.

## Dependencies and composition

- Dependencies dedupe by recipe and arguments within one invocation. Different arguments run as separate invocations.
- Prior dependencies run before the recipe body; `&&` dependencies run after it. `[parallel]` runs a recipe's dependencies in parallel; limit with `--jobs N`.
- There is no way to run a dependency in the middle of another recipe. Calling `just other` there starts a fresh invocation: variables are re-evaluated, dependencies may rerun, and CLI overrides do not propagate. Factor shared steps into dependencies or a script when this matters.
- All recipes are phony; there is no file-existence or timestamp-based skipping. Use the unstable `[cache]` attribute for input/output caching, or wrap just with `watchexec just foo` for reruns on change.

## Working-directory pitfalls

- Recipes run in the justfile's directory, not where the user typed `just`. Relative paths therefore resolve against the project justfile, which is usually desirable but surprises in git/file commands.
- Use `[no-cd]` for recipes that should operate relative to the invocation directory. Use `invocation_directory()` / `invocation_directory_native()` to compute the original path explicitly.
- Overriding the recipe working directory does not change dotenv search or the working directory of backticks and `shell()`.
- Changing directory inside a shell recipe line does not persist; use `cd dir && command` or a script recipe.

## Reuse across projects

- Use `mod` for isolation (separate settings, variables, and recipes, invoked as `just module recipe` or `module::recipe`); use `import` to merge definitions into the current module.
- For shared remote recipe files, use optional `import?` (or `mod?`) plus a `fetch` recipe that downloads the file with curl or another tool.
- `just -g` or a forwarding alias gives access to a personal justfile from any directory. `set fallback` lets missing recipes fall back to parent justfiles.
- A justfile can be executable as a script with `#!/usr/bin/env -S just --justfile` on systems that support `-S` shebangs; on other Unix systems use `#!/usr/bin/env just --justfile`.
- Declare `set minimum-version := "x.y.z"` to fail early on older just binaries when a project relies on newer features (1.55+).

## Platform notes

- Use `[unix]`, `[linux]`, `[macos]`, `[windows]`, and other platform attributes on recipes and settings rather than runtime conditionals; since 1.56 they work on any top-level item.
- `just` defaults to `sh` even on Windows. Set `[windows]` `set shell` explicitly, for example `["powershell.exe", "-NoLogo", "-Command"]` or `["cmd", "/c"]`.
- Windows path functions return `\`-separated paths except `invocation_directory()`; quote them in non-PowerShell shells. `[script]` avoids the `cygpath` dependency that shebang recipes have on Windows.
- PowerShell does not handle positional arguments like POSIX shells. With PowerShell 7.4+, use `-CommandWithArgs`; otherwise avoid `positional-arguments` in PowerShell recipes.

## Tooling and CI patterns

```just
export PATH := "./node_modules/.bin:" + env('PATH')

# format-check recipes in CI
ci:
  just --fmt --check
  just test
```

- Exporting `./node_modules/.bin` on `PATH` gives recipes npm-script-like access to local binaries.
- `just --fmt --check` is suitable for CI. `just --fmt` rewrites the justfile with canonical spacing/indentation.
- `just --choose` with fzf gives an interactive recipe picker; `just --completions SHELL` installs completions.
- `--dry-run` previews commands; `--quiet` and line-level `@` suppress echoing; `just --command CMD...` runs a one-off command with the recipe working directory, dotenv, overrides, and exports applied.
- `--usage` plus `[arg(..., help='...')]` produces recipe usage text for scripts and documentation.

## Coming from make

- Every recipe is effectively phony: no `.PHONY` declarations, and no skipping because a file with the recipe's name exists (`make test` refusing to run when a file named `test` exists is the classic example).
- Dependencies express ordering and reuse, not file build graphs or modification times. For build systems that track files, use the language's build tool; use `just` to run the project's commands.
- Assignment is `:=` (no make-style `=` versus `:=` distinction), and variable overrides are passed on the command line. Shell recipes use normal `$NAME` environment syntax rather than make's `$$` escaping.
- `just` is for miscellaneous project commands (test, lint, deploy, packaging), independent of language or build system; it is not a Cargo build script replacement.
- `.PHONY`-free recipes, simple quoting, and built-in functions for paths/strings remove many makefile quirks, but keep in mind the fresh-shell-per-line and argument-splitting behavior described above.

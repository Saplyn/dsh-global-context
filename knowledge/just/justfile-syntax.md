# Justfile syntax and execution model

> Last verified: 2026-12-18 · Applies to: just 1.59.0 · Status: verified
> Sources: [Just Programmer's Manual](https://just.systems/man/en/), [casey/just README](https://github.com/casey/just), [just releases](https://github.com/casey/just/releases)

`just` is a command runner, not a build system: every recipe is effectively phony and there is no file-timestamp dependency tracking. The manual tracks the latest release; the README on GitHub `master` may describe unreleased features.

See [CLI and workflow](cli-and-workflow.md) for commands and flags, [configuration](configuration.md) for settings, attributes, modules, and functions, and [patterns and gotchas](patterns-and-gotchas.md) for practical pitfalls.

## File discovery and defaults

- `just` searches the current directory and its ancestors for `justfile` (case-insensitive names such as `Justfile` work) or `.justfile`.
- A first argument containing `/` selects a subdirectory to search, e.g. `just tools/build` runs `build` in the justfile found from `tools/`.
- With no recipe, `just` runs the recipe with `[default]`, otherwise the first recipe. `set default-list := true` lists recipes instead.
- `--justfile` / `-f`, `--working-directory` / `-d`, and `-g` / `--global-justfile` change discovery and the working directory.

## Recipes and recipe bodies

```just
# build the app; this comment is the recipe doc shown by --list
build target="debug":
  @echo "building {{target}}"
  cargo build --profile {{target}}
```

- Syntax is `name [parameters]: [dependencies]`, followed by an indented body. Use spaces or tabs consistently within a recipe; do not mix.
- Commands are echoed to stderr before they run. `@line` suppresses echoing for that line; a leading `@` on the recipe name inverts per-line `@` behavior (useful for shebang recipes); `set quiet` makes all recipes quiet; `[no-quiet]` opts out.
- A failing command stops the recipe. Prefix a line with `-` to ignore its nonzero status. With `set guards`, a `?` prefix stops only the current recipe on exit code 1 while other recipes continue; exit 0 continues normally.
- Placeholders are `{{ expression }}`. Write `{{{{` for a literal `{{` inside a recipe body; an unmatched `}}` is ignored.

## Parameters

```just
serve port="8080" *flags:
  ./server --port {{port}} {{flags}}

publish target: (test target)
  ./publish {{target}}
```

- Parameters are positional and may have default expressions. Parenthesize a default containing `+`, `&&`, `||`, or `/`.
- The final parameter may be variadic: `+FILES` takes one or more values, `*FLAGS` takes zero or more. Both expand to space-separated text unless unstable list mode is enabled.
- `$param` exports the parameter as an environment variable; `set export` exports all recipe parameters and variables.
- `[arg('name', long)]`, `short`, `value`, `pattern`, `help`, `min`, and `max` turn parameters into options or flags and add validation. `long`/`short` without an argument derive from the parameter name. `min`/`max` require a variadic or `multiple` argument and list mode.
- Pass arguments to dependencies in parentheses: `test: (build "main")`, or forward a parameter: `push target: (build target)`.
- A recipe on the command line consumes following tokens as its parameters until they are satisfied; those tokens are not treated as further recipe names.

### Avoid shell splitting

`{{arg}}` is inserted into the command text before the shell parses it, so `just foo "two words"` with `touch {{arg}}` creates two files. Choose one:

- Add quotes in the recipe: `touch '{{arg}}'` (fragile if the value contains a single quote).
- Use the built-in shell quoting: `touch {{quote(arg)}}`.
- Enable `set positional-arguments` (or `[positional-arguments]`) and use `"$1"`, `"$@"`; for shell recipes `$0` is the recipe name. PowerShell behaves differently; pwsh 7.4+ needs `-CommandWithArgs`.
- Export the argument (`$arg`, or `set export`) and reference `"$arg"`; this is robust for arbitrary values.

## Dependencies

- Dependencies before the body run first. `&&` adds subsequent dependencies that run immediately after the body: `deploy: build && notify`.
- Within one invocation, a recipe with identical arguments runs once even if referenced repeatedly. Different arguments count as separate invocations.
- Use `foo::bar` to depend on a recipe in submodule `foo`.
- `[parallel]` runs a recipe's dependencies concurrently; `--jobs N` limits how many run at once.
- Calling `just other` inside a recipe starts a complete new invocation: variables are re-evaluated, dependencies may rerun, and CLI overrides are not propagated.

## Variables and expressions

```just
version := "1.2.3"
dist := justfile_directory() / "dist" / ("app-" + version)
export RUST_LOG := "info"
```

- Define module variables with `:=`. Override them from the CLI with `NAME=VALUE` before recipe names, or `just --set NAME VALUE`. Submodule variables use `foo::bar=VALUE`.
- `export NAME := ...` exports a variable; `unexport NAME` removes an inherited variable from recipes. Exported variables are not visible to backticks in the same module scope.
- Operators: `+` concatenation, `/` path join, comparisons `==`, `!=`, regex `=~`/`!~`, and `if cond { a } else { b }` (short-circuiting). The logical operators `&&` and `||` require unstable list mode.
- Strings: `'literal'`, `"escaped"`, and indented triple-quoted forms `'''...'''` / `"""..."""`. `x'...'` shell-expands at compile time (`~`, `$VAR`, `${VAR:-default}`); `f'hello {{name}}'` is a format string.
- Backticks evaluate a command with the configured shell; triple backticks are the indented form. Prefer `shell(command, args...)` when you need arguments, since it passes them positionally.
- `set lazy` skips unused variables; exported variables and `eager` assignments are always evaluated. `error(msg)` aborts; `assert(cond, msg)` validates.
- Built-in functions cover environment, paths, strings, OS/arch, user directories, hashing, UUID, datetime, semver, and styling; see [configuration](configuration.md) for common ones.

## Execution modes

### Shell recipes

Each body line runs in its own shell invocation. The default shell is `sh -cu`; override it with `set shell := ["bash", "-uc"]` or `--shell` / `--shell-arg`. Shell state and `cd` do not persist between lines. Multi-line shell constructs need one line, `\` continuations, or a script recipe.

### Shebang recipes

A body whose first line starts with `#!` is written to a temporary file and executed as a script, so one interpreter handles all lines and state persists:

```just
package:
  #!/usr/bin/env bash
  set -euxo pipefail
  cd dist
  tar czf ../app.tar.gz .
```

- Shebang recipes are quiet by default; prefix the recipe name with `@` to echo the body.
- The OS splits the shebang; use `#!/usr/bin/env -S bash -x` when passing interpreter arguments.
- On Windows, `just` splits the shebang itself and translates Unix-style interpreter paths with `cygpath`.

### Script recipes

`[script]` writes the body to a temporary file and runs it with `set script-interpreter` (default `['sh', '-eu']`); `[script(COMMAND)]` supplies an explicit interpreter. Examples: `[script('python3')]` or `[script('uv', 'run', '--script')]`. Script recipes avoid shebang and `cygpath` issues and are the preferred way to write recipes in another language. `set default-script := true` makes recipes scripts by default; `[shell]` opts one recipe back into shell mode.

### Working directory

Recipes start in the directory containing the justfile (a submodule's own source directory for module recipes). `[no-cd]` or `set no-cd` uses the invocation directory instead; `set working-directory := '...'` and `[working-directory('...')]` set another directory. These do not change dotenv lookup or the working directory of backticks and `shell()`. Use `invocation_directory()` versus `justfile_directory()` to compute either path.

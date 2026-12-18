# Just configuration, environment, and modules

> Last verified: 2026-12-18 · Applies to: just 1.59.0 · Status: verified
> Sources: [Just Programmer's Manual](https://just.systems/man/en/), [casey/just README](https://github.com/casey/just), [just releases](https://github.com/casey/just/releases)

See [justfile syntax](justfile-syntax.md) for the language and [CLI and workflow](cli-and-workflow.md) for invocation and inspection commands.

## Settings

`set NAME` is shorthand for `set NAME := true`. Each setting may appear at most once per module. Non-boolean settings accept expressions (since 1.46) but not backticks or function calls, directly or transitively.

| Setting | Default | Effect |
|---|---|---|
| `shell` | `sh -cu` | Command and args for shell recipes and backticks |
| `script-interpreter` | `['sh', '-eu']` | Command and args for `[script]` recipes |
| `default-script` | `false` | Make recipes script recipes by default (`[shell]` overrides) |
| `default-list` | `false` | List recipes instead of running the default when no recipe is given |
| `positional-arguments` | `false` | Pass recipe arguments as `$1`, `$2`, ... |
| `export` | `false` | Export all just variables and recipe parameters |
| `quiet` | `false` | Do not echo recipe lines (`[no-quiet]` overrides) |
| `working-directory` | - | Recipe working directory relative to the default |
| `no-cd` | `false` | Recipes use the invocation directory by default |
| `no-exit-message` | `false` | Suppress the failure message (`[exit-message]` overrides) |
| `ignore-comments` | `false` | Ignore shell recipe lines starting with `#`; does not apply to script recipes |
| `guards` | `false` | Enable the `?` line guard sigil |
| `lazy` | `false` | Skip evaluating unused variables |
| `allow-duplicate-recipes`, `allow-duplicate-variables` | `false` | Last definition wins instead of erroring |
| `fallback` | `false` | Search parent justfiles when the requested recipe is missing |
| `dotenv-load`, `dotenv-required`, `dotenv-override` | `false` | Dotenv loading behavior |
| `dotenv-filename`, `dotenv-path`, `dotenv-command` | - | Dotenv source selection |
| `unstable` | `false` | Enable unstable features |
| `lists` | `false` | Unstable list values; requires `set unstable` |
| `minimum-version` | - | Error if the running just is older than the given `MAJOR.MINOR.PATCH` |
| `indentation` | - | Indentation used by `--fmt` and `--dump` |
| `tempdir` | system temp | Directory for temporary script files |
| `windows-powershell`, `windows-shell` | - | Deprecated Windows shell controls; prefer `[windows]` on `set shell` |

## Shell configuration

- Precedence from highest to lowest: `--shell` / `--shell-arg` CLI options (passing either ignores justfile shell settings); `set windows-shell`; `set windows-powershell`; `set shell`. The default is `sh -cu`.
- `sh -cu` includes `-u`, so an unset shell variable aborts the line. Choose `set shell := ["sh", "-c"]` deliberately if recipes must tolerate unset variables.
- Use OS conditional attributes for cross-platform shells:

```just
[unix]
set shell := ["bash", "-uc"]

[windows]
set shell := ["powershell.exe", "-NoLogo", "-Command"]
```

- Common values: `["bash", "-uc"]`, `["zsh", "-uc"]`, `["fish", "-c"]`, `["nu", "-c"]`, `["python3", "-c"]`.
- Shebang recipes ignore `set shell` and use their shebang. `[script]` recipes use `script-interpreter`, not `shell`.

## Attributes

Attributes annotate recipes, modules, and aliases. Multiple attributes may be on separate lines or comma-separated on one line (1.14); single-argument attributes accept `[attr: value]` shorthand.

- **Visibility and docs:** `[doc('...')]`, `[doc]`, `[group('...')]`, `[private]` (also applies to variables), `[metadata(...)]`, `[default]`.
- **Execution:** `[no-cd]`, `[working-directory('...')]`, `[positional-arguments]`, `[script]`, `[script('COMMAND')]`, `[shell]`, `[extension('.py')]`, `[parallel]`, `[confirm]`, `[confirm('PROMPT')]`, `[env('NAME', 'VALUE')]`, `[exit-message]`, `[no-exit-message]`, `[no-quiet]`, `[timestamp]`, `[timestamp('FORMAT')]`, `[continue]`, `[continue('SIGINT')]`.
- **Arguments:** `[arg('name', long)]`, `[arg('name', short='n')]`, `[arg('name', value=...)]` (flag, no value), `[arg('name', pattern='...')]`, `[arg('name', help='...')]`, `[arg('name', min=..., max=...)]`. `min`/`max` require a variadic or `multiple` argument and list mode.
- **Platform:** `[unix]`, `[linux]`, `[macos]`, `[windows]`, `[android]`, `[freebsd]`, `[openbsd]`, `[netbsd]`, `[dragonfly]`. An item with one or more platform attributes is enabled only on matching platforms; since 1.56 they may annotate any top-level item, not only recipes. Platform attributes also work on settings.
- **Unstable:** `[cache]` (see below).

## Environment variables and dotenv

- The shell's environment is inherited by recipes and backticks.
- `export NAME := ...` exports one just variable; `set export` exports all just variables and recipe parameters; `$param` exports a parameter; `[env('NAME', VALUE)]` sets an environment variable for that recipe.
- `unexport NAME` removes an inherited variable from recipes. `env('NAME')` reads a required variable; `env('NAME', 'default')` provides a fallback. The old names `env_var` and `env_var_or_default` are deprecated aliases.
- Exported variables and parameters are not exported to backticks in the same module scope.
- Dotenv is off by default. Any of `dotenv-load`, `dotenv-filename`, `dotenv-path`, or `dotenv-required` enables loading:
  - `dotenv-load` loads `.env`, searching the working directory and ancestors.
  - `dotenv-filename` searches for a custom filename in the working directory and ancestors.
  - `dotenv-path` loads one path relative to the working directory and overrides `dotenv-filename`; it errors if missing.
  - `dotenv-required` errors when no file is found; without it, a missing file is not an error. `dotenv-override` lets file values override existing environment variables.
  - `dotenv-command` runs a command with the configured shell and loads its stdout as a dotenv file.
- CLI overrides: `-F` / `--dotenv-filename`, `-E` / `--dotenv-path`, `--dotenv-command`, and `--no-dotenv`.
- Loaded dotenv values are environment variables, not just variables: use `$NAME` in recipes and backticks. Parent-module env files are inherited by submodules; submodules load their own files (1.49.0).

## Working directory

- Recipes start in the directory containing the justfile; module recipes use the module's source directory.
- `[no-cd]` or `set no-cd` keeps the invocation directory. The `working-directory` setting or `[working-directory(PATH)]` attribute sets an explicit directory; relative paths resolve against the default directory, and the value may be an expression (1.51).
- Overriding the recipe working directory does not change dotenv search or the working directory of backticks and `shell()`.
- `invocation_directory()` returns the invocation directory (Cygwin-style on Windows); `invocation_directory_native()` returns it verbatim. `justfile()` and `justfile_directory()` always refer to the root justfile, while `source_file()` / `source_directory()` refer to the current import/module source and `module_file()` / `module_directory()` / `module_path()` describe the current module. `_directory` functions have `_dir` aliases.

## Imports and modules

```just
import 'shared/common.just'
import? 'local-overrides.just'

mod frontend
mod? backend 'services/api/justfile'

alias f := frontend
alias check := frontend::check
```

- `import` includes another justfile's contents into the current module. Paths are relative to the importing file, may be absolute, and expand a leading `~/`. Imported files may import recursively, and definitions are order-insensitive. `import?` makes the import optional; importing the same file multiple times is not an error.
- Without duplicate allowance, colliding names are errors. With `allow-duplicate-recipes` / `allow-duplicate-variables`, shallower definitions override deeper imports; at equal depth, the earlier import wins (documented as a known quirk).
- `mod name` creates an isolated submodule with its own recipes, aliases, variables, settings, and env files. `mod name 'PATH'` loads from an explicit file or a directory containing `mod.just`, `justfile`, or `.justfile`; `mod?` is optional. Module lookup for name `foo` checks `foo.just`, `foo/mod.just`, `foo/justfile`, and `foo/.justfile` (with case-insensitive justfile names).
- Invoke module recipes as subcommands or path syntax: `just frontend build` or `just frontend::build`. `just --list frontend` lists the module's recipes. Aliases may target module recipes or modules (1.55).
- Cross-module variable references are not supported; each module evaluates its own variables and settings. Root `justfile()` remains the root file inside modules, while `module_file()` returns the module source.
- A missing optional module disables recipes/aliases that depend on it; other recipes remain runnable (1.52).

## Built-in functions and constants

- **System:** `os()`, `os_family()`, `arch()`, `num_cpus()`, `just_version()`, `just_executable()`, `just_pid()`, `recipe_name()`, `is_dependency()`, `num_jobs()` (empty when `--jobs` is not passed).
- **Environment and commands:** `env(key[, default])`, `shell(command, args...)` (command gets the args positionally as `$1`, `$2`, ...), `require(name)` (errors when missing), `which(name)` (returns the empty list when missing and requires list mode), `read(path)`, `path_exists(path)`.
- **Paths:** `/` operator, `join(a, b, ...)`, `clean`, `absolute_path`, `canonicalize`, `extension`, `file_name`, `file_stem`, `parent_directory`, `without_extension`.
- **Strings:** `quote(s)`, `replace`, `replace_regex`, `trim`, `trim_start`, `trim_end`, `trim_start_match(es)`, `trim_end_match(es)`, `append`, `prepend`, `encode_uri_component`, and case conversions (`snakecase`, `kebabcase`, `titlecase`, `uppercase`, `lowercase`, and others).
- **Miscellaneous:** `assert(cond[, msg])`, `error(msg)`, `uuid()`, `sha256` / `sha256_file`, `blake3` / `blake3_file`, `datetime(format)` / `datetime_utc(format)`, `semver_matches(version, requirement)`, `choose(n, alphabet)`, `style(...)`, and user-directory helpers (`home_directory()`, `config_directory()`, `cache_directory()`, `data_directory()`, `executable_directory()`, `runtime_directory()`).
- **Constants:** `HEX`, `HEXLOWER`, `HEXUPPER`, `PATH_SEP`, `PATH_VAR_SEP`, and ANSI constants such as `NORMAL`, `BOLD`, `RED`, `BG_BLUE`.

## Unstable features

Enable with `set unstable`, `--unstable`, or `JUST_UNSTABLE=1`. List mode additionally requires `set lists`.

- **Lists** (`set lists`, 1.53): values may be lists of strings, written `[a, b, ...]` and flattened. `[]` is the canonical false value; every other value, including `''`, is truthy; `"true"` is canonical true. Comparisons `==`, `!=`, `=~`, `!~` return `"true"` or `[]`; `!` negates. `++` concatenates lists; `+` and `/` combine strings with lists; variadic recipe parameters become lists; `which()` returns `[]` when not found. Helpers include `split`, `join_list`, `len`, `show`, and `bool`. The API may change incompatibly.
- **User-defined functions** (1.49): `name(arg) := f"..."`; functions may reference module assignments. Unstable.
- **Recipe cache** (`[cache]`, 1.54): skip an invocation when its cache key matches. The cache lives in `.justcache` next to the justfile. Keys cover the evaluated body, environment variables exported or unexported in the justfile, executor, extension, positional arguments, recipe path, working directory, plus `[cache(extra=...)]`, `[cache(inputs=[...])]` (BLAKE3 file hashes), and optional `[cache(outputs=[...])]` checks. Inputs are hashed; missing inputs or directory paths are errors. Outputs are not part of the key, and every output must exist for a cache hit and after a successful run. Since 1.59, `[cache(environment=[...])]` adds or removes environment variables from the key (by default only variables exported or unexported in the justfile are included). Bypass with `--no-cache`, clear with `just --clean [PATH]`, and print keys with `just -vv`; list-valued cache expressions require list mode.

# Runtimes, packages, and registries

> Last verified: 2026-12-17 · Applies to: Node.js 26 LTS, npm 12, Bun 1.4, Deno 2.9, JSR · Status: verified
> Sources: [Node.js docs](https://nodejs.org/api/), [Node.js TypeScript](https://nodejs.org/api/typescript.html), [npm Docs](https://docs.npmjs.com/), [Bun Docs](https://bun.sh/docs), [Deno Docs](https://docs.deno.com/), [JSR Docs](https://jsr.io/docs/introduction)

## Choose a runtime

| Runtime | Strengths | Costs and cautions |
|---|---|---|
| **Node.js** | Mature ecosystem, LTS releases, npm compatibility, widest tooling support | Largest default install; some tooling needs configuration; Node 26 type stripping only handles erasable TypeScript syntax |
| **Bun** | Fast all-in-one binary: runtime, package manager, test runner, bundler, type checker, formatter | Not every Node API or native addon is identical; test compatibility before switching a production project |
| **Deno** | Secure-by-default permissions, TypeScript and web APIs built in, npm and JSR support, built-in test/lint/format tools | Different configuration and permissions model; check npm compatibility for dependencies |

Default to a current Node.js LTS for production compatibility. Use Bun when its
speed and integrated toolchain pay off and the dependency stack passes tests
there. Use Deno when explicit permissions, TypeScript-first execution, or its
built-in tools are a good fit.

At verification, Node 26 was the LTS line (26.15.0); Node 27 was alpha. The
local toolchain was Node 26.13.1, npm 11.20.0, Bun 1.4.4, and Deno 2.9.8.

## Local Node versions (fnm)

On this machine Node versions are managed with [fnm](https://github.com/Schniz/fnm) 1.39.0. zsh evaluates
`fnm env --use-on-cd --version-file-strategy=recursive`, so an interactive
shell can switch versions from `.node-version` / `.nvmrc` files, searching
parent directories. The active/default version at verification was v26.13.1;
`fnm list` also showed v26.15.0 (`lts-latest`) and v27 alpha builds.

- Check the active version with `fnm current` and available versions with
  `fnm list`.
- Switch with `fnm use <version>`; set the default with
  `fnm default <version>`.
- For a one-off command, use
  `fnm exec --using=<version> -- <command>`.
- Agent and other non-interactive shells may not run the zsh on-cd hook.
  Explicitly check or select the project's Node version before installing
  packages or running scripts.
- `node` and `npm` follow the active fnm version. Do not assume the system
  Node is the project's Node; check `package.json` `engines.node`, version
  files, and the project's CI configuration.

## Modules

- New code should generally use ES modules (`import` / `export`).
- Node supports both CommonJS and ESM. In a package, set `"type": "module"` for
  `.js` files to be ESM; `.mjs`/`.cjs` always select the format.
- Node's built-in TypeScript handling supports ESM and CommonJS syntax in
  `.ts`/`.mts`/`.cts` files, but does not convert between module systems.
- Pinia 4, Mermaid 13, and JSR packages are ESM-only. Plan for ESM if those are
  in the stack.
- In ESM, relative imports need explicit extensions. Do not rely on directory
  `index.js` resolution or extensionless relative imports.

## Node.js

- Use the **LTS** line for production; odd/alpha lines and current lines are
  for testing. Check `node --version` and the release schedule.
- Node 26 has a built-in test runner (`node --test`), stable type stripping,
  and web-platform APIs such as global `fetch`.
- Type stripping is stable and on by default in Node 26. It only erases
  TypeScript syntax; it does **not** type-check, ignores `tsconfig.json`,
  and rejects TypeScript features that require code generation:
  - enums,
  - namespaces with runtime code,
  - parameter properties,
  - import aliases,
  - `.tsx`.
- Use `tsx` or the TypeScript compiler for full TypeScript support, path
  aliases, and type checking. Set `erasableSyntaxOnly` and
  `verbatimModuleSyntax` when targeting Node's built-in stripping.
- Node's `node:test` plus `node:assert` is enough for small libraries and
  scripts; use a richer test runner when snapshots, mocking, or coverage are
  central.

Example:

```bash
node --test
node --version
npm pkg get name
```

## npm

- `package.json` is the package manifest; `package-lock.json` records the
  resolved dependency graph. Commit the lockfile for applications and
  reproducible builds.
- `npm install` updates `node_modules` and the lockfile; `npm ci` installs
  exactly from the lockfile and is intended for CI and clean builds.
- `npm run <script>` runs scripts from `package.json`; `npx <package>` runs a
  package binary without a global install.
- Use semver ranges (`^1.2.3`, `~1.2.3`, or an exact version) deliberately.
  Do not mix exact pins and broad ranges without a reason.
- npm supports workspaces for monorepos. Use the workspace's package graph and
  do not add a second package manager with a different lockfile.
- `npm audit` reports known vulnerabilities, but review whether the vulnerable
  path is actually reachable before changing dependencies.

## Bun

- Bun packages a runtime, package manager, test runner, bundler, type checker,
  and formatter in one binary.
- It aims to be Node-compatible, but compatibility is not absolute. Check
  native modules, Node-API addons, and framework-specific tooling.
- Common commands: `bun install`, `bun add <pkg>`, `bun run <script>`,
  `bun test`, `bun build`, `bunx <pkg>`, and `bun --bun` to force Bun for a
  script.
- Bun executes TypeScript and JSX directly. That is convenient, but still run
  a type check when type safety matters.
- Commit Bun's lockfile when Bun manages the project's dependencies. Do not
  keep npm and Bun lockfiles active for the same install.

## Deno

- Deno runs JavaScript and TypeScript; TypeScript is first-class and no build
  step is required for type-stripped execution.
- The permission model is explicit. Choose the narrowest flags, such as
  `--allow-read=./data`, `--allow-net=example.com`, or `--allow-env=KEY`.
  Avoid `-A` unless the code is trusted.
- `deno.json` or `deno.jsonc` holds configuration and tasks. `deno add`
  records dependencies (including npm and JSR); `deno run`, `deno test`,
  `deno lint`, and `deno fmt` are built in.
- Deno supports npm packages and Node built-ins (`node:` specifiers), in
  addition to native JSR packages. Verify framework and native-addon support
  when porting an existing Node project.
- Deno is not a drop-in replacement for every Node program. Test the specific
  package and filesystem/network assumptions.

## JSR

JSR is a registry for modern JavaScript and TypeScript, not a runtime.

- Packages are ESM-only and are generally published from TypeScript source.
  JSR checks package constraints and generates documentation from the source.
- Use `jsr:` specifiers in Deno, or install into a `package.json` project:

```bash
deno add jsr:@scope/pkg
pnpm add jsr:@scope/pkg
yarn add jsr:@scope/pkg
npx jsr add @scope/pkg
bunx jsr add @scope/pkg
```

- For npm-compatible package managers that do not support `jsr:` directly, the
  JSR CLI may write an `@jsr` scope entry and `.npmrc` configuration. Commit
  that `.npmrc`; it is needed for reproducible installs.
- JSR packages may depend on npm packages and Node built-ins. CommonJS-only
  packages are a poor fit for JSR's ESM-only model.
- Publish to JSR when you want TypeScript-first ESM packages with generated
  docs and a modern registry workflow. Publish to npm when broad legacy or
  tool compatibility matters most; a project can use both registries.

## Choosing dependencies and registries

- Pick one package manager per repo and keep one lockfile. Mixing npm, Bun,
  pnpm, and Yarn lockfiles makes installs non-reproducible.
- Prefer the smallest dependency that solves the problem. Check maintenance,
  license, release cadence, bundle size, TypeScript support, and known
  advisories.
- Use `docs.rs`-equivalent package docs carefully: for npm packages, the
  package's README, repository, and official site are more reliable than
  generated docs alone. JSR package pages include generated docs.
- [Awesome JavaScript](https://github.com/sorrycc/awesome-javascript) is a
  useful discovery index for libraries and tools, but it is not an
  endorsement. Check the current repository and release before using an entry.
- Prefer a current LTS runtime. New runtimes and toolchains are fine when
  tested; do not make an alpha or experimental runtime the default for
  production.

## Sources

- [Node.js API documentation](https://nodejs.org/api/) and [Modules: TypeScript](https://nodejs.org/api/typescript.html)
- [Node.js release schedule](https://github.com/nodejs/release#release-schedule)
- [npm Docs](https://docs.npmjs.com/) — [npm ci](https://docs.npmjs.com/cli/v12/commands/npm-ci)
- [Bun Docs](https://bun.sh/docs)
- [Deno Docs](https://docs.deno.com/runtime/)
- [JSR Docs](https://jsr.io/docs/introduction) and [Using packages](https://jsr.io/docs/using-packages)
- [Awesome JavaScript](https://github.com/sorrycc/awesome-javascript)

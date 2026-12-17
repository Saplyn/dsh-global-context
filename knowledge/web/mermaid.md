# Mermaid

> Last verified: 2026-12-17 · Applies to: Mermaid 13.0.0 · Status: verified
> Sources: [Mermaid documentation](https://mermaid.js.org/intro/), [Mermaid v13 changes](https://mermaid.js.org/v13/), [Migrating from v12](https://mermaid.js.org/config/migration.html), [Install and JS API](https://mermaid.js.org/config/usage.html), [Security](https://mermaid.js.org/community/security.html)

Mermaid renders diagrams from plain text. Use it for documentation, design
notes, and generated diagrams that must stay versionable. Keep diagrams small
enough that their source is readable and reviewable.

## Common diagram types

| Type | Start with | Typical use |
|---|---|---|
| Flowchart | `flowchart TD` or `flowchart LR` | Processes, decisions, dependency graphs |
| Sequence | `sequenceDiagram` | Messages between participants over time |
| Class | `classDiagram` | Object-oriented data models |
| State | `stateDiagram-v2` | State machines |
| Entity relationship | `erDiagram` | Database schemas |
| Gantt | `gantt` | Project timelines |
| Pie | `pie` | Simple proportions |
| Git graph | `gitGraph` | Branch and commit flows |
| Mindmap / timeline | `mindmap`, `timeline` | Ideas, plans, chronology |

## Syntax basics

In Markdown:

````markdown
```mermaid
flowchart LR
  Client[Client] --> API[API]
  API --> DB[(Database)]
```
````

```mermaid
sequenceDiagram
  participant C as Client
  participant A as API
  C->>A: GET /items
  A-->>C: 200 OK
```

- Use stable node IDs and quoted labels for text containing spaces,
  punctuation, or HTML-like characters:
  `A["A label with (punctuation)"]`.
- Group related nodes with `subgraph` only when it improves the narrative.
  Deep nesting makes diagrams harder to read.
- Use `%%` for comments. Keep one concept per diagram; split a large system
  diagram into several.
- Mermaid supports accessible titles/descriptions in diagram source (for
  example `accTitle:` / `accDescr:`). Use them when a surrounding page does not
  explain the diagram.
- The Mermaid Live Editor is useful for checking syntax before committing a
  diagram.

## Browser and framework integration

```js
import mermaid from 'mermaid'

mermaid.initialize({ startOnLoad: false })
await mermaid.run({ querySelector: '.mermaid' })
```

- Mermaid needs the DOM. Run it in the browser or guard it when using SSR.
- In Vue/Nuxt, render diagrams in `onMounted` (or a client-only component).
  Re-render when the source changes. For reactive components, Mermaid 13
  provides `mermaid.mount(el, source)`; its `.ready` promise resolves after
  rendering.
- When you set `el.innerHTML = svg`, call `bindFunctions?.(el)` if you need
  interaction or HTML-label plugins.
- When importing Mermaid from npm, it no longer auto-renders on page load;
  call `mermaid.run()` or `mermaid.initialize({ startOnLoad: true })`. CDN
  builds still render on load unless told otherwise.
- Copy the entire `dist/` directory when self-hosting the ES module build;
  diagram chunks load relative to the entry file.

## Mermaid 13 changes

- ESM is required; Node 20 or later is required, and browsers need ES2022+.
- `mermaidAPI` was removed. Call `initialize`, `render`, `run`, and `parse`
  directly on the Mermaid object.
- Configuration is frozen after `initialize()`. Pass configuration to
  `initialize()` or per `render()` call.
- Labels are SVG text by default. Basic formatting tags still work; full HTML
  labels require the optional HTML-labels plugin and are browser-only.
- Markdown labels are read only in quoted markdown strings
  (for example `A["`**bold**`"]`) unless a diagram type enables markdown
  labels by default.
- `render()` throws on errors and does not draw an error image; `run()` and
  `mount()` render the error into the failing element. Error reports include
  line and column information.
- Security defaults are stricter: the core no longer uses DOMPurify,
  `securityLevel` defaults to `strict`, and node, edge, depth, output, and
  layout limits are enforced.
- Optional layouts (ELK, tidy-tree), icons, math, and hand-drawn styles are
  plugins and must be registered explicitly.

## Security and performance

- Do not change `securityLevel` to `loose` for untrusted diagram source.
  Treat diagram source as input if users can edit it.
- Keep resource limits in place. Mermaid 13 enforces limits on diagram size
  and layout work.
- Rendering happens in the browser and can be expensive for large diagrams.
  Cache rendered SVG when the source is static, and avoid re-rendering on every
  keystroke without debouncing.
- Prefer trusted, reviewed diagram source in docs. Sanitize or strictly
  restrict user-generated diagrams.

## Sources

- [Mermaid documentation](https://mermaid.js.org/intro/)
- [Mermaid v13 changes](https://mermaid.js.org/v13/) and [migration guide](https://mermaid.js.org/config/migration.html)
- [Install and JS API](https://mermaid.js.org/config/usage.html)
- [Mermaid security](https://mermaid.js.org/community/security.html)

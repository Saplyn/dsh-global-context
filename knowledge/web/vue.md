# Vue

> Last verified: 2026-12-17 · Applies to: Vue 3.5 (3.5.47) · Status: verified
> Sources: [Vue.js documentation](https://vuejs.org/guide/introduction.html), [Vue 3.5 announcement](https://blog.vuejs.org/posts/vue-3-5), [Vue API reference](https://vuejs.org/api/)

Vue is a component framework for building reactive browser interfaces. Use it
for a client-side SPA; use [Nuxt](nuxt.md) when you need SSR, SEO, file-based
routing, server routes, or an integrated full-stack setup.

## Core shape

- A component is a single-file component (`.vue`) with `<script setup>`,
  `<template>`, and optional `<style>` blocks.
- Prefer `<script setup>` and the Composition API for new code. It keeps state
  and behavior in plain functions and composables.
- Data flows down through props; events flow up through emits; use slots for
  content composition.
- The template auto-unwraps refs declared in the component. In script code,
  access a `ref` through `.value`.

```vue
<script setup lang="ts">
import { computed, ref } from 'vue'

const count = ref(0)
const double = computed(() => count.value * 2)
</script>

<template>
  <button type="button" @click="count++">
    {{ count }} (double: {{ double }})
  </button>
</template>
```

## Reactivity

| Tool | Use |
|---|---|
| `ref(value)` | A reactive box for primitives or any value; `.value` in script |
| `reactive(object)` | A reactive proxy for an object or collection |
| `computed(fn)` | Derived value with caching; keep it pure |
| `watch(source, fn)` | Run a side effect for specific changes |
| `watchEffect(fn)` | Automatically track dependencies used during a side effect |
| `shallowRef` / `shallowReactive` | Avoid deep conversion for large or immutable data |
| `readonly` | Expose read-only views |
| `toRef` / `toRefs` | Preserve reactivity when destructuring |

- Do not destructure `reactive` objects into plain variables and expect
  updates. Use `toRefs`, keep property access on the object, or restructure
  the state.
- Destructuring `defineProps` is reactive in Vue 3.5, but a watcher or
  composable needs a getter for reactivity:
  `watch(() => count, ...)` and `useThing(() => count)`.
- `computed` must be side-effect free. Perform I/O and imperative side effects
  in actions, watchers, or event handlers.
- `watch` is explicit about what triggers the side effect and supports
  `deep`, `immediate`, and `once`. `watchEffect` is convenient but can be
  harder to reason about when dependencies branch.
- Clean up timers, subscriptions, and externally registered listeners. Vue 3.5
  adds `onWatcherCleanup()`; `onBeforeUnmount` is still the general lifecycle
  hook for teardown.
- `shallowRef` is useful when a large structure is replaced wholesale rather
  than mutated deeply. Do not add it everywhere as a premature optimization.

## Components, props, and events

- Declare props and emits with TypeScript types in `<script setup>`.
  Keep prop types intentional and avoid a giant "options bag" prop object.
- Do not mutate props. Emit an event and let the owner change the value.
- `defineModel()` gives a component a two-way `v-model` binding. Use it for
  genuinely reusable form/control components.
- Use named and scoped slots for composition; use fallthrough attributes for
  normal HTML attributes and classes.
- A component should have one clear responsibility. Extract a composable when
  logic, not markup, is what repeats.
- Choose component names that are multi-word or otherwise clearly namespaced
  when authoring a library. Avoid colliding with native HTML elements.

## Composables

- Name a composable `useX`; return refs/functions and keep inputs and outputs
  explicit.
- Accept refs or getters when the input should stay reactive, and normalize
  with `toValue()` when reading it.
- Avoid hidden module-level mutable state. A composable's state should belong
  to the component instance unless a singleton is deliberately intended.
- Keep `provide`/`inject` keys typed with `InjectionKey<T>`. Use provide/inject
  for an ancestor-to-descendant dependency when a store or prop chain would be
  excessive.

## Lifecycle and SSR

- `onMounted` runs only in the browser during normal client rendering. Do not
  touch `window`, `document`, or browser-only libraries during setup if the
  component may render on the server.
- `onBeforeUnmount` / `onUnmounted` are the places to clean up listeners,
  timers, and subscriptions.
- Template refs exist after mount. `useTemplateRef('input')` (3.5) is the
  typed way to obtain one; the old plain-ref approach is still common.
- For server rendering, use stable IDs from `useId()` so generated IDs match
  between server and client. Use `data-allow-mismatch` only for genuinely
  unavoidable differences and only for the specific mismatch type.
- Nuxt adds its own SSR data-fetching and lifecycle conventions; use
  [nuxt.md](nuxt.md) for those instead of hand-rolling SSR logic.
- Lazy hydration of async components and deferred `<Teleport>` are available in
  3.5. Use them only when the loading/visibility behavior calls for them.

## Template and performance pitfalls

- Use stable, business-meaningful keys (`item.id`) for list rendering, not the
  array index when the list can reorder.
- Do not put `v-if` and `v-for` on the same element. Prefer a computed filtered
  list and render with `v-for`.
- `v-html` bypasses Vue template escaping. Render only trusted, sanitized HTML.
- Watch or compute over the smallest reactive value you actually need; large
  deep watchers cost time and surprise.
- Avoid expensive work in render/template expressions. Move derived work to
  `computed` or memoized helpers.
- Use virtual scroll or pagination for very large lists before reaching for
  micro-optimizations.

## Current 3.5 highlights

- Reactive Props Destructure is stable.
- `useTemplateRef()` for template refs.
- `useId()` for SSR-safe unique IDs.
- Lazy hydration strategies for async components.
- Deferred `<Teleport>`.
- `onWatcherCleanup()`.
- Reactivity memory/performance improvements.

## Build setup

The official scaffolding is `npm create vue@latest`; new Vue projects typically
use Vite for dev server, HMR, and production builds. For a full-stack app with
routes on the server, SSR, or SEO needs, choose Nuxt instead of assembling those
pieces by hand.

- Vite is the default dev server/build tool; see [vite.md](vite.md) for config
  and environment variables.
- Type checking is separate from Vite: run `vue-tsc --noEmit`. At verification,
  Nuxt's docs still use TypeScript 6 with `vue-tsc` because `vue-tsc` is not yet
  compatible with TypeScript 7; see [typescript.md](typescript.md).
- Nuxt UI can be used in a plain Vue app through its Vite plugin; see
  [nuxt-ui.md](nuxt-ui.md).
- Component tests use Vitest + Vue Test Utils; see [testing.md](testing.md).

## Sources

- [Vue.js Guide](https://vuejs.org/guide/introduction.html) — [reactivity fundamentals](https://vuejs.org/guide/essentials/reactivity-fundamentals.html), [components](https://vuejs.org/guide/essentials/component-basics.html), [composables](https://vuejs.org/guide/reusability/composables.html)
- [Vue 3.5 announcement](https://blog.vuejs.org/posts/vue-3-5)
- [Vue API reference](https://vuejs.org/api/)

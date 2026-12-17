# Nuxt UI

> Last verified: 2026-12-17 · Applies to: Nuxt UI 4.13.3 (Nuxt 4, Vue 3.5, Tailwind CSS 4) · Status: verified
> Sources: [Nuxt UI documentation](https://ui.nuxt.com/), [Nuxt UI llms.txt](https://ui.nuxt.com/llms.txt), [Installation: Nuxt](https://ui.nuxt.com/docs/getting-started/installation/nuxt), [Installation: Vue](https://ui.nuxt.com/docs/getting-started/installation/vue), [Design System](https://ui.nuxt.com/docs/getting-started/theme/design-system), [Customize components](https://ui.nuxt.com/docs/getting-started/theme/components), [Icons](https://ui.nuxt.com/docs/getting-started/integrations/icons/nuxt)

Nuxt UI is a Vue component library that works in Nuxt and in plain Vue/Vite
apps. It is built on Reka UI, Tailwind CSS, and Tailwind Variants, and ships
125+ accessible components, theming, icons, color mode, i18n, forms, tables,
and overlays. It is MIT licensed.

## When to use it

It is a good fit when:

- the app is Vue or Nuxt and already uses Tailwind CSS;
- you want accessible, prebuilt components rather than styling primitives;
- you need forms, data tables, dashboards, docs sites, landing pages, chat
  interfaces, rich text, color mode, i18n, or programmatic overlays;
- you want to theme by design tokens and component slots without forking
  components.

It is a poor fit when:

- the project uses React, Svelte, or Angular (Nuxt UI is Vue-only);
- the project does not want Tailwind CSS;
- you want Material Design/Ant Design-specific patterns (Vuetify,
  ant-design-vue) or unstyled headless primitives (Reka UI, Headless UI);
- you want components copied into your repo to own and edit (shadcn-vue);
- you need a minimal, unstyled UI layer.

## Install

**Nuxt:** add the module and Tailwind:

```bash
npm install @nuxt/ui tailwindcss
```

```ts
export default defineNuxtConfig({
  modules: ['@nuxt/ui'],
  css: ['~/assets/css/main.css'],
})
```

```css
@import "tailwindcss";
@import "@nuxt/ui";
```

Nuxt UI automatically registers `@nuxt/icon`, `@nuxt/fonts`, and
`@nuxtjs/color-mode`; you can configure them via `icon`, `fonts`, and
`colorMode` keys. Do not add those modules separately unless you have a
specific reason.

**Plain Vue/Vite:** install `@nuxt/ui` and `tailwindcss`, add the
`@nuxt/ui/vite` plugin, import both CSS files, and install the Vue plugin:

```ts
import { createApp } from 'vue'
import ui from '@nuxt/ui/vue-plugin'
import App from './App.vue'

createApp(App).use(ui).mount('#app')
```

Wrap the app in `<UApp>`. It is required for **Toast**, **Tooltip**, and
programmatic overlays.

For plain Vue, the Vite plugin generates `auto-imports.d.ts` and
`components.d.ts` only when Vite runs. On a clean checkout, type-check after
the build (not in parallel) so those declarations exist; add the generated
files to the tsconfig scope and usually to `.gitignore`. Add the `#build/ui`
type aliases for theme type completion. The Vue integration currently uses
the `@nuxt/ui/vite` plugin and the Vue plugin; do not mix it with a separate
Nuxt UI module setup.

## Theming and design system

- Configure design tokens in CSS with Tailwind v4 `@theme` (colors, fonts,
  breakpoints, motion). Do not create a legacy JS Tailwind config for a new
  v4 setup.
- Semantic colors are `primary`, `secondary`, `success`, `info`, `warning`,
  `error`, and `neutral`. They default to green, blue, green, blue, yellow,
  red, and slate respectively.
- Set colors at runtime under `ui.colors` in `app.config.ts` (Nuxt) or in the
  `ui({ ui: { colors: ... }})` Vite plugin option (Vue).
- Only theme colors that exist can be referenced. Custom colors must be
  defined with all 50–950 shades under `@theme`; do not map `primary` to a
  single color such as black/white.
- To add a semantic color (for example `tertiary`), register it in the theme
  config and then assign a palette in `ui.colors`.
- Use semantic utilities (`text-muted`, `bg-default`, etc.) and CSS variables
  such as `--ui-primary`, `--ui-bg`, and `--ui-border` for light/dark
  behavior. Prefer these over hard-coded palette shades.
- Components use Tailwind Variants slots and variants. Customize with:
  - `class` and the `ui` prop for local changes;
  - global theme configuration for app-wide changes;
  - slot-specific overrides where the component has multiple slots.
  Prefer tokens and global configuration over copying/forking component
  source.
- The `UIcon` component and component `icon` props accept Iconify names such
  as `i-lucide-lightbulb`. Install `@iconify-json/{collection}` locally for
  reliable SSR/offline use and bundle the icons you need. See
  [icones.md](icones.md).
- Color mode components (`UColorModeButton`, `UColorModeSwitch`,
  `UColorModeSelect`) are available; in Vue the integration uses VueUse's
  `useColorMode`. The color-mode plugin can be disabled in the Vite plugin
  options. See [Color Mode (Vue)](https://ui.nuxt.com/docs/getting-started/integrations/color-mode/vue)
  and [Color Mode (Nuxt)](https://ui.nuxt.com/docs/getting-started/integrations/color-mode/nuxt).
- Nuxt UI supports 50+ locales. Pass a locale from `@nuxt/ui/locale` to
  `<UApp :locale="...">`; use `defineLocale`/`extendLocale` for custom
  messages. Dynamic locale switching in Vue needs `vue-i18n` and a mapping to
  the locale object. See [i18n (Vue)](https://ui.nuxt.com/docs/getting-started/integrations/i18n/vue)
  and [i18n (Nuxt)](https://ui.nuxt.com/docs/getting-started/integrations/i18n/nuxt).

## Components and behavior

- **Forms:** `UForm` / `UFormField` integrate schema validation with Zod,
  Valibot, Yup, Joi, Superstruct, or Standard Schema. Still validate on the
  server; client validation is not a security boundary.
- **Tables:** `UTable` is built on TanStack Table and supports sorting,
  filtering, pagination, row selection, and expansion.
- **Overlays:** `useToast`, tooltips, modals, and programmatic overlays rely on
  the `UApp` wrapper being present. Without it, those features fail at
  runtime.
- **Icons:** Nuxt uses `@nuxt/icon`; Vue uses Iconify integration. Prefer local
  icon collections for SSR and offline reliability. Check scanning/bundling
  configuration for icons built from runtime strings.
- **Accessibility:** components are built on Reka UI with WAI-ARIA patterns,
  but you still need labels, focus management, keyboard testing, and
  color-contrast checks in your app.
- **ESLint:** Nuxt UI ships a flat ESLint config (`@nuxt/ui/eslint`) that
  checks Tailwind classes against the theme; integrate it with your Vue and
  TypeScript ESLint config if that workflow is already in place.

## Version and integration notes

- The Vue integration requires both `@import "tailwindcss";` and
  `@import "@nuxt/ui";` in the entry CSS, plus the `@nuxt/ui/vite` plugin and
  the Vue plugin installed in `main.ts`.
- The current Vue type-checking setup still uses `vue-tsc` with TypeScript 6
  at verification because `vue-tsc` is not yet compatible with TypeScript 7.
  See [typescript.md](typescript.md).
- Nuxt UI runs inside the Nuxt SSR pipeline. Guard browser-only component code
  as usual and avoid initial-render nondeterminism.
- Nuxt UI documents its full API and examples in machine-readable form: append
  `.md` to documentation URLs, use [llms.txt](https://ui.nuxt.com/llms.txt),
  or use its MCP server at `https://ui.nuxt.com/mcp`. Prefer the component API
  pages over memory for exact props, slots, and events.

## Sources

- [Nuxt UI documentation](https://ui.nuxt.com/)
- [Nuxt UI llms.txt](https://ui.nuxt.com/llms.txt)
- [Installation: Nuxt](https://ui.nuxt.com/docs/getting-started/installation/nuxt)
- [Installation: Vue](https://ui.nuxt.com/docs/getting-started/installation/vue)
- [Design System](https://ui.nuxt.com/docs/getting-started/theme/design-system)
- [CSS Variables](https://ui.nuxt.com/docs/getting-started/theme/css-variables)
- [Customize components](https://ui.nuxt.com/docs/getting-started/theme/components)
- [Icons](https://ui.nuxt.com/docs/getting-started/integrations/icons/nuxt)
- [Color Mode (Nuxt)](https://ui.nuxt.com/docs/getting-started/integrations/color-mode/nuxt) and [Color Mode (Vue)](https://ui.nuxt.com/docs/getting-started/integrations/color-mode/vue)
- [i18n (Nuxt)](https://ui.nuxt.com/docs/getting-started/integrations/i18n/nuxt) and [i18n (Vue)](https://ui.nuxt.com/docs/getting-started/integrations/i18n/vue)

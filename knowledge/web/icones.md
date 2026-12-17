# Icons with Icones and Iconify

> Last verified: 2026-12-17 · Applies to: Icones / Iconify (current at verification) · Status: verified
> Sources: [Icônes](https://icones.js.org/), [Icônes llms.txt](https://icones.js.org/llms.txt), [Iconify for Vue](https://iconify.design/docs/icon-components/vue/), [Iconify SVG+CSS Vue](https://iconify.design/docs/usage/svg-css/vue/), [Iconify Tailwind CSS 4](https://iconify.design/docs/usage/css/tailwind/tailwind4/)

Icônes is an icon explorer, not a runtime library. It is powered by Iconify:
it searches many open-source icon sets and gives each icon an ID in the form
`prefix:name` (for example, `mdi:home`). At verification it listed 273 icon
sets and 581,500 icons.

## Find and choose an icon

1. Search by name, category, or variant on <https://icones.js.org/>. The
   collection filters distinguish line, filled, duotone, color, pixel, and
   animated variants.
2. Choose a set whose visual style and license fit the project.
3. Copy the `prefix:name` ID. Keep the ID stable in code; the display name can
   change independently.
4. Use the set's license information. Icon sets vary; some require attribution.
   Do not assume every set is MIT.

## Vue and Nuxt usage

Iconify offers several integration paths. Choose the one that fits the app;
do not add more than one icon pipeline for the same set.

- **`@iconify/vue`**: renders an `<Icon icon="mdi:home" />` component and loads
  icon data on demand. It is not designed for server-side rendering by
  default. For SSR, provide icon data on both sides (the `ssr` prop with
  available data) or use an SSR-aware integration.
- **Iconify SVG+CSS components**: modern Iconify Vue packages publish one
  component per icon (for example, `@iconify-vue/material-symbols/drafts`).
  They use SVG+CSS in modern browsers and load a fallback for old browsers.
- **Nuxt**: use `@nuxt/icon` or an integration provided by your Nuxt UI
  library. It handles auto-imports and SSR concerns; avoid mixing it with the
  on-demand client-only component in the same app.
- The icon ID in Vue/Nuxt code is `prefix:name`. Some UI frameworks and
  Tailwind plugins use their own prefixed class syntax, such as
  `i-mdi-home`; follow that integration's mapping.

## Tailwind CSS

The `@iconify/tailwind4` package lets you use icons as utility classes:

```css
@import "tailwindcss";
@plugin "@iconify/tailwind4";
```

```html
<span class="icon-[mdi-light--home]"></span>
```

- The plugin does not ship icon data. Install `@iconify/json` for all sets, or
  individual `@iconify-json/<prefix>` packages.
- Dynamic `icon-[...]` classes are discovered by Tailwind, so only used icons
  are generated. The clean-class mode requires listing icon-set prefixes and
  can generate more CSS; use it deliberately.

## Production and accessibility

- Icons loaded from the Iconify API can fail offline or add a network
  dependency. For production, bundle the collections/icons you use.
- The SVG+CSS component approach is build-time friendly; old browsers use a
  fallback component that may load from the API. The `@iconify/vue` component
  is explicitly on-demand and not SSR-friendly by default; use a Nuxt/SSR
  integration or bundled icon data when rendering on the server.
- Avoid installing the entire icon catalog for a few icons. Install only the
  sets you use and, where supported, only the entries.
- Decorative icons should be hidden from assistive technology with
  `aria-hidden="true"`. Icon-only buttons need an accessible name. Do not rely
  on an icon or color alone to convey state.
- Check icons in light and dark modes and at actual display sizes. Thin line
  icons can disappear at small sizes.

## Sources

- [Icônes](https://icones.js.org/) and its [llms.txt](https://icones.js.org/llms.txt)
- [Iconify for Vue](https://iconify.design/docs/icon-components/vue/)
- [Iconify Vue SVG+CSS components](https://iconify.design/docs/usage/svg-css/vue/)
- [Iconify Tailwind CSS 4](https://iconify.design/docs/usage/css/tailwind/tailwind4/)
- [Iconify documentation](https://iconify.design/docs/)

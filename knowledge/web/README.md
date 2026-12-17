# Web development

> Last verified: 2026-12-17 · Applies to: Node 26 LTS, npm 12, Bun 1.4, Deno 2.9, Vue 3.5, Vue Router 5, Pinia 4, Nuxt 4.7, Tailwind CSS 4.3, Playwright 1.66, Puppeteer 26.2, Anime.js 5.1, Mermaid 13 · Status: verified
> Sources: [Vue](https://vuejs.org/), [Nuxt](https://nuxt.com/), [Node.js](https://nodejs.org/), [Tailwind CSS](https://tailwindcss.com/), [Playwright](https://playwright.dev/), [Mermaid](https://mermaid.js.org/)

Focused, project-agnostic reference for building web applications with the
JavaScript/TypeScript ecosystem. It is not a tutorial on HTML, CSS, JavaScript,
or TypeScript, and it does not cover every library. It records current choices,
patterns, and traps for the tools below. Each topic note starts from the
official documentation and links to it.

## Start here

- New to this stack: pick the runtime note, then Vue or Nuxt, then the router
  and store notes if the app needs them.
- Building a Vue SPA: [vue.md](vue.md), [vue-router.md](vue-router.md),
  [pinia.md](pinia.md), [tailwindcss.md](tailwindcss.md).
- Building a full-stack app: [nuxt.md](nuxt.md) plus the runtime and styling
  notes.
- Testing in a browser: [browser-automation.md](browser-automation.md).
- Icons, animation, or diagrams: [icones.md](icones.md),
  [animejs.md](animejs.md), [mermaid.md](mermaid.md).

## Stack map

| Layer | Main choices | Choose when |
|---|---|---|
| Runtime | Node.js LTS, Bun, Deno | Node for default compatibility; Bun for an all-in-one toolchain; Deno for permissions and TypeScript-first work |
| Package manager / registry | npm, JSR | npm for the broadest ecosystem; JSR for TypeScript-first ESM packages; use one package manager per repo |
| UI framework | Vue, Nuxt | Plain Vue for client SPAs; Nuxt for SSR, SEO, file routing, and server routes |
| Routing / state | Vue Router, Pinia | SPA routing and shared app state; Nuxt provides its own routing and can use Pinia |
| Styling | Tailwind CSS | Utility-first styling and design tokens |
| Browser automation | Playwright, Puppeteer | Playwright for cross-browser E2E tests; Puppeteer for Chrome-centric automation, screenshots, or PDFs |
| Icons | Icones + Iconify | Finding and rendering icons |
| Animation | Anime.js | JavaScript-driven UI and SVG animation |
| Diagrams | Mermaid | Text-to-diagram documentation |

## Verified versions

Snapshot taken during verification. Versions move; check the current package
and documentation before acting on version-sensitive details.

| Tool | Version at verification |
|---|---|
| Vue | 3.5.47 |
| Vue Router | 5.7.2 |
| Pinia | 4.1.1 |
| Nuxt | 4.7.1 |
| Tailwind CSS | 4.3.5 |
| Node.js | 26.15.0 LTS |
| npm | 12.2.3 |
| Bun | 1.4.5 |
| Deno | 2.9.9 |
| Playwright | 1.66.0 |
| Puppeteer | 26.2.0 |
| Anime.js | 5.1.0 |
| Mermaid | 13.0.0 |

Local toolchain at verification: Node 26.13.1, npm 11.20.0, Bun 1.4.4, Deno
2.9.8. Node 27 was still in alpha; the Node 26 line was the current LTS.

## Topic index

| Topic | Use it for |
|---|---|
| [runtime-and-packages.md](runtime-and-packages.md) | Node/Bun/Deno, npm/JSR, module format, TypeScript execution |
| [vue.md](vue.md) | Vue 3 SFCs, reactivity, components, composables |
| [vue-router.md](vue-router.md) | Vue Router 5, guards, file-based routing, data loaders |
| [pinia.md](pinia.md) | Stores, composition, SSR, testing |
| [nuxt.md](nuxt.md) | Nuxt app structure, data fetching, server routes, rendering |
| [tailwindcss.md](tailwindcss.md) | Tailwind v4 setup, theme, class detection, variants |
| [browser-automation.md](browser-automation.md) | Playwright, Puppeteer, locators, fixtures, CI |
| [animejs.md](animejs.md) | Anime.js animation, timelines, stagger, scope |
| [icones.md](icones.md) | Icones/Iconify search, Vue/Nuxt/Tailwind usage, SSR and licensing |
| [mermaid.md](mermaid.md) | Mermaid syntax, v13 migration, Vue integration, security |

## High-frequency rules

1. Use plain Vue for a client SPA; choose Nuxt when SSR, SEO, file routing, or
   server routes are actually needed.
2. Prefer `<script setup>` and the Composition API in new Vue code. Reuse
   behavior through composables.
3. Do not destructure reactive objects or stores without `toRefs` /
   `storeToRefs`; in Vue 3.5 destructured props stay reactive, but watchers and
   composables still need getters for reactivity.
4. Use Pinia for shared application state. Keep component-local state local and
   use the framework's data-fetching layer for server data.
5. In Nuxt, use `useFetch` / `useAsyncData` for render-time data and `$fetch`
   for events and mutations. Avoid duplicate server and client fetches.
6. Default to Node LTS and npm; choose Bun for speed or an all-in-one toolchain,
   and Deno for permissions or TypeScript-first work, after checking
   compatibility. One package manager and one lockfile per repo.
7. Prefer ESM for new projects. Pinia 4, Mermaid 13, and JSR packages are
   ESM-only.
8. With Tailwind, use theme tokens and complete static class names. Do not
   build class strings dynamically.
9. Use Playwright for cross-browser E2E; use Puppeteer for Chrome-centric
   automation, screenshots, and PDFs. Prefer accessible locators and
   auto-waiting over sleeps.
10. Respect `prefers-reduced-motion` for animations, and guard browser APIs
    when code runs during SSR.
11. Use a current LTS runtime and a lockfile, and check versions before copying
    version-sensitive advice.

## Starting resources

These are the resources supplied while the domain was created. The notes
distill them; use the links for current details.

**Frontend:** [Vue](https://vuejs.org/), [Vue Router](https://router.vuejs.org/),
[Pinia](https://pinia.vuejs.org/), [Nuxt](https://nuxt.com/),
[Tailwind CSS](https://tailwindcss.com/), [Anime.js](https://animejs.com/),
[Mermaid](https://mermaid.js.org/), [Icônes](https://icones.js.org/)

**Runtime and tooling:** [Node.js](https://nodejs.org/), [Bun](https://bun.sh/),
[Deno](https://deno.com/), [npm](https://www.npmjs.com/), [JSR](https://jsr.io/),
[Playwright](https://playwright.dev/), [Puppeteer](https://pptr.dev/)

**Discovery:** [Awesome JavaScript](https://github.com/sorrycc/awesome-javascript)
is a curated, category-organized list of libraries, tools, and learning
resources. It marks paid and archived entries. It is large; use its table of
contents or search, and check each candidate's activity, license, bundle cost,
and maintenance before adopting it.

Each topic note lists the additional sources it used, including official blogs
and release notes.

## Adjacent topics not covered yet

These are deliberate follow-ups rather than hidden gaps:

- [Vite](https://vite.dev/) and build/optimization details (Vue and Nuxt use Vite by default)
- JavaScript and TypeScript language fundamentals; MDN and the TypeScript docs
- Browser platform: HTML/CSS, DOM, Web APIs, accessibility, security, performance
- Unit and component testing (Vitest, Vue Test Utils) beyond browser automation
- Nuxt UI and other component libraries
- Back-end frameworks, databases, authentication, and deployment
- Deeper coverage of Anime.js, Mermaid, Icones, and browser automation APIs

# Nuxt UI: Theme Studio, Ask, and agent tooling

> Last verified: 2026-12-17 · Applies to: Nuxt UI v4 and its official website · Status: verified
> Sources: [Theme Studio](https://ui.nuxt.com/theme), [Studio source](https://github.com/nuxt/ui/blob/v4/docs/app/pages/theme.vue), [Design System](https://ui.nuxt.com/docs/getting-started/theme/design-system), [Skills](https://ui.nuxt.com/docs/getting-started/ai/skills), [MCP](https://ui.nuxt.com/docs/getting-started/ai/mcp), [llms.txt](https://ui.nuxt.com/llms.txt)

Use [the main Nuxt UI note](nuxt-ui.md) for installation and component basics.
The package, documentation site, and skill can update independently. Verify
component APIs against the project's installed version.

## Theme Studio: design in the browser, commit the theme in code

1. Open [Theme Studio](https://ui.nuxt.com/theme). Start with a preset or set
   colors, typography, icons, radius, and component defaults. Check both light
   and dark modes in the component grid and a preview close to the target app.
2. Use **Export** to capture what changed. Treat the output as a starting point:
   put palette and font tokens in Tailwind's CSS `@theme`, semantic color
   mappings and global component overrides in `app.config.ts` for Nuxt (or
   the `@nuxt/ui/vite` plugin's `ui` options for Vue), and CSS variable overrides
   where appropriate. Use per-instance `ui`/`class` for local exceptions.
3. Review the diff and test contrast, focus, disabled states, and responsive
   layouts in the real app. The studio preview isn't a substitute for that.

## Official usage skill: conventions and component selection

The [published skill index](https://ui.nuxt.com/.well-known/skills/index.json)
lists one official `nuxt-ui` skill. Read its [entry point](https://ui.nuxt.com/.well-known/skills/nuxt-ui/SKILL.md)
and only the references relevant to the task: design system for branding,
component selection for choosing an overlay or input, and recipes for forms,
tables, navigation, or layouts. For theme slot names, check the installed
project's generated theme files (`.nuxt/ui/` for Nuxt or
`node_modules/.nuxt-ui/ui/` for Vue).

The upstream [installation guide](https://ui.nuxt.com/docs/getting-started/ai/skills)
documents `npx skills add nuxt/ui` for supported clients. Reading the public
skill doesn't require installing it. Check client support separately.

## Browser Ask vs. terminal access

- **Ask** is the site’s interactive chat. The site home and Theme Studio show
  the button on desktop. Use that UI for natural-language help while designing.
  A user-provided browser capture showed a complete SSE-style response:
  composable search and documentation lookup, then streamed answer text and
  a `[DONE]` marker. That confirms the browser flow worked in that capture.
- **The browser chat route is not the public integration.** A plain terminal
  POST with an empty JSON body to the site's `/api/ai` returned HTTP 403.
  The successful browser request included a human-verification header. The
  requests also differed in other ways, so this doesn't isolate the exact
  reason for the 403. Don't replay or store browser verification values or
  rely on this internal route from scripts.
- **MCP is the supported programmatic integration.** Connect a Streamable HTTP
  MCP client to `https://ui.nuxt.com/mcp`. A plain GET returned HTTP 405;
  a JSON-RPC `initialize` POST with the appropriate MCP headers returned HTTP
  200. MCP provides component, composable, icon, template, and docs lookup;
  it is not the same as the browser chatbot. Prefer `get-component-metadata`
  for props/slots/events, and targeted `get-component` sections for examples
  or themes.
- **No MCP client?** Fetch [llms.txt](https://ui.nuxt.com/llms.txt) for the
  documentation index and follow its raw Markdown links (e.g.
  [Button](https://ui.nuxt.com/raw/docs/components/button.md)). This is simpler
  than fetching the whole corpus or calling the chat backend.

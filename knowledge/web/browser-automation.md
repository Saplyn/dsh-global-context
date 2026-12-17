# Browser automation and E2E testing

> Last verified: 2026-12-17 · Applies to: Playwright 1.66.0 and Puppeteer 26.2.0 · Status: verified
> Sources: [Playwright docs](https://playwright.dev/docs/intro), [Playwright locators](https://playwright.dev/docs/locators), [Playwright best practices](https://playwright.dev/docs/best-practices), [Puppeteer docs](https://pptr.dev/), [What is Puppeteer?](https://pptr.dev/guides/what-is-puppeteer), [Puppeteer supported browsers](https://pptr.dev/supported-browsers)

Both libraries drive a real browser. Playwright includes a test runner and
cross-browser support; Puppeteer is a browser-automation library with its own
focus. Use Playwright for end-to-end test suites; use Puppeteer for
Chrome-centric automation, screenshots, PDFs, scraping, or browser-specific
performance work. For fast unit/component tests, use Vitest with Vue Test
Utils instead; see [testing.md](testing.md).

## Playwright

- Cross-browser: Chromium, Firefox, and WebKit.
- Built-in test runner, parallel projects, fixtures, retries, sharding,
  reporters, tracing, and web-first assertions.
- Auto-waiting for locator actions and assertions; usable in UI mode or headed
  mode for debugging.
- APIs for network mocking, authentication state, browser contexts,
  screenshots, video, clock control, and component testing.

```ts
import { test, expect } from '@playwright/test'

test('adds a todo', async ({ page }) => {
  await page.goto('/')
  await page.getByLabel('New todo').fill('Buy milk')
  await page.getByRole('button', { name: 'Add' }).click()
  await expect(page.getByText('Buy milk')).toBeVisible()
})
```

## Convenience commands

```bash
npm init playwright@latest
npx playwright install --with-deps
npx playwright test
npx playwright test --ui
npx playwright test --trace on
```

## Puppeteer

- A high-level API to control Chrome or Firefox over the DevTools Protocol or
  WebDriver BiDi; headless by default, headful when configured.
- `puppeteer` downloads a browser; `puppeteer-core` uses a browser you already
  have and does not download Chromium.
- Not a complete test runner. Pair it with `node:test`, Jest, or another runner
  if you need test organization, fixtures, and assertions.
- Useful for form automation, Chrome extensions, screenshots, PDF generation,
  performance traces, and crawling/rendering tasks.

```js
import puppeteer from 'puppeteer'

const browser = await puppeteer.launch()
try {
  const page = await browser.newPage()
  await page.goto('https://example.com')
  await page.screenshot({ path: 'example.png' })
  // page.pdf() is available for Chromium headless; use page.pdf(...) for PDFs.
} finally {
  await browser.close()
}
```

- Prefer `page.locator()` and ARIA/text-based selectors such as
  `::-p-aria(...)` / `::-p-text(...)` over CSS selectors tied to layout.
- Use `puppeteer-core` when the application manages Chrome for Testing, a
  system browser, or an explicit browser version.

## Choose

| Need | Choice |
|---|---|
| Cross-browser E2E with a maintained test runner | Playwright |
| Chrome/Chromium-centric automation, screenshots, PDFs | Puppeteer |
| Browser-specific extension or CDP-level work | Puppeteer |
| Test fixtures, tracing, retries, and sharding out of the box | Playwright |
| Existing Jest/Node test infrastructure with a custom driver | Puppeteer |

## Shared best practices

- Test user-visible behavior through accessible locators: role, label,
  placeholder, visible text, then test IDs as a last resort.
- Do not use arbitrary sleeps. Wait for a UI state or an explicit event;
  Playwright's assertions and locators already auto-wait.
- Isolate tests with fresh browser contexts. Do not depend on cookies,
  localStorage, or database state left by another test.
- Create unique test data and clean it up, or use an isolated test environment.
- For authentication, switch to storing and reusing storage state (cookies +
  localStorage) instead of logging in through the UI in every test.
- Mock external services at the network boundary when the service is not under
  test. Do not mock the UI behavior you are trying to verify.
- Use traces, screenshots, and video on failure to debug; keep them out of the
  normal happy path if they slow the suite too much.
- Treat retries as a diagnostic tool, not the fix for flaky tests. Find the
  race, the uncontrolled clock, or the shared state.
- Run against the same browser versions in CI locally where possible. Install
  browser binaries explicitly with Playwright.
- Do not commit credentials or use automation against third-party systems in
  violation of their terms. Handle personal data carefully in traces and
  screenshots.

## Sources

- [Playwright Documentation](https://playwright.dev/docs/intro)
- [Playwright locators](https://playwright.dev/docs/locators) and [best practices](https://playwright.dev/docs/best-practices)
- [Playwright test runner](https://playwright.dev/docs/running-tests)
- [Puppeteer documentation](https://pptr.dev/) — [What is Puppeteer?](https://pptr.dev/guides/what-is-puppeteer), [getting started](https://pptr.dev/guides/getting-started), [supported browsers](https://pptr.dev/supported-browsers)

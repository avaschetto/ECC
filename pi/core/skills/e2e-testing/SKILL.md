---
name: e2e-testing
description: Playwright E2E testing patterns, Page Object Model, configuration, CI/CD integration, artifact management, and flaky test strategies. Use when writing Playwright tests, structuring page objects, or fixing flaky E2E runs in CI.
metadata:
  origin: ECC
---

# E2E Testing Patterns

Comprehensive Playwright patterns for building stable, fast, and maintainable E2E test suites.

## Test File Organization

```
tests/
├── e2e/
│   ├── auth/
│   │   ├── login.spec.ts
│   │   ├── logout.spec.ts
│   │   └── register.spec.ts
│   ├── features/
│   │   ├── browse.spec.ts
│   │   ├── search.spec.ts
│   │   └── create.spec.ts
│   └── api/
│       └── endpoints.spec.ts
├── fixtures/
│   ├── auth.ts
│   └── data.ts
└── playwright.config.ts
```

## Page Object Model (POM)

```typescript
import { type Page, type Locator, expect } from '@playwright/test'

export class ItemsPage {
  readonly page: Page
  readonly searchInput: Locator
  readonly itemCards: Locator
  readonly createButton: Locator

  constructor(page: Page) {
    this.page = page
    this.searchInput = page.locator('[data-testid="search-input"]')
    this.itemCards = page.locator('[data-testid="item-card"]')
    this.createButton = page.locator('[data-testid="create-btn"]')
  }

  async goto() {
    await this.page.goto('/items')
    await expect(this.searchInput).toBeVisible()
  }

  async search(query: string) {
    // Register the wait BEFORE the action that triggers the request,
    // otherwise a fast response is missed and the test hangs until timeout.
    // Parse the URL: URLSearchParams encodes spaces as '+', so a substring match can miss.
    const response = this.page.waitForResponse(resp => {
      const u = new URL(resp.url())
      return u.pathname.endsWith('/api/search') && u.searchParams.get('q') === query
    })
    await this.searchInput.fill(query)
    await response
  }

  async getItemCount() {
    return await this.itemCards.count()
  }
}
```

Do not use `waitForLoadState('networkidle')` as a stabilizer: the Playwright docs discourage it for testing (pages with polling, analytics, or websockets never go idle; others go idle before rendering). Wait for what the user would see with a web-first assertion.

## Test Structure

```typescript
import { test, expect } from '@playwright/test'
import { ItemsPage } from '../../pages/ItemsPage'

test.describe('Item Search', () => {
  let itemsPage: ItemsPage

  test.beforeEach(async ({ page }) => {
    itemsPage = new ItemsPage(page)
    await itemsPage.goto()
  })

  test('should search by keyword', async ({ page }) => {
    await itemsPage.search('test')

    // Web-first assertion: retries until true. A one-shot count() does not retry.
    await expect(itemsPage.itemCards).not.toHaveCount(0)

    await expect(itemsPage.itemCards.first()).toContainText(/test/i)
    await page.screenshot({ path: 'artifacts/search-results.png' })
  })

  test('should handle no results', async ({ page }) => {
    await itemsPage.search('xyznonexistent123')

    await expect(page.locator('[data-testid="no-results"]')).toBeVisible()
    await expect(itemsPage.itemCards).toHaveCount(0)
  })
})
```

## Playwright Configuration

```typescript
import { defineConfig, devices } from '@playwright/test'

const baseURL = process.env.BASE_URL || 'http://localhost:3000'
const isLocal = ['localhost', '127.0.0.1', '[::1]'].includes(new URL(baseURL).hostname)

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [
    ['html', { outputFolder: 'playwright-report' }],
    ['junit', { outputFile: 'playwright-results.xml' }],
    ['json', { outputFile: 'playwright-results.json' }]
  ],
  use: {
    baseURL,
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    actionTimeout: 10000,
    navigationTimeout: 30000,
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'mobile-chrome', use: { ...devices['Pixel 5'] } },
  ],
  // Start the local dev server only when testing locally; when BASE_URL points
  // to a deployed environment there is nothing to start or wait for.
  webServer: isLocal
    ? {
        command: 'npm run dev',
        url: baseURL,
        reuseExistingServer: !process.env.CI,
        timeout: 120000,
      }
    : undefined,
})
```

## Flaky Test Patterns

### Quarantine

```typescript
test('flaky: complex search', async ({ page }) => {
  test.fixme(true, 'Flaky - Issue #123')
  // test code...
})

test('conditional skip', async ({ page }) => {
  test.skip(!!process.env.CI, 'Flaky in CI - Issue #123')
  // test code...
})
```

### Identify Flakiness

```bash
npx --no-install playwright test tests/search.spec.ts --repeat-each=10
npx --no-install playwright test tests/search.spec.ts --retries=3
```

### Common Causes & Fixes

**Race conditions:**
```typescript
// Bad: one-shot read, no retry
expect(await page.locator('[data-testid="status"]').textContent()).toBe('Saved')

// Good: web-first assertion retries until it holds
await expect(page.locator('[data-testid="status"]')).toHaveText('Saved')
```

Actions auto-wait for the element (attached, visible, stable, enabled) both as `page.click(selector)` and `locator.click()`; locators are preferred because they re-resolve on every use and compose.

**Network timing:**
```typescript
// Bad: arbitrary timeout
await page.waitForTimeout(5000)

// Good: wait for specific condition, registered before the action that triggers it
const response = page.waitForResponse(resp => resp.url().includes('/api/data'))
await page.locator('[data-testid="refresh"]').click()
await response
```

**Animation timing:**
```typescript
// Bad: force skips the actionability checks, so the click can land mid-animation
await page.locator('[data-testid="menu-item"]').click({ force: true })

// Good: locator actions wait for the element to be visible and stable (not animating)
await page.locator('[data-testid="menu-item"]').click()
```

## Artifact Management

### Screenshots

```typescript
await page.screenshot({ path: 'artifacts/after-login.png' })
await page.screenshot({ path: 'artifacts/full-page.png', fullPage: true })
await page.locator('[data-testid="chart"]').screenshot({ path: 'artifacts/chart.png' })
```

### Traces

In the test runner, set `use: { trace: 'on-first-retry' }` (or `'retain-on-failure'`). Outside the runner, record a Playwright trace on the browser context (`browser.startTracing` is a Chromium-only performance trace, not a Playwright trace):

```typescript
const context = await browser.newContext()
await context.tracing.start({ screenshots: true, snapshots: true })
const page = await context.newPage()
// ... test actions ...
await context.tracing.stop({ path: 'artifacts/trace.zip' })   // npx --no-install playwright show-trace artifacts/trace.zip
```

A trace records the network log **including request headers and cookies**, and the HTML report embeds traces, screenshots, and videos. Treat them as sensitive: produce them with test accounts and test data, do not commit `test-results/` or `playwright-report/`, and keep CI artifact retention short — anyone who can download them can replay the session cookies until they expire.

### Video

```typescript
// In playwright.config.ts — videos are written to outputDir (default test-results/)
use: {
  video: 'retain-on-failure',
}
```

In library mode, video is a context option: `browser.newContext({ recordVideo: { dir: 'artifacts/videos/' } })`.

## CI/CD Integration

```yaml
# .github/workflows/e2e.yml
name: E2E Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx --no-install playwright install --with-deps
      - run: npx --no-install playwright test
        env:
          BASE_URL: ${{ vars.STAGING_URL }}
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 3   # the report embeds traces with session cookies
```

## Test Report Template

```markdown
# E2E Test Report

**Date:** YYYY-MM-DD HH:MM
**Duration:** Xm Ys
**Status:** PASSING / FAILING

## Summary
- Total: X | Passed: Y (Z%) | Failed: A | Flaky: B | Skipped: C

## Failed Tests

### test-name
**File:** `tests/e2e/feature.spec.ts:45`
**Error:** Expected element to be visible
**Screenshot:** artifacts/failed.png
**Recommended Fix:** [description]

## Artifacts
- HTML Report: playwright-report/index.html
- Screenshots: artifacts/*.png
- Videos: artifacts/videos/*.webm
- Traces: artifacts/*.zip
```

## Wallet / Web3 Testing

```typescript
test('wallet connection', async ({ page, context }) => {
  // Mock wallet provider
  await context.addInitScript(() => {
    window.ethereum = {
      isMetaMask: true,
      request: async ({ method }) => {
        if (method === 'eth_requestAccounts')
          return ['0x1234567890123456789012345678901234567890']
        if (method === 'eth_chainId') return '0x1'
      }
    }
  })

  await page.goto('/')
  await page.locator('[data-testid="connect-wallet"]').click()
  await expect(page.locator('[data-testid="wallet-address"]')).toContainText('0x1234')
})
```

## Financial / Critical Flow Testing

```typescript
// Guard on the actual target (baseURL), not on NODE_ENV: NODE_ENV describes the
// machine running the tests, not the environment being hit. Allow-list exact hosts
// wired to sandbox providers and require an explicit opt-in.
const SANDBOX_HOSTS = new Set(['localhost', 'staging.example.test'])

test('trade execution', async ({ page, baseURL }) => {
  test.skip(
    !baseURL || !SANDBOX_HOSTS.has(new URL(baseURL).hostname) || process.env.E2E_ALLOW_SIDE_EFFECTS !== '1',
    'Real-money flow: needs an allow-listed sandbox target and E2E_ALLOW_SIDE_EFFECTS=1',
  )

  await page.goto('/markets/test-market')
  await page.locator('[data-testid="position-yes"]').click()
  await page.locator('[data-testid="trade-amount"]').fill('1.0')

  // Verify preview
  const preview = page.locator('[data-testid="trade-preview"]')
  await expect(preview).toContainText('1.0')

  // Confirm and wait for blockchain — register the wait before the click
  const trade = page.waitForResponse(
    resp => resp.url().includes('/api/trade') && resp.status() === 200,
    { timeout: 30000 }
  )
  await page.locator('[data-testid="confirm-trade"]').click()
  await trade

  await expect(page.locator('[data-testid="trade-success"]')).toBeVisible()
})
```

# Knowit Suite

Knowit Suite – fast Playwright tests for website quality. Configure the base URL in `.env` and the paths you care about in `knowit-suite.config.js`.

All tests are written with [Playwright](https://playwright.dev/).

## Contents

- [Tests](#tests)
- [Structure](#structure)
  - [Adding the suite to a project](#adding-the-suite-to-a-project)
  - [Project settings](#project-settings)
- [Requirements](#requirements)
- [Running](#running)
  - [Tips](#tips)
- [URLs](#urls)
- [Adding new tests](#adding-new-tests)
- [Changelog](#changelog)

## Tests

Currently, the suite includes the following tests.

- Accessibility `accessibility.spec.js` with [AXE](https://npmjs.org/@axe-core/playwright): WCAG A and AA plus axe's best-practice rules by default; `axeTags` changes the list.
- Regression `regression.spec.js` compares screenshots using Playwright's [Visual Comparison](https://playwright.dev/docs/test-snapshots).
- Mobile regression `regression-mobile.spec.js` takes mobile screenshots (320px wide), also with the menu open when `menuToggleSelector` is set, and fails if the page scrolls sideways (WCAG 1.4.10 Reflow).
- Errors `errors.spec.js` checks for JavaScript console errors, uncaught exceptions and broken images (also lazy-loaded ones).
- Lighthouse `lighthouse.spec.js` audits `lighthouseUrls` on mobile (median of 3 runs) against `lighthouseThresholds`. Thresholds never change by themselves; when scores clearly exceed them, the test suggests stricter values.

## Structure

Projects install the suite from GitHub, and an npm script copies its `knowit-suite/` folder into the project. Everything under `knowit-suite/` comes from the suite; project-specific things live next to it.

```
playwright.config.js   re-exports knowit-suite/playwright.config.js
knowit-suite.config.js project settings: URLs, spinners, axe excludes, menu toggle…
knowit-suite/          copied from the suite on npm install (gitignored)
tests/                 project's own tests
helpers/               project's own helpers
snapshots/             screenshots (kept out of knowit-suite/)
```

### Adding the suite to a project

In the project's test folder (needs `"type": "module"` in `package.json`):

```bash
npm i -D github:knowit-experience-finland/knowit-suite#v2.2.0
```

```json
"scripts": {
  "postinstall": "knowit-suite sync"
}
```

Add `knowit-suite/` to `.gitignore` and run `npm install`. The `postinstall` script replaces the `knowit-suite/` folder with the installed version on every plain `npm install`. Adding or updating the package with `npm install <package>` doesn't run it, so run `npm install` (or `npx knowit-suite sync`) afterwards.

To update, change the tag in `package.json` and run `npm install`. During development a branch name works instead of a tag; `npm update knowit-suite` then pulls its newest commit.

Never edit files in `knowit-suite/` inside a project: the next `npm install` replaces them. Change the suite instead, or use the settings below.

### Project settings

All settings in `knowit-suite.config.js` are optional; see `SuiteConfig` in `knowit-suite/config.js`.

```js
/** @type {import('./knowit-suite/config.js').SuiteConfig} */
export default {
  urls: { '': ['/', '/contact/'], test: [], production: [] },
  mobileUrls: { '': ['/'] },
  lighthouseUrls: { '': ['/'] },
  lighthouseThresholds: {
    performance: 50,
    accessibility: 90,
    'best-practices': 90,
    seo: 90,
  },
  menuToggleSelector: '.menu-toggle',
  spinnerSelectors: ['.loading-spinner'],
  axeExclude: ['iframe'],
  axeTags: ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22a', 'wcag22aa'],
  maxDiffPixels: 50,
  screenshotCss: ['./helpers/screenshot.css'],
  consent: 'deny',
  blockAnalytics: ['stats.example.com'],
  allowedEmbeds: ['challenges.cloudflare.com'],
  playwright: { globalSetup: './helpers/global-setup.js' },
};
```

`axeExclude` adds to the elements the hosting injects, which are always left out of the scan: Seravo's shadow notice (`#shadow-indicator`).

Tests don't count as visitors in analytics by default:

- `consent`: the Cookiebot stub denies consent (`'deny'`, default) or gives it (`'grant'`), e.g. for testing tracking scripts. With consent denied, third-party iframes (YouTube, maps, social media) get an empty page, as Cookiebot holds them back from real visitors without consent.
- `allowedEmbeds`: domains whose iframes still load when consent is denied, for embeds that don't need consent (e.g. `challenges.cloudflare.com` for Turnstile).
- `blockAnalytics`: requests to common analytics services (Google Tag Manager, Google Analytics, Matomo Cloud, Hotjar, Microsoft Clarity) get an empty response, as do standard analytics paths on any domain (`/gtm.js`, `/gtag/js`, `/g/collect`, `matomo.js`/`.php`), which covers server-side Tag Manager and self-hosted Matomo. Give a list to block extra domains too, or `false` to allow them.

- `lighthouseConsent`: Lighthouse audits the site with its real cookie banner, which is answered before each audit like `consent` says. Without an answer, where the tests run decides the score: e.g. Cookiebot loads tracking without consent outside the EU if its region rules allow it. The default answers Cookiebot and skips pages without it. For another consent tool, give your own step, e.g. `async ({ page, consent }) => page.click(consent === 'grant' ? '#accept-all' : '#reject-all')`, or `null` for sites without a banner, which saves a page load per audit.

Neither stops analytics sent from the server. Screenshots can differ from runs with consent given, e.g. placeholders instead of embeds.

`lighthouseSkipAudits` leaves Lighthouse audits out of the scores, by [audit ID](https://github.com/GoogleChrome/lighthouse/tree/main/core/audits). When `URL_CATEGORY` is set to `test` or `staging`, the default skips `is-crawlable`: those sites are usually blocked from search engines on purpose (`noindex`) and would lose SEO points for it. Other categories, e.g. `production`, keep the audit, as do runs without `URL_CATEGORY`, so a site launched with search engines still blocked loses about a third of its SEO score; set the `seo` threshold high enough (e.g. 90) for that to fail. A list replaces the default, e.g. `[]` to check crawlability everywhere.

`maxDiffPixels` is how many pixels a screenshot may differ from its baseline (default 50). Rendering noise on stable pages is typically 0, so keep it low; hide elements that render differently on each load with `screenshotCss` instead of raising it. `menuMaxDiffPixels` sets the limit for the mobile menu screenshot only, for menus whose text renders slightly differently on each load.

`axeTags` replaces the whole default list, so a project that sets it doesn't get later changes to the default.

`playwright` overrides the shared Playwright config (`use` and `expect.toHaveScreenshot` are merged, the rest replaced).

#### Extending without editing the suite

From lightest to heaviest; the lighter the mechanism, the longer a project keeps getting suite updates.

**Hooks** run project-specific steps inside the shared tests:

```js
hooks: {
  // After the page has loaded (and settled), in every shared page test
  afterLoad: async ({ page, url }) => {},
  // Right before each screenshot, e.g. close a popup
  beforeScreenshot: async ({ page }) => {
    await page.locator('.newsletter-popup .close').click();
  },
},
```

**Turning shared tests off**: `regression`, `regression-mobile`, `accessibility`, `errors` or `lighthouse`. An unknown name fails at start.

```js
disable: ['lighthouse'],
```

**Fixture overrides** replace the suite's [Playwright fixtures](https://playwright.dev/docs/test-fixtures) of the same name in every shared test, e.g. a different axe setup. Everything else in the suite's fixtures stays up to date:

```js
import AxeBuilder from '@axe-core/playwright';

fixtures: {
  makeAxeBuilder: async ({ page }, use) => {
    await use(() => new AxeBuilder({ page }).withTags(['wcag2a', 'wcag2aa']));
  },
},
```

Project tests can use the suite's base test, which stubs Cookiebot and blocks images:

```js
import { test, expect } from '../knowit-suite/helpers/fixtures.js';
```

## Requirements

The shared tests support projects still on Node 18, so dependency versions have upper limits until every project is on Node 22.19 or newer:

| Package            | Node 18      | Node 20 | Node 22.19+  |
| ------------------ | ------------ | ------- | ------------ |
| `@playwright/test` | up to 1.61.x | latest  | latest       |
| `lighthouse`       | 12.x         | 12.x    | 12.x or 13.x |

- `@playwright/test` 1.62 and newer need Node 20. A Node 18 project must pin it, e.g. `"@playwright/test": "~1.61.0"`; otherwise `npm update` installs a version that no longer supports Node 18.
- `lighthouse` 13 needs Node 22.19, so the suite stays on Lighthouse 12 while any project is on Node 18 or 20.
- The suite's own code needs Node 18.16 or newer and ES modules (`"type": "module"`).
- The suite repo's development tools (ESLint, Prettier, Husky) run only in this repo, so they can need a newer Node; see `.nvmrc`.

## Running

```bash
nvm use
npm install
npx playwright test
```

In this repo, run `npm run setup` once after cloning: it installs the browsers and the Git hooks.

If the UI has changed, update snapshots with:

```bash
npx playwright test --update-snapshots
```

### Tips

- Add `--ui` to open actual browser window to debug and see what is happening.
- Want to run only specific test: `npx playwright test accessibility` and only test files matching `accessibility` will be run.
- `--project=mobile` runs only the mobile screenshots, `--project=lighthouse` only Lighthouse.

### Testing specific pages

Use `TEST_URL` to replace all configured desktop, mobile, and Lighthouse URL lists for one run:

```bash
TEST_URL="https://example.com/some-page/" npx playwright test
```

For multiple pages, separate full URLs with commas (spaces around each URL are ignored):

```bash
TEST_URL="https://example.com/, https://example.com/contact/" npx playwright test
```

Every listed page runs through all enabled shared tests: accessibility, console errors, desktop screenshots, mobile screenshots, and Lighthouse. Existing settings, hooks, and matching configured unlock steps still apply. `disable`, test filters, and `--project` still control which tests run. Screenshot tests need baselines as usual.

`TEST_URL` accepts absolute HTTP(S) URLs and works without `BASE_URL`. It overrides URL lists regardless of `URL_CATEGORY`; an empty or whitespace-only value uses the configured lists. Encode literal commas in a URL as `%2C`.

To skip both desktop and mobile regression for the selected pages:

```bash
TEST_URL="https://example.com/some-page/" npx playwright test accessibility errors lighthouse
```

### Testing pages from the sitemap

`URL_CATEGORY=sitemap` adds a sample of the sitemap's pages to the configured ones:

```bash
URL_CATEGORY=sitemap npx playwright test
SITEMAP_LIMIT=200 URL_CATEGORY=sitemap npx playwright test accessibility errors
```

- The sample is 50 pages by default (`sitemapLimit`); `SITEMAP_LIMIT` overrides it, `0` tests all pages. It takes turns between kinds of pages, grouped by URL pattern (e.g. `/news/2024/05/some-title/` and `/news/2023/11/other-title/` are one kind), so 50 pages aren't 50 news articles. Path parts with numbers (dates, magazine issues) count as the same, and the most common kinds go first if there are more kinds than the limit.
- The sitemap pages run in the accessibility and console error tests. Screenshots, desktop and mobile, stay with the configured pages, as every page would need a baseline; `sitemapRegression: true` adds the sitemap pages to them too. Lighthouse uses its own list.
- A page that is both configured and in the sample is tested once. The run starts with e.g. `Sitemap: read 1606 pages, testing 50 (limit 50)`.
- The sitemap is `BASE_URL/sitemap.xml`, or `BASE_URL/sitemap_index.xml` if there is none. Sitemap indexes are followed; only pages on `BASE_URL`'s domain are tested. When sampling, only the first of numbered sitemaps (`post-sitemap2.xml`…) is read.

`sitemap()` puts the sample in any URL list, e.g. a larger one, a custom sitemap, the always-tested `''` category, or Lighthouse:

```js
import { sitemap } from './knowit-suite/helpers/sitemap.js';

export default {
  urls: {
    '': ['/'],
    sitemap: [sitemap({ limit: 100, url: '/page-sitemap.xml' })],
  },
  lighthouseUrls: { '': ['/', sitemap({ limit: 5 })] },
};
```

### Summary

Every run also writes `summary.html` into the HTML report's folder (`playwright-report/` unless the HTML reporter's `outputFolder` or `PLAYWRIGHT_HTML_OUTPUT_DIR` says otherwise), a one-page overview to share e.g. with a client: how many pages were tested, accessibility issues grouped by rule and console errors grouped by message (each with the number of pages and example pages), Lighthouse scores, and other failed tests. A run that fails outside the tests, e.g. when a spec doesn't load or the run times out, is marked failed too, with the reason. The HTML report gets a bar at the top with the totals and a link to the summary, and the summary links back to the report, so publish the whole `playwright-report/` folder. A project that sets its own `reporter` in `playwright` gets it by adding `['./knowit-suite/reporters/summary.js']` after the HTML reporter.

`playwright-report/summary.txt` is the same summary as short plain text, also printed at the end of the run and copied with the summary's Copy as text button, to paste anywhere: chat, tickets, CI. `REPORT_URL` adds a link to the full report.

## URLs

URLs to test are managed in `knowit-suite.config.js`. Paths starting with `/` are prefixed with `BASE_URL`, full URLs are used as is.

A page that needs unlocking first, e.g. a password-protected test page, is given as an object with an `unlock` step. It runs after the page has loaded, in every shared test and before Lighthouse, and returns the unlocked page's response:

```js
const allBlocks = {
  path: '/all-blocks/',
  // E.g. a site that unlocks previews with a cookie
  unlock: async ({ page, url }) => {
    await page
      .context()
      .addCookies([{ name: 'preview', value: process.env.PREVIEW_TOKEN, url }]);
    return page.goto(url);
  },
};

export default {
  urls: { '': ['/', allBlocks] },
  mobileUrls: { '': [allBlocks] },
};
```

Keep passwords in `.env`, not in the config. A test page with every block is a good candidate: one URL covers all of them.

#### WordPress

`knowit-suite/helpers/wordpress.js` has ready-made helpers for WordPress sites. For a page protected with a post password:

```js
import { wpPostPassword } from './knowit-suite/helpers/wordpress.js';

const allBlocks = {
  path: '/all-blocks/',
  unlock: wpPostPassword(process.env.ALL_BLOCKS_PASSWORD),
};
```

The base URL for tests can be changed with `BASE_URL` environment variable, allowing us to test the same paths in multiple environments.

The URL category for tests can be defined with `URL_CATEGORY` environment variable, or a project's default with `urlCategory` in `knowit-suite.config.js`. This affects which URLs are tested in test.

- URLs in empty category `''` are always tested.
- URLs in `'test'` category are tested when the URL category is set to `test` (the default, also used for unknown categories).
- URLs in `'production'` category are tested when the URL category is set to `production`.

Example `.env` snippet:

```ini
BASE_URL="https://knowit.fi"
URL_CATEGORY="test"
```

You can override these on the command line when needed:

```bash
BASE_URL="https://knowit.fi" URL_CATEGORY="production" npx playwright test
```

## Adding new tests

To test new URLs with the shared specs, update `knowit-suite.config.js`. Custom scenarios live in `tests/`; create a new `.spec.js` there when you need something bespoke.

See [Playwright's documentation](https://playwright.dev/docs/writing-tests) for more information on writing tests.

## Changelog

### 2.2.0 – 2026-12-10

- New: `TEST_URL` runs the shared tests on the given pages instead of the configured URL lists, e.g. `TEST_URL="https://example.com/some-page/" npx playwright test`. Works without `BASE_URL`.
- New: `URL_CATEGORY=sitemap` adds a varied sample of the sitemap's pages (`SITEMAP_LIMIT`, default 50) to the accessibility and console error tests; `sitemap()` puts one in any URL list, `sitemapRegression: true` in the screenshots too. Based on Ville Huumo's sitemap scan.
- New: `urlCategory` and `sitemapLimit` settings for a project's default URL category and sitemap sample size; `URL_CATEGORY` and `SITEMAP_LIMIT` override them.
- New: `playwright-report/summary.html`, a one-page overview of each run.
- New: `playwright-report/summary.txt`, the summary as plain text. `REPORT_URL` adds a link to the full report.
- New: `lighthouseSkipAudits` leaves Lighthouse audits out of the scores. When `URL_CATEGORY` is set to `test` or `staging` it skips `is-crawlable` by default, so `noindex` on test sites no longer lowers the SEO score.
- New: the errors test fails on broken images, also lazy-loaded ones and every `srcset` size. Each image URL is checked with a HEAD request, so nothing is downloaded; usually under a second per page, slower with image CDNs that resize on the fly.
- Seravo's notice on shadow (staging) environments is left out of every accessibility scan, as the hosting adds it, not the site.
- Projects that set their own `reporter` in `playwright` don't get the summary until they add `['./knowit-suite/reporters/summary.js']` after the HTML reporter.

### 2.1.0 – 2026-10-27

- New: `lighthouseConsent` answers the site's real cookie banner before each Lighthouse audit, like `consent` says, so scores don't depend on where the tests run. Defaults to answering Cookiebot.
- Projects with Cookiebot and `consent: 'grant'` are now audited with tracking allowed, which can lower performance scores.
- Projects without Cookiebot get an extra page load per audit; `lighthouseConsent: null` turns it off.

### 2.0.0 – 2026-10-22

- Projects install the suite from GitHub and copy `knowit-suite/` into place with `knowit-suite sync` from `postinstall` (gitignored). Settings live in `knowit-suite.config.js`, snapshots in `snapshots/`. Requires `"type": "module"`.
- New: mobile screenshots with menu open, reflow check, Lighthouse thresholds, unlocking protected pages, hooks, `disable`, fixture overrides, axe best-practice rules (`axeTags`).
- Tests deny cookie consent and block analytics and third-party embeds by default, and run with reduced motion.
- Screenshot tolerance is in pixels: `maxDiffPixels` (default 50).
- Fixed: uncaught page errors are now caught.

Upgrading from 1.0: install the suite and add the `postinstall` script (see [Adding the suite to a project](#adding-the-suite-to-a-project)), move URLs from `urls.js` to `knowit-suite.config.js` as paths, remove the copied shared tests and helpers, and regenerate screenshot baselines.

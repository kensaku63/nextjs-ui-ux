# Playwright, axe, Lighthouse Tooling

Last researched: 2026-06-14.

## When to read this file

Next.js App Router の画面検証、アクセシビリティ自動検査、Lighthouse / Lighthouse CI による性能診断を設計、実行、レビューするときに読む。`testing-and-measurement.md`、`accessibility-wcag-apg.md`、`core-web-vitals.md` と併用する。

## Mental model

Playwright、`@axe-core/playwright`、Lighthouse は UX 品質を証明する道具ではなく、壊れた振る舞い、機械的に検出できるアクセシビリティ違反、lab 環境で再現できる性能リスクを早く見つける道具である。

- Playwright は user journey の再現、状態確認、スクリーンショット、trace に使う。locator はユーザーや assistive technology が認識する role/name/label/text を優先する。
- axe は静的 DOM から検出可能な WCAG / ARIA 違反を拾う。keyboard order、focus management、screen reader announcement、認知負荷、文言の分かりやすさは人間が確認する。
- Lighthouse は lab run の性能、アクセシビリティ、SEO、best practices の診断である。Core Web Vitals の最終判断は field p75 / RUM を優先し、Lighthouse score だけで合否にしない。

## Install and setup

### Playwright

公式の初期化は既存 project でも次を使う。

```bash
npm init playwright@latest
```

初期化時は TypeScript / JavaScript、test folder、GitHub Actions workflow、browser install を選ぶ。既存 project に再実行しても既存 test は上書きしない。更新時は `@playwright/test` を更新し、browser binary / OS dependencies も更新する。

```bash
npm install -D @playwright/test@latest
npx playwright install --with-deps
npx playwright --version
```

基本実行は `npx playwright test`、UI mode は `npx playwright test --ui`、report 表示は `npx playwright show-report`。

### @axe-core/playwright

公式 package は `@axe-core/playwright`。Playwright Test と併用する project では dev dependency として入れる。

```bash
npm install -D @axe-core/playwright
```

基本形は `AxeBuilder` に Playwright の `page` を渡して `analyze()` する。package は Playwright page に axe を注入し、frame も扱う。

```ts
import AxeBuilder from '@axe-core/playwright'

const results = await new AxeBuilder({ page }).analyze()
```

### Lighthouse CLI and Lighthouse CI

Lighthouse CLI は Node CLI が自動化向けの入口で、公式 README は global install を示す。Lighthouse 13 系は Node.js 22 以降が必要なので runtime の Node version を先に確認する。

```bash
npm install -g lighthouse
lighthouse https://example.com/
```

project-local で使う場合は dev dependency にして `npx lighthouse` で実行してもよい。CI の継続計測には `@lhci/cli` を使う。

```bash
npm install -D lighthouse @lhci/cli
npx lhci autorun
```

## Playwright practice

### Config for Next.js production build

Next.js App Router の E2E は、可能な限り production build に対して走らせる。`next dev` だけでは hydration、chunking、cache、image optimization、production-only runtime 差分を見落とす。

```ts
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: 'tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: process.env.CI
    ? [['github'], ['html', { open: 'never' }], ['json', { outputFile: 'test-results/playwright.json' }]]
    : [['list'], ['html', { open: 'on-failure' }]],
  use: {
    baseURL: 'http://127.0.0.1:3000',
    trace: 'on-first-retry',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'mobile-chrome', use: { ...devices['Pixel 5'] } },
  ],
  webServer: {
    command: 'npm run build && npm run start',
    url: 'http://127.0.0.1:3000',
    timeout: 120 * 1000,
    reuseExistingServer: !process.env.CI,
  },
})
```

CI で build step を別に持つ場合は `webServer.command` を `npm run start` にし、workflow 側で `npm ci && npm run build && npx playwright test` にする。`webServer.url` と `use.baseURL` を揃え、test 内では `page.goto('/')` のように相対 URL を使う。

### Locators

Playwright 公式は resilient な locator として user-facing attributes を優先し、特に role locator を推奨している。

- Interactive element は `page.getByRole('button', { name: 'Save' })`、`page.getByRole('link', { name: 'Pricing' })` のように role と accessible name を指定する。
- Form control は `getByLabel()` を優先する。placeholder や CSS selector を label 代替にしない。
- Non-interactive text は `getByText()`、画像は `getByAltText()`、明示的な test contract が必要な要素は `getByTestId()` を使う。
- CSS / XPath / `nth()` / `first()` / `last()` は DOM 変更に弱い。使う場合は、なぜ user-facing locator で表せないかを test comment か review に残す。
- Role locator はアクセシビリティ監査の代替ではないが、name/role が壊れた UI を早期に検出できる。

### Fixtures

Playwright Test の fixture は test に必要な環境だけを隔離して渡す仕組みである。共通 login、route setup、axe builder、Page Object、test data seed は fixture 化し、`beforeEach` の巨大化や shared mutable state を避ける。

```ts
import { test as base, expect } from '@playwright/test'
import AxeBuilder from '@axe-core/playwright'

type Fixtures = {
  makeAxeBuilder: () => AxeBuilder
}

export const test = base.extend<Fixtures>({
  makeAxeBuilder: async ({ page }, use) => {
    await use(() => new AxeBuilder({ page }))
  },
})

export { expect }
```

### Trace, screenshot, viewport, reduced motion

- CI trace は `trace: 'on-first-retry'` が基本。`trace: 'on'` は重く、常時 gate にしない。retry を使わないが失敗時だけ残したい場合は `retain-on-failure` を検討する。
- trace は `npx playwright show-trace path/to/trace.zip` で開く。`trace.playwright.dev` は browser 内で処理し外部送信しないと公式 docs に記載されているが、機密 URL、token、user data を含む trace は public artifact にしない。
- screenshot は `page.screenshot({ path })`、full page は `fullPage: true`、要素単位は `locator.screenshot({ path })`。visual regression の baseline は OS、browser、font、device scale factor を CI と揃える。
- viewport は config の `use.viewport`、project の device preset、または `test.use({ viewport })` で明示する。device preset を spread した後に `viewport` を上書きする。
- reduced motion は `page.emulateMedia({ reducedMotion: 'reduce' })` または project/use option で扱う。UI review では animation を止めた状態、dark mode、mobile viewport を別 project か test block に分けて確認する。

## @axe-core/playwright practice

### Recommended scan pattern

重要 flow の状態ごとに、page 全体と変更範囲の両方を scan する。dialog、popover、stepper、form error、toast、loading 後の状態は表示してから scan する。

```ts
import { test, expect } from './fixtures'

test('checkout form has no automated a11y violations', async ({ page, makeAxeBuilder }) => {
  await page.goto('/checkout')

  const results = await makeAxeBuilder()
    .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'])
    .include('main')
    .analyze()

  expect(results.violations).toEqual([])
})
```

標準 tag は `wcag2a`、`wcag2aa`、`wcag21a`、`wcag21aa`。WCAG 2.2 AA を baseline にする project では、現在の axe-core が提供する tag / rule coverage を確認して `wcag22aa` などを追加する。tag 追加で既存違反が増える場合は、build を突然赤にせず burndown と owner を置く。

### Include, exclude, disableRules

- `include()` は `main`、`form`、`nav`、dialog container など変更範囲を絞るために使う。page 全体 scan だけに頼らない。
- `exclude()` は third-party iframe、広告、既知の外部 widget など、修正責任が直接ない範囲を一時的に外すために使う。
- `disableRules()` は最後の手段。rule を無効化する場合は violation id、理由、owner、期限、issue URL、ユーザー影響を記録する。
- `options()` は `axe.run` options を上書きし、`withTags()` や `withRules()` などを上書きしうるため、共通 helper で乱用しない。
- `setLegacyMode()` は公式 README が last resort としている。blank page aggregation が環境上どうしても使えない場合だけ検討し、cross-origin frame testing の制約を明記する。

### Reporting

失敗時は `results.violations` の `id`、`impact`、`help`、`nodes[].target`、`nodes[].html` を artifact に残す。PR comment では機械出力を丸ごと貼らず、ユーザー影響と修正方針を要約する。

## Lighthouse practice

### CLI execution

単発診断は production build を起動して、localhost または preview URL に対して実行する。

```bash
npm run build
npm run start
lighthouse http://127.0.0.1:3000/ --output=json --output=html --output-path=./artifacts/lighthouse/home
```

JSON のみ stdout に出す場合は `--output=json`。file に保存する場合は `--output-path=./report.json` を指定する。複数 output を指定すると、`--output-path=./home` から `home.report.json` と `home.report.html` のように標準拡張子付きで保存される。

よく使う flags:

- `--only-categories=performance,accessibility,seo,best-practices`: 対象 category を絞る。
- `--preset=desktop`: desktop config で走らせる。mobile が既定の前提で結果を読む。
- `--config-path=./lighthouse.config.js`: custom config を使う。
- `--chrome-flags="--headless"`: headless Chrome を明示する。container で `--no-sandbox` が必要な場合は security trade-off を記録する。

custom config は `extends: 'lighthouse:default'` で既定 config を拡張するのが公式推奨。

```js
export default {
  extends: 'lighthouse:default',
  settings: {
    onlyCategories: ['performance', 'accessibility'],
    skipAudits: ['redirects-http'],
  },
}
```

### Lighthouse CI

継続運用は `lhci autorun` を基本にする。`autorun` は config に応じて `collect`、`assert`、`upload` を実行する。

```js
module.exports = {
  ci: {
    collect: {
      url: ['http://127.0.0.1:3000/', 'http://127.0.0.1:3000/pricing'],
      startServerCommand: 'npm run start',
      startServerReadyPattern: 'ready|started|listening',
      startServerReadyTimeout: 120000,
      numberOfRuns: 3,
      settings: {
        onlyCategories: ['performance', 'accessibility', 'best-practices', 'seo'],
      },
    },
    assert: {
      preset: 'lighthouse:recommended',
      assertions: {
        'categories:performance': ['warn', { minScore: 0.8 }],
      },
    },
    upload: {
      target: 'filesystem',
      outputDir: './artifacts/lhci',
    },
  },
}
```

Next.js の server-rendered / dynamic app は `staticDistDir` ではなく `startServerCommand` と `url` を使う。static export のみ `staticDistDir` を検討する。LHCI の `numberOfRuns` 既定は 3 で、測定揺れを抑えるために維持する。

temporary public storage は report URL が一時的に public になる。社内画面、未公開画面、顧客データ、token 付き URL では使わず、`filesystem` または private LHCI server を使う。

### Score interpretation

- Lighthouse Result JSON の category score は 0-1。audit の `score` は `null` のことがあり、`scoreDisplayMode` が `manual`、`informative`、`notApplicable`、`error` の場合は点数として読まない。
- Performance score は複数 metric の weighted average。1 点の上下に過剰反応せず、LCP、TBT、CLS、Speed Index など個別 audit と trace を見る。
- Lighthouse は load-only lab run であり、INP を直接評価しない。interaction responsiveness は RUM の INP、Playwright trace、Chrome DevTools Performance で補う。
- アクセシビリティ score 100 は WCAG 準拠を意味しない。manual audit 項目と keyboard / screen reader 手順を残す。
- CI gate は新規 project で厳しくしすぎない。最初は report 収集と warn、baseline が安定してから minScore / assertion を増やす。

## What automation cannot detect

- UX: 情報設計の迷い、ユーザーの語彙とのズレ、信頼感、brand fit、copy の理解、価格や legal 表示の納得感、業務ドメインの正しさ。
- Accessibility: keyboard path の自然さ、focus の文脈、screen reader announcement の分かりやすさ、Label in Name の実運用、認知負荷、音声入力、拡大表示での実タスク完了。
- Performance: field p75、INP の実 interaction、端末性能差、長時間 session の memory / CPU、third-party script の実配信揺れ、route transition 後の体感遅延。
- Visual: design intent、hierarchy、spacing の意味、locale / long text / user-generated content の破綻、dark mode の印象。

## Anti-patterns

- `next dev` にだけ E2E / Lighthouse を当てて production build を見ない。
- `page.locator('.btn-primary').nth(2)` や XPath を標準 locator にする。
- `waitForTimeout()` で flaky test を隠す。
- trace / screenshot / Lighthouse report に認証済み顧客データを含めて public artifact に上げる。
- axe violation を `exclude()` / `disableRules()` で理由なく消す。
- `axe` や Lighthouse accessibility score が 100 だから手動 keyboard / screen reader 確認を省く。
- Lighthouse score の一点だけで performance regression / improvement を断定する。
- `--no-sandbox` を container のおまじないとして入れ、security trade-off を記録しない。
- LHCI の temporary public storage を非公開 product に使う。
- baseline が不安定な visual screenshot を gate にし、animation、time、font、network、live data を固定しない。

## Official sources

Checked on 2026-06-14.

- Playwright installation: https://playwright.dev/docs/intro
- Playwright configuration: https://playwright.dev/docs/test-configuration
- Playwright web server: https://playwright.dev/docs/test-webserver
- Playwright locators: https://playwright.dev/docs/locators
- Playwright fixtures: https://playwright.dev/docs/test-fixtures
- Playwright reporters: https://playwright.dev/docs/test-reporters
- Playwright trace viewer: https://playwright.dev/docs/trace-viewer
- Playwright screenshots: https://playwright.dev/docs/screenshots
- Playwright emulation: https://playwright.dev/docs/emulation
- `@axe-core/playwright` package README: https://www.npmjs.com/package/@axe-core/playwright
- axe-core context include/exclude docs: https://github.com/dequelabs/axe-core/blob/develop/doc/context.md
- Lighthouse README / CLI: https://github.com/GoogleChrome/lighthouse#using-the-node-cli
- Lighthouse configuration: https://github.com/GoogleChrome/lighthouse/blob/main/docs/configuration.md
- Lighthouse result object: https://github.com/GoogleChrome/lighthouse/blob/main/docs/understanding-results.md
- Lighthouse CI getting started: https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/getting-started.md
- Lighthouse CI configuration: https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md

## Package versions checked

Checked via npm registry on 2026-06-14:

- `@playwright/test`: 1.60.0
- `@axe-core/playwright`: 4.11.3
- `lighthouse`: 13.4.0
- `@lhci/cli`: 0.15.1

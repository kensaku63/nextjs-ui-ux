# Testing and Measurement

## When to read this file

Next.js の UI/UX 改善を実装、レビュー、リリース判定するときに読む。特に、見た目変更、フォーム、ナビゲーション、Radix/shadcn コンポーネント、レスポンシブ調整、計測タグ、A/B test、Core Web Vitals 改善を扱う場合は、実装前に検証計画を決めてからコードを書く。

## Expert mental model

UI 品質は1つのテストでは証明できない。実装エージェントは、次の層を組み合わせて「壊れていない」「使える」「測れる」「改善したと言える」を分けて確認する。

- 静的検証: TypeScript、ESLint、format、依存差分、bundle analysis。壊れた props、不要な Client Component、重い依存を早く見つける。
- Component/state 検証: Storybook、unit/component test、Playwright component test などで loading、empty、error、disabled、validation、long text、dark mode、reduced motion を固定データで見る。
- Playwright E2E: ユーザーが実際に行う重要フローを、role/name/text などユーザー可視の locator で検証する。CSS class や DOM 構造は最後の手段にする。
- Accessibility 検証: axe は検出可能な WCAG 違反の自動スキャンであり、keyboard、focus order、screen reader announcement、認知負荷、copy の理解は人間の確認が必要。
- Visual regression: レイアウト崩れ、意図しない spacing、overflow、z-index、responsive regression を捕まえる。baseline 更新は「差分の承認」であり、自動更新ではない。
- Performance 測定: Lighthouse や Playwright trace は lab signal、`useReportWebVitals` や RUM は field signal。Core Web Vitals は p75 を mobile と desktop で分けて見る。
- Analytics/experiment: event taxonomy、success metric、guardrail metric、privacy/consent、rollout plan がない UI 変更は、効果測定できない。

## Decision rules

- 重要フローから逆算する。PR ごとに「対象 user task」「期待結果」「失敗時の user impact」「検証コマンド」を書けない変更は、実装前に仕様を詰める。
- Playwright はページ遷移だけでなく、入力、validation、focus、loading から完了までを1つの user journey として書く。テストは独立させ、localStorage、cookie、DB seed、mock network を共有前提にしない。
- Next.js の E2E は可能な限り production build に対して走らせる。`next dev` でだけ通る hydration、chunking、caching、image optimization の差を避ける。
- locator は `getByRole`、`getByLabel`、`getByText`、`getByTestId` の順で検討する。`data-testid` は user-visible な名前が不安定な icon-only button、virtualized row、analytics-only affordance など、明示的な契約が必要な場所に限定する。
- axe scan は page 全体と変更 component の両方で使う。known violation を除外する場合は、理由、owner、期限、影響範囲を test attachment か issue に残す。
- manual accessibility は最低限、Tab/Shift+Tab、Enter/Space、Escape、arrow keys、focus trap、focus return、visible focus、200% zoom、reduced motion、screen reader name/role/value を見る。
- Visual regression は deterministic state でのみ gate にする。時刻、乱数、広告、外部画像、カーソル、animation、skeleton shimmer、live data は固定、mock、または `stylePath` で隠す。
- responsive screenshot は viewport 幅だけでなく、入力方式と表示条件を分ける。最低でも 360px mobile、390px mobile、768px tablet、1024px desktop、1440px wide、dark mode、reduced motion、必要なら forced colors を確認する。
- Core Web Vitals の current target は LCP 2.5s 以下、INP 200ms 以下、CLS 0.1 以下を p75 で満たすこと。Lighthouse は INP を直接測れないため、TBT を proxy として使い、最終判定は RUM で行う。
- Web Vitals は route、template、device class、connection class、release version、experiment variant で segment できる形で送る。平均値だけで合否を出さない。
- event taxonomy は実装前に固定する。event name、trigger、required properties、optional properties、PII 禁止、dedupe key、route/template、component version、experiment variant、consent behavior を tracking plan に入れる。
- A/B test は「仮説、primary metric、guardrail metrics、sample size、期間、停止条件、rollback 条件」がないなら始めない。UI を速く変えるための言い訳として experiment を使わない。
- 自動テストで判断できないものは人間に戻す。特に、copy の理解、情報設計、trust、brand fit、初見ユーザーの迷い、業務ドメインの正しさ、法務/規制、アクセシビリティ支援技術での実体験は product research が必要。

## Next.js implementation guidance

### Playwright flows

- `playwright.config.ts` に `webServer` と `baseURL` を置き、CI では `pnpm build` 後に `pnpm start` 相当で production code を検証する。PR の高速 smoke は Chromium、nightly は Chromium/Firefox/WebKit などに分けてもよい。
- App Router の test は URL だけでなく、streaming と Suspense の状態を確認する。`loading.tsx`、skeleton、error boundary、empty state、redirect、not-found、server action 後の再表示を flow に含める。
- Server Action や mutation flow では、送信中 state、double submit 防止、楽観更新、失敗時 rollback、toast/live region、focus 移動、再試行を assertion にする。
- Radix/shadcn の Dialog、Sheet、Popover、Select、Tabs、Dropdown は keyboard contract を個別に確認する。Radix が focus と ARIA の多くを扱っても、label、description、trigger name、`asChild` の focusable element は実装側の責任。
- flaky test を sleep で直さない。Playwright の web-first assertion、auto-waiting、network mock、test fixture、trace を使う。

### Accessibility scans

- `@axe-core/playwright` を共通 fixture 化し、標準 tag は `wcag2a`、`wcag2aa`、`wcag21a`、`wcag21aa`、プロジェクト要件に応じて `wcag22aa` を検討する。
- scan 範囲は `main`、dialog、form、navigation など変更箇所ごとにも切る。page 全体だけでは hidden duplicate、portal、lazy content、stepper の後続状態を見落とす。
- scan result は CI artifact に JSON attachment として残す。失敗時に violation id、impact、target selector、HTML snippet、修正方針を PR comment に要約する。
- axe が通っても合格にしない。WCAG 2.2 は「testable statements」だが、自動化可能な範囲は限られる。keyboard 操作、focus not obscured、target size、error suggestion、status messages は人間の手順で見る。

### Visual regression and screenshots

- `expect(page).toHaveScreenshot('route-state-viewport.png')` は、route、state、theme、viewport が名前から分かるようにする。
- baseline は CI と同じ OS、browser、font、device scale factor で作る。Playwright docs が警告する通り、host OS、browser version、headless/headed、font rendering は screenshot を変える。
- dynamic UI は撮影前に固定する。`prefers-reduced-motion`、fake timers、mock API、fixed seed、CSS で animation/caret/ad iframe を抑える。
- screenshot diff は reviewable artifact として扱う。UI 仕様の変更を伴う snapshot 更新は、デザイナーまたは owner の承認を要求する。

### Web Vitals and observability

- App Router では `useReportWebVitals` が Client Component を必要とするため、root layout 全体を Client Component にしない。`app/_components/web-vitals.tsx` のような小さい `'use client'` component に閉じ込める。
- callback 参照は安定させる。Next.js docs は callback が変わると既存 metric が再通知されうるため、重複送信対策が必要としている。
- `metric.id`、`metric.name`、`metric.value`、`metric.delta`、`metric.rating`、`metric.navigationType`、route/template、release、variant を送る。送信は `navigator.sendBeacon()`、fallback は `fetch(..., { keepalive: true })` を使う。
- `instrumentation-client.ts` は React hydration 前の analytics、error tracking、performance mark に使える。重い SDK 初期化、同期 storage、大量 import は避ける。Next.js は dev で 16ms を超える初期化に警告する。
- `onRouterTransitionStart(url, navigationType)` は route transition の開始計測に使える。page view の完了や content ready は別 event にして、navigation start と混同しない。
- server 側 observability は `instrumentation.ts`、OpenTelemetry、route handler logs などと分ける。client Web Vitals に secret、user email、raw search query、token を混ぜない。

### Analytics and experiments

- event name は過去形または domain action で統一する。例: `search_submitted`、`filter_changed`、`checkout_step_completed`。UI label 変更で event name を変えない。
- properties は typed contract にする。例: `route_template`、`component_id`、`position`、`item_count`、`validation_error_code`、`interaction_source`、`experiment_key`、`variant`。
- SPA route transition では page URL の変化と referrer の扱いを明示する。tracker が自動更新する場合でも、App Router の soft navigation と二重送信を test する。
- experiment guardrail は UX 変更ごとに選ぶ。最低限、Core Web Vitals、JS error rate、rage click/cancel、form error rate、support contact、conversion downstream、accessibility complaint を検討する。
- metric が動いた理由を event だけで断定しない。量的な差は「どこで起きたか」を示すが、「なぜ迷ったか」は usability testing、session review、interview、support log が必要。

## Audit / review procedure

1. 変更の user journey を列挙する。primary path、戻る/キャンセル、error、empty、loading、permission denied、slow network、mobile を含める。
2. 既存 scripts を確認し、`typecheck`、`lint`、`test`、`playwright`、`build`、`analyze`、`lhci` のうち関係するものを選ぶ。
3. Playwright test が user-visible behavior を検証しているか見る。CSS selector、sleep、shared state、third-party live dependency、単一 viewport だけなら修正する。
4. axe scan を変更 route と component state に追加する。除外がある場合は期限付きで記録する。
5. keyboard manual pass を行う。focus order、focus trap、Escape、focus return、visible focus、screen reader label を見る。
6. responsive screenshot を撮る。横 overflow、sticky/fixed overlap、text clipping、button label overflow、tap target、safe area、zoom 200% を確認する。
7. Core Web Vitals と bundle 差分を見る。LCP element、INP interaction、CLS source、client JS 増加、third-party script、image/font preload を特定する。
8. analytics が taxonomy と privacy に合っているか見る。イベントの二重発火、missing property、PII、consent 無視、variant 未付与を探す。
9. experiment の場合は primary metric と guardrail metric、sample size、停止条件、rollback を PR に書かせる。
10. 最後に「自動検証済み」「人間が確認済み」「未検証で product/research に戻す」を分けて記録する。

## Common failure modes and anti-patterns

- `app/layout.tsx` に `'use client'` を付け、Web Vitals や theme のために全ページの JS を増やす。
- Playwright が `page.locator('.btn-primary')` や `waitForTimeout` に依存し、UI refactor で偽陽性/偽陰性になる。
- axe の page scan だけで、open dialog、error state、menu expanded state、step 2 以降を検査しない。
- visual snapshot を dynamic data で作り、毎回 baseline を更新して regression を隠す。
- Lighthouse score だけを合否にし、field p75、route segment、INP、long task、real device を見ない。
- `next/image` の `fill` に `sizes` がなく、desktop で不要に大きい image を配る。
- shadcn/Radix の `asChild` で `div` を button のように使い、keyboard と accessible name を壊す。
- analytics event に button text や URL query をそのまま入れ、PII や taxonomy drift を生む。
- A/B test の途中で metric や対象ユーザーを変える。sample size と stop rule なしに勝敗を判断する。
- 「ユーザーが分かるはず」という推測で copy、IA、trust の問題を実装だけで閉じる。

## Checklist

- [ ] 対象 user journey、states、viewports、assistive tech assumptions が列挙されている。
- [ ] Playwright は production build、user-facing locator、web-first assertion、isolated test data で重要フローを検証している。
- [ ] axe scan は変更状態を含み、known violation は owner と期限を持つ。
- [ ] keyboard、focus、screen reader name/role/value、200% zoom、reduced motion を手動確認した。
- [ ] visual regression は deterministic で、baseline 更新理由が review 可能。
- [ ] Core Web Vitals は LCP/INP/CLS の p75 を mobile/desktop で見られる形で送っている。
- [ ] Next.js の Client Component 境界は最小で、Web Vitals component や instrumentation が重くない。
- [ ] analytics event は tracking plan に一致し、PII と consent の扱いが明記されている。
- [ ] experiment は primary metric、guardrails、sample size、期間、rollback 条件を持つ。
- [ ] 自動化できない UX 判断は open question として product/research に戻した。

## Sources

- Next.js `useReportWebVitals`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/functions/use-report-web-vitals
- Next.js `instrumentation-client.js`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation-client
- Next.js Playwright guide, last updated 2026-03-31: https://nextjs.org/docs/app/guides/testing/playwright
- Next.js Server and Client Components, last updated 2026-03-31: https://nextjs.org/docs/app/getting-started/server-and-client-components
- Playwright best practices: https://playwright.dev/docs/best-practices
- Playwright visual comparisons: https://playwright.dev/docs/test-snapshots
- Playwright accessibility testing with `@axe-core/playwright`: https://playwright.dev/docs/accessibility-testing
- Playwright trace viewer: https://playwright.dev/docs/trace-viewer
- web.dev Web Vitals, last updated 2024-10-31: https://web.dev/articles/vitals
- Lighthouse CI configuration and budgets: https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md
- W3C WCAG 2.2 Recommendation, 2024-12-12: https://www.w3.org/TR/WCAG22/
- W3C WAI preliminary accessibility evaluation: https://www.w3.org/WAI/test-evaluate/preliminary/
- Radix Primitives accessibility: https://www.radix-ui.com/primitives/docs/overview/accessibility
- Tailwind CSS responsive design, v4.3 docs observed 2026-06-13: https://tailwindcss.com/docs/responsive-design
- Snowplow web tracker events and SPA notes, docs observed 2026-06-13: https://docs.snowplow.io/docs/sources/web-trackers/tracking-events/
- Snowplow event specifications, last updated 2026-06-05: https://docs.snowplow.io/docs/sources/web-trackers/tracking-events/event-specifications/
- GOV.UK Service Manual, measuring success: https://www.gov.uk/service-manual/measuring-success
- Nielsen Norman Group, choosing UX research methods: https://www.nngroup.com/articles/which-ux-research-methods/

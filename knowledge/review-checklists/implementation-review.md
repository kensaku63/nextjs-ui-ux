# Review Checklist: Implementation Review

## When to read this file

Next.js UI/UX specialist agent が PR、local diff、生成コード、shadcn/Radix/Tailwind 実装をレビューするときに読む。目的は「見た目が合っているか」だけではなく、App Router の設計、Server/Client 境界、accessibility、performance、testability、measurement、release safety を同時に確認すること。

## Expert mental model

良い UI 実装レビューは、design QA と systems review の両方である。小さな visual fix でも、Client Component 化、bundle 増加、focus 破壊、hydration mismatch、画像最適化漏れ、イベント二重送信、CI 未検証を起こしうる。レビューでは、変更を次の5つの契約に分解する。

- Product contract: どの user task を改善し、どの状態を扱うか。
- UI contract: layout、responsive、content、interaction、design system token に沿うか。
- Accessibility contract: name/role/value、keyboard、focus、contrast、motion、error recovery が保たれるか。
- Runtime contract: Server/Client 境界、data fetching、mutation、cache、bundle、image/font/script が適切か。
- Verification contract: test、screenshots、Web Vitals、analytics、experiment guardrails で再検証できるか。

## Decision rules

- 修正必須にする条件: primary flow が壊れる、WCAG 2.2 AA 相当の重大違反、keyboard trap、focus loss、hydration error、secret の client exposure、Core Web Vitals 悪化が明確、フォームで data loss、analytics に PII、テストが変更範囲を全く覆わない。
- 推奨改善にする条件: bundle や screenshot の小さな regression、component 抽象の重複、命名の曖昧さ、minor accessibility debt、測定の不足。ただし release risk が高い場合は修正必須へ上げる。
- 将来検討にする条件: product strategy、brand direction、information architecture、content policy、実験設計など、実装者だけでは決められないもの。
- App Router では Server Component を default とし、state、event handler、browser API、custom hook が必要な leaf だけを Client Component にする。
- design system から外れる one-off style は、既存 primitive で表現できない理由があるときだけ許可する。
- review comment は「観測した問題」「user impact」「修正案」「検証方法」を短く書く。好みだけの指摘にしない。

## Next.js implementation guidance

### 1. Review framing

- [ ] PR が解決する user task、対象 route、変更 component、success criteria が分かる。
- [ ] before/after screenshot または Storybook/Playwright artifact がある。
- [ ] loading、empty、error、permission、slow network、mobile、long localized text の扱いが明記されている。
- [ ] review の分類を `must fix`、`should improve`、`future/product question` に分けられる。

### 2. App Router and Server/Client boundary

- [ ] `page.tsx`、`layout.tsx`、static shell は Server Component のまま保たれている。
- [ ] `'use client'` は interactive leaf に閉じている。theme provider、analytics、Web Vitals、Radix primitive のために route 全体を client 化していない。
- [ ] Client Component に渡す props は serializable。function、class instance、Date の扱い、Map/Set、server-only data を無理に渡していない。
- [ ] secret、API key、private token、internal endpoint credential が client bundle、analytics payload、HTML に出ていない。
- [ ] `window`、`localStorage`、`matchMedia`、time、random、locale 差により hydration mismatch を起こさない。
- [ ] Server Action、Route Handler、client mutation の責務が混ざっていない。validation と authorization は server 側で必ず再実行される。
- [ ] cache、revalidation、optimistic UI、redirect、not-found、error boundary の user-visible state が定義されている。

### 3. Component and design system fit

- [ ] 既存の shadcn/ui、Radix primitive、local component、token、spacing scale を優先している。
- [ ] `asChild` を使う場合、子要素が semantic role、focusability、keyboard behavior を保持している。
- [ ] icon-only button には accessible name がある。tooltip は補助であり、label の代わりにしていない。
- [ ] variant、size、state は既存 component API に寄せている。one-off class の増殖、magic number、inline style を避けている。
- [ ] Tailwind class は responsive と state が読み取れる順序で整理され、同じ責務の class が競合していない。
- [ ] component 分割は user-visible state と ownership に沿う。抽象化のためだけに props drilling や Client Component 境界を増やしていない。

### 4. Layout, responsive, and visual QA

- [ ] viewport 360、390、768、1024、1440px で横 overflow、text clipping、button overflow、sticky overlap がない。
- [ ] `min-w-0`、`overflow-wrap`、`truncate`、`grid`/`flex` constraints、`aspect-ratio` などで long text と unknown data を吸収している。
- [ ] 200% zoom と reflow で primary task が可能。fixed header/footer が focus target や content を隠さない。
- [ ] touch target は WCAG 2.2 の Target Size (Minimum) を意識し、例外がなければ最低 24 by 24 CSS px を下回らない。
- [ ] hover-only affordance に依存していない。touch、keyboard、coarse pointer でも操作できる。
- [ ] dark mode、high contrast/forced colors、reduced motion が対象 product でサポートされる場合、状態が破綻していない。
- [ ] skeleton、spinner、transition は layout shift を起こさず、loading が長い場合に意味のある状態を示す。

### 5. Forms and data entry

- [ ] label、description、required、error message が programmatic に紐づく。`aria-describedby` と `aria-invalid` が適切。
- [ ] client validation は補助であり、server validation と error recovery がある。
- [ ] submit 中 state、double submit 防止、成功/失敗 notification、focus 移動、入力保持がある。
- [ ] validation error は field ごとに理解できる。色だけで error を伝えていない。
- [ ] autocomplete、input type、keyboard mode、mask、format hint が task に合う。
- [ ] destructive action は確認、undo、または明確な recovery path を持つ。
- [ ] analytics は field value を送らず、error code や step など必要最小限の event property にする。

### 6. Navigation, overlays, and state transitions

- [ ] `next/link`、redirect、router navigation が期待通りで、full reload を不必要に起こしていない。
- [ ] route change 後に title、main heading、focus、scroll position の期待が定義されている。
- [ ] Dialog/Sheet/Popover/Dropdown は open 時 focus、Escape、outside click、focus return、scroll lock、portal stacking を検証している。
- [ ] back/forward、refresh、deep link、query param、empty search、invalid filter を扱う。
- [ ] optimistic update は server failure 時に戻せる。toast だけで critical state を伝えていない。

### 7. Images, media, fonts, and third-party scripts

- [ ] `next/image` は意味のある `alt`、正しい `width`/`height` または `fill`、`sizes`、必要な `remotePatterns` を持つ。
- [ ] LCP image だけを優先する。不要な `preload`、過剰な quality、大きすぎる source を避ける。
- [ ] decorative image は空の `alt` にし、情報画像は近接 text と重複しない代替を持つ。
- [ ] font loading は CLS を悪化させない。`next/font` または既存 font strategy に沿う。
- [ ] video/audio は controls、caption/transcript、poster、autoplay/mute/reduced motion の方針を持つ。
- [ ] third-party script は `next/script` strategy、consent、performance impact、failure fallback を確認する。

### 8. Performance and bundle review

- [ ] `next build` の route output、client JS、static/dynamic rendering の変化を確認した。
- [ ] 大きい dependency を Client Component に import していない。chart、editor、date library、icon pack、analytics SDK は route-level dynamic import や leaf 化を検討する。
- [ ] Next.js v16.1+ で Turbopack bundle analyzer を使う場合は `next experimental-analyze`、Webpack project では `@next/bundle-analyzer` など、project の bundler に合う方法を使う。
- [ ] LCP を悪化させる render-blocking CSS、font、image、server latency、client hydration が増えていない。
- [ ] INP を悪化させる synchronous work、large client state、expensive render、debounce 不足、uncontrolled re-render がない。
- [ ] CLS を起こす image dimension 欠落、late ad/embed、font swap、dynamic banner、toast/alert insertion がない。

### 9. Accessibility review

- [ ] WCAG 2.2 の Perceivable、Operable、Understandable、Robust に沿って見る。
- [ ] heading structure、landmarks、list/table semantics、form association が DOM 上も意味を持つ。
- [ ] name/role/value が screen reader と voice control で妥当。
- [ ] keyboard only で primary flow が完了する。Tab order は visual order と一致し、trap がない。
- [ ] focus indicator が見え、focus target が sticky UI に隠れない。
- [ ] contrast は text、icon、border、focus ring、disabled state、chart に対して確認する。
- [ ] motion、auto-advance、carousel、toast、live update は pause/stop/hide または reduced motion を考慮する。
- [ ] axe scan の結果に加え、manual keyboard と screen reader smoke を実施した。

### 10. Testing, measurement, and CI

- [ ] Playwright flow が変更の primary path と regression-prone edge を覆う。
- [ ] Visual regression は deterministic state、複数 viewport、reviewed baseline で運用されている。
- [ ] Accessibility scan は page と changed component state の両方で走る。
- [ ] `useReportWebVitals` または RUM で LCP/INP/CLS を route/template、device、release、variant ごとに追える。
- [ ] analytics event は tracking plan と一致し、二重発火、missing properties、PII、consent 無視がない。
- [ ] experiment の primary metric、guardrails、sample size、期間、rollback が PR または ticket にある。
- [ ] CI は typecheck、lint、unit/component、Playwright smoke、a11y、visual、build、必要なら Lighthouse CI を gate または artifact にしている。

## Audit / review procedure

1. `git diff` を見て、変更が UI、routing、data、analytics、dependencies のどこに触れたか分類する。
2. App Router 境界を先に見る。`'use client'` の移動と new dependency import は最優先で確認する。
3. User journey を1つずつ読み、loading/error/empty/mobile/keyboard の missing state を探す。
4. JSX を semantic DOM と accessibility tree として読む。見た目の div/button ではなく、実際の role/name/focus を確認する。
5. Tailwind class と CSS を responsive constraint として読む。固定幅、absolute、negative margin、overflow hidden が data 量で破綻しないか見る。
6. `package.json` と lockfile が変わっていれば、client bundle に入る依存か、tree-shaking されるか、代替が既存にないか確認する。
7. test diff を見る。新規 UI state に test がない場合は、最低でも Playwright smoke または Storybook state を要求する。
8. measurement diff を見る。event name/property、Web Vitals、experiment variant、consent、PII を確認する。
9. review findings を severity 順に書く。再現手順、影響、修正案、検証コマンドを添える。

## Common failure modes and anti-patterns

- visual polish のために root layout や page 全体を Client Component 化する。
- shadcn component をコピーして local fork し、upstream の accessibility fix を受けられなくする。
- Radix primitive の label/description を省き、見た目は良いが screen reader で無名になる。
- `overflow-hidden` で clipping を隠し、keyboard focus や zoom user にだけ壊れた UI を出す。
- `waitForTimeout` と CSS selector に依存する Playwright test を追加する。
- screenshot baseline を reviewer が見ずに一括更新する。
- Lighthouse score を改善したが、field INP や error rate を悪化させる。
- analytics event を UI label に結びつけ、copy change で dashboard が壊れる。
- A/B test の guardrail に performance と accessibility を入れず、短期 conversion だけで判断する。
- product/research question を実装の好みとして決めてしまう。

## Code-review questions

- この変更は Server Component のまま実現できる部分を client に送っていないか。
- ユーザーが keyboard、touch、screen reader、zoom で同じ task を完了できるか。
- data が空、長い、遅い、失敗したときの UI は定義されているか。
- レイアウトは breakpoint だけでなく、内容量と localization に耐えるか。
- 追加 dependency は client bundle に入るか。入るなら user value に見合うか。
- `next/image`、font、script の変更は LCP/CLS/INP にどう影響するか。
- event は「何が起きたか」を安定名で測っているか。値や個人情報を送っていないか。
- 自動テストで覆えない判断は、product owner、designer、researcher に戻されているか。

## Checklist

- [ ] `must fix`、`should improve`、`future/product question` に分類した。
- [ ] Server/Client 境界、secret exposure、serializable props を確認した。
- [ ] design system、Radix/shadcn semantics、Tailwind responsive constraints を確認した。
- [ ] forms、navigation、overlays、focus、error recovery を確認した。
- [ ] image/font/script と bundle impact を確認した。
- [ ] WCAG 2.2 AA 相当の keyboard、focus、contrast、name/role/value を確認した。
- [ ] Playwright、axe、visual、Web Vitals、analytics、experiment guardrails の検証状況を確認した。
- [ ] 自動化できない UX リスクを open question として残した。

## Sources

- Next.js Server and Client Components, last updated 2026-03-31: https://nextjs.org/docs/app/getting-started/server-and-client-components
- Next.js Image Component, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/components/image
- Next.js package bundling and analyzer, last updated 2026-03-31: https://nextjs.org/docs/app/guides/package-bundling
- Next.js `useReportWebVitals`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/functions/use-report-web-vitals
- Next.js `instrumentation-client.js`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation-client
- Playwright best practices: https://playwright.dev/docs/best-practices
- Playwright visual comparisons: https://playwright.dev/docs/test-snapshots
- Playwright accessibility testing: https://playwright.dev/docs/accessibility-testing
- W3C WCAG 2.2 Recommendation, 2024-12-12: https://www.w3.org/TR/WCAG22/
- W3C WAI ARIA Authoring Practices Guide: https://www.w3.org/WAI/ARIA/apg/
- Radix Primitives accessibility: https://www.radix-ui.com/primitives/docs/overview/accessibility
- Tailwind CSS responsive design, v4.3 docs observed 2026-06-13: https://tailwindcss.com/docs/responsive-design
- web.dev Web Vitals, last updated 2024-10-31: https://web.dev/articles/vitals
- Lighthouse CI configuration and budgets: https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md

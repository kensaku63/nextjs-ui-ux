# UI Pattern: Dashboard and Data Table

## When to read this file

- SaaS / CRM / admin / analytics / internal tool の dashboard、一覧、table、chart、detail drawer、bulk action を設計・レビューするとき。
- 「情報をたくさん置く」画面ではなく、ユーザーが監視、比較、原因特定、操作、報告を短時間で行う画面を作るとき。
- Next.js App Router で server-side sorting / filtering / pagination、URL state、streaming、loading / empty / error state を扱うとき。

## Expert mental model

Dashboard と data table は、装飾された一覧ではなく「作業面」である。良い画面は、ユーザーに次の4つを迷わせない。

- 何が重要か: KPI、異常、期限、未処理、変化量が視覚的に優先されている。
- なぜそうなったか: drilldown、filter、比較軸、期間、データ freshness が確認できる。
- 次に何をするか: primary action、bulk action、row action、detail view が状態と権限に応じて出る。
- 結果がどう変わったか: optimistic / pending / success / failure / partial state が明示される。

NN/g は data table の主要タスクを、条件に合う record の発見、比較、単一 row の閲覧/編集/追加、record への action と整理している。実装レビューでは、この4タスクのどれを最優先にした画面かを先に決める。すべてを同時に最優先にすると、列、filter、action、chart が競合して使いにくくなる。

## Dashboard decision rules

- Dashboard は「ログイン後の飾り」ではなく、役割別の decision surface にする。executive、operator、support、admin で見るべき指標と action は違う。
- first viewport には、status、trend、exception、next action のいずれかを置く。単なる総数 card を並べるだけなら dashboard ではなく report index に近い。
- KPI card は数値だけで終えない。単位、対象期間、比較対象、差分、freshness、クリック後の drilldown を持たせる。
- chart は「比較、傾向、分布、構成比、異常検知」のどれを助けるかで選ぶ。装飾目的の donut chart、意味の薄い sparkline、軸のない chart は避ける。
- 重要な alert は色だけに依存しない。label、icon、aria-live が必要な更新か、静的 status で十分かを分ける。
- realtime 風 UI にしない。自動更新するなら、更新時刻、pause、manual refresh、差分の扱い、focus を奪わないルールを持つ。
- 「loading skeleton だけ」は dashboard の UX ではない。どの card / table が独立して読めるかを Suspense 境界で分け、partial data でも何が未取得か分かるようにする。

## Data table decision rules

- Table の主キー列は、row を識別できる名前/ID/状態を含め、横スクロールでも失われにくくする。first column が読めない table は運用画面として弱い。
- default sort は、ユーザーが最も自然に処理する順序にする。作成日降順、期限昇順、重要度順、未処理優先など、業務の queue と一致させる。
- Sort は column header の affordance と現在状態を明示する。昇順/降順/未sort、multi-sort の有無、server-side sort の待機状態を曖昧にしない。
- Filter は column 直近または table toolbar に置き、適用中条件を chips / summary で常時見せる。条件解除は個別解除と全解除を用意する。
- Search は free text、filter は structured criteria として分ける。両方がある場合、結果が `query AND filters` なのかを UI と URL で明確にする。
- Pagination は page number、件数範囲、total count、page size、前後移動を持つ。total が高コストなら approximate / unknown total として表現する。
- Infinite scroll は operational table の既定にしない。位置把握、戻る操作、bulk selection、footer action、accessibility、performance の難度が上がる。
- Row action は primary row action と overflow action を分ける。危険操作は bulk action に混ぜず、confirm、undo、権限表示、disabled reason を持たせる。
- Bulk action は「選択数、対象範囲、全ページ選択か現在ページだけか」を必ず表示する。filter 後の全件操作は特に事故りやすい。
- Dense mode は情報量を増やす手段であって、hit target、line height、focus ring、readability を削る理由ではない。
- Empty state は `no data yet`、`no results for current filters`、`permission denied`、`failed to load`、`data delayed` を分ける。

## Next.js implementation guidance

- App Router の page は `searchParams` prop で filtering / pagination / sorting を読む。Next.js docs は `page.js` で query string に基づく filtering / pagination / sorting を扱えると説明している。
- Table の source of truth は shareable URL に寄せる。`?q=`, `page=`, `sort=`, `status=` を canonical にし、reload、Back、bookmark、support handoff で状態が復元できるようにする。
- Client Component の `useSearchParams` は read-only で、更新には `useRouter` / `Link` と `usePathname`、`URLSearchParams` を組み合わせる。入力欄全体を client 化せず、URL 更新部だけを client boundary にする。
- `router.push` は history に積む、`router.replace` は現在状態を置換する。search input の debounce 更新は `replace`、明示的な filter apply や pagination は `push` が自然なことが多い。
- User-generated URL を `router.push` / `replace` に直接渡さない。Next.js docs は untrusted URL を router method に渡すと XSS につながる可能性を警告している。
- Debounced search は local input state と URL state を分ける。入力1文字ごとに server navigation を起こすと cursor、pending、screen reader announcement、server load が悪化する。
- Server-side pagination / filtering は、table shell と toolbar を先に見せ、結果領域を Suspense / loading state で切る。全画面 spinner は operational flow を止める。
- `loading.tsx`、nested Suspense、skeleton row は layout shift を起こさない寸法にする。row count が不明でも toolbar、filter chips、last updated は保つ。
- Table に virtualized rendering を入れる場合、keyboard navigation、screen reader row count、scroll restoration、browser find、print/export の犠牲を明示的に判断する。
- URL state の validation を server 側で行う。未知 sort key、範囲外 page、無効 filter は silent failure ではなく safe default + visible correction にする。

## Accessibility and interaction details

- Static tabular data は native `<table>` を優先する。interactive spreadsheet のように cell 単位で移動・編集する必要がある場合だけ WAI-ARIA `grid` を検討する。
- `role="grid"` は keyboard model を背負う。arrow key navigation、roving tabindex、Home/End、PageUp/PageDown、editable cell、screen reader announcement を実装しないなら使わない。
- Sortable header は button として操作可能にし、現在の sort は `aria-sort` で伝える。icon だけでは不十分。
- Select-all checkbox は indeterminate state を持つ。ページ内選択と filter 全件選択の違いを text でも伝える。
- Row click 全体を link/button にすると nested controls と衝突しやすい。primary cell に link を置き、secondary actions は明示的な button/menu にする。
- Keyboard focus は toolbar、filter、table header、row actions、pagination の順で予測可能にする。horizontal scroll の中に focus が入る場合、現在列が見えるよう scrollIntoView を確認する。
- Error state は table body 内だけに閉じない。toolbar 付近に retry と原因を出し、既存 data が残っている場合は stale 表示にする。
- Visual density を上げても、focus ring、hover/focus/selected/current/disabled/pending/error の state は削らない。

## Audit procedure

1. 主要 user task を1つ選び、画面を開いて30秒以内に完了できるか見る。
2. Default state、loading、empty、0 results、error、partial data、permission denied、long text、many columns、many filters、mobile / narrow width を開く。
3. URL をコピーして別 tab で開き、search/filter/sort/page が復元するか確認する。
4. Sort、filter、search、pagination、bulk action を keyboard だけで実行する。
5. Screen reader 相当で table caption、column header、sort state、selected count、pagination range が伝わるか確認する。
6. Slow network で navigation が全画面停止しないか、pending state が操作対象の近くに出るか確認する。
7. Dangerous bulk action で対象件数、scope、undo/rollback、audit trail が見えるか確認する。
8. Mobile で card 化する場合、列の意味、sort/filter、row action、detail navigation が失われていないか確認する。

## Common failure modes and anti-patterns

- KPI card が全て同じ視覚重量で、異常値や期限切れが埋もれる。
- Table に 20 列以上をそのまま出し、ユーザーが比較すべき3列が分からない。
- Filter を開いた modal に隠し、適用中条件が table から見えない。
- Search 結果 0件と system error が同じ empty illustration になる。
- Bulk selection が page scope なのに、copy が「全件」と誤解させる。
- Row action が hover でしか出ず、touch / keyboard で使えない。
- Pagination が URL に反映されず、Back で前の検索条件に戻れない。
- `use client` を table page 全体に付け、server-side data / streaming / cache の利点を失う。
- `aria-label="button"` のような抽象 label で、row action の対象が分からない。
- Skeleton の列幅が実データと違い、ロード完了時に layout shift が起きる。

## Checklist

- [ ] 画面の primary task と primary user role が明確である。
- [ ] KPI / chart / table は判断または行動に接続している。
- [ ] Search、filter、sort、page、page size は URL state として復元できる。
- [ ] Default sort と default filter は業務上の優先順に合っている。
- [ ] Empty、0 results、loading、error、partial / stale data が別々に設計されている。
- [ ] Table header、sort、selection、row actions、pagination が keyboard と screen reader で使える。
- [ ] Bulk action は選択数、範囲、危険性、undo / rollback を表示する。
- [ ] Mobile / narrow viewport で列の意味と主要 action が失われない。
- [ ] Next.js の Client Component 境界は URL 操作や interactive controls に限定されている。
- [ ] Performance review で row count、query cost、streaming、skeleton dimensions、virtualization の副作用を確認した。

## Sources

- Nielsen Norman Group, "Data Tables: Four Major User Tasks" (2022): https://www.nngroup.com/articles/data-tables/
- Nielsen Norman Group, "Bulk Actions: 3 Design Guidelines" (2025): https://www.nngroup.com/videos/bulk-actions-design-guidelines/
- WAI-ARIA APG, Grid Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/grid/
- WAI-ARIA APG, Grid and Table Properties: https://www.w3.org/WAI/ARIA/apg/practices/grid-and-table-properties/
- MDN, ARIA `grid` role: https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/grid_role
- Adrian Roselli, "ARIA Grid As an Anti-Pattern" (2020): https://adrianroselli.com/2020/07/aria-grid-as-an-anti-pattern.html
- Material Design, Data tables: https://m2.material.io/components/data-tables
- Next.js App Router `page.js` searchParams, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/file-conventions/page
- Next.js `useSearchParams`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/functions/use-search-params
- Next.js `useRouter`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/functions/use-router
- Next.js Learn, Adding Search and Pagination: https://nextjs.org/learn/dashboard-app/adding-search-and-pagination

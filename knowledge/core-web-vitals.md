# Core Web Vitals と体感性能

## When to read this file

Next.js のページや UI 改修で「表示が遅い」「押しても反応しない」「読み込み中に画面が動く」「Lighthouse は緑なのに実ユーザーが遅い」といった問題を扱うときに読む。対象は Core Web Vitals の LCP / INP / CLS、補助指標の TTFB / FCP / TBT、そして skeleton、progress、optimistic UI、route prefetch のような体感性能設計である。

このファイルは点数稼ぎではなく、ユーザーが何を待たされ、どの操作で詰まり、どの画面要素が動いたかを特定して直すための知識として使う。

## Expert mental model

Core Web Vitals は現在、loading の LCP、responsiveness の INP、visual stability の CLS の 3 つで見る。Chrome / web.dev の推奨しきい値は p75、mobile / desktop 別で、LCP は 2.5s 以下、INP は 200ms 以下、CLS は 0.1 以下が good。TTFB は Core Web Vital ではないが、navigation request の first byte が遅いと LCP / FCP の上限を押し上げるため、p75 0.8s 以下を目安に原因診断へ使う。

Field data と lab data は役割が違う。CrUX / PageSpeed Insights の field data は実 Chrome ユーザーの 28 日間の経験を p75 で見るため、合否判断や優先順位づけに向くが、原因の詳細は粗い。RUM は route、device、connection、navigation type、LCP element、INP interaction、CLS source を持てるため、改善ループの中心にする。Lighthouse / Chrome DevTools / Playwright trace は再現と仮説検証に向くが、1 回の lab score を field truth として扱わない。特に INP は実際の click / tap / key interaction が必要で、load-only Lighthouse では TBT が proxy になるだけである。

LCP は「main content が見えた時刻」ではなく、viewport 内の最大の image / text block / video poster などが render された時刻である。改善は LCP subparts で考える。TTFB、resource load delay、resource load duration、element render delay のどこが太いかを見る。最も効きやすいのは、LCP resource を初期 HTML で発見可能にし、lazy-load せず、適切な priority で早く取りに行かせ、resource 完了後に JS / CSS / A/B test が render を止めないようにすること。

INP は page lifecycle 全体の click / tap / key interaction を観測し、最も遅い interaction を中心に評価する。内訳は input delay、processing duration、presentation delay。Next.js では初期 hydration、巨大 Client Component、重い Radix/shadcn dialog や command palette、chart/table、third-party script、同期 validation、layout thrashing が主因になりやすい。

CLS は load 中だけでなく page lifecycle の最大 layout-shift burst を見る。画像サイズ未指定、responsive image の `sizes` 漏れ、font fallback 差、広告/iframe/埋め込み/通知バーの後挿入、skeleton と実コンテンツの寸法不一致、client data 到着後のカード高さ変化が典型原因である。

体感性能は Web Vitals の代替ではない。0.1s 以内の feedback は直接操作感を守り、1s を超える待ちには「反応している」ことを示し、10s を超える処理には進捗や中断手段を示す。Skeleton は full-page / large region の中程度の待ちで構造を伝えるために使い、1s 未満の瞬間ロードにちらつかせない。10s 超の処理、upload / export / generation には progress bar や stepper を使う。

## Decision rules

- 合否判断は field p75 を優先する。PageSpeed Insights の URL-level field がなければ origin-level、さらに足りなければ RUM を先に仕込む。Lighthouse score だけで「改善済み」としない。
- まず failing metric を 1 つ選ぶ。LCP が赤なら画像圧縮だけでなく TTFB、発見時刻、priority、render delay を分解する。INP が赤なら bundle size ではなく遅い interaction 名と handler / render / paint の内訳を探す。CLS が赤なら「どの要素がいつ動いたか」を見る。
- LCP element が画像なら、`next/image` に `width` / `height` または安定した `fill` container と正しい `sizes` を与える。Next.js 16 以降は `priority` ではなく `preload` を使う。ただし LCP 候補が viewport で分岐する場合、複数画像を安易に preload せず、`fetchPriority="high"` や `loading="eager"` との trade-off を測る。
- Above-the-fold hero を Client Component の `useEffect` 後に出さない。LCP resource は初期 HTML か preload で発見可能にし、CSS background image を hero にするなら preload / `fetchPriority` の扱いを明示する。
- INP 改善では `use client` boundary を葉に寄せる。Radix/shadcn の Dialog、Popover、Command、DataTable、Chart は、初期表示に不要なら `next/dynamic`、user intent 後の import、または lightweight shell に分ける。開く瞬間が遅くなる場合だけ prefetch / prewarm を検討し、初期 JS と interaction latency のどちらを買うかを記録する。
- `next/script` は default の `afterInteractive` を基準にする。`beforeInteractive` は bot detector / consent のような全ページ必須の critical script だけにし、chat widget、social embed、heatmap、survey は `lazyOnload` か user intent 後に寄せる。`worker` strategy は App Router で安定利用できないため、主経路の前提にしない。
- TTFB が高い場合、frontend の micro-optimization より cache / data access / region / redirect / auth / middleware-proxy / cold start / database fan-out を疑う。Next.js 16 App Router では `fetch` は既定で cache されない前提で読み、共有データは `use cache` + `cacheLife` / `cacheTag`、fresh data は `<Suspense>` で static shell から分離する。
- Streaming と skeleton は「待ちを隠す」ためではなく、static shell を早く出し、layout を安定させ、操作可能な部分を先に渡すために使う。fallback は最終 UI と同じ幅、高さ、grid、typography で作る。
- Budgets は metric budget と resource budget を分ける。最低ラインは URL / route family ごとに p75 LCP <= 2.5s、INP <= 200ms、CLS <= 0.1、TTFB <= 0.8s を置く。PR guardrail は `next build` の first-load JS、critical image transfer、third-party script 数、Lighthouse TBT / LCP の差分で見る。既存 baseline が悪い場合は「今回の変更で悪化させない」と「次の改善で p75 を何 ms / 何 point 戻す」を別 budget にする。

## Next.js implementation guidance

### Measurement instrumentation

App Router では `useReportWebVitals` を小さな Client Component に閉じ込め、root layout に差し込む。layout 全体を Client Component にしない。

```tsx
'use client'

import { useReportWebVitals } from 'next/web-vitals'

export function WebVitals() {
  useReportWebVitals((metric) => {
    navigator.sendBeacon('/analytics/web-vitals', JSON.stringify({
      name: metric.name,
      value: metric.value,
      rating: metric.rating,
      id: metric.id,
      navigationType: metric.navigationType,
    }))
  })

  return null
}
```

Next.js の `experimental.webVitalsAttribution` は LCP element や CLS source の探索に役立つが、公式 docs では experimental かつ production 非推奨とされている。恒常運用では RUM provider、`web-vitals` の attribution build、または controlled rollout で route / component / interaction を紐づける。

### Images and LCP

- `next/image` の `width` / `height` は intrinsic size と aspect ratio 予約に使われる。CSS 表示サイズとは別なので、Tailwind の `w-full`, `max-w-*`, `aspect-*` と合わせて実表示を固定する。
- `fill` を使う画像は親に `position: relative` と安定した `width` / `height` / `aspect-ratio` を持たせる。`sizes` がないと browser は `100vw` と見なし、不要に大きい画像を取ることがある。
- LCP 画像には `preload={true}` を検討する。Next.js 16 以降、`priority` は deprecated。複数の viewport 別 hero や carousel の全候補を preload すると bandwidth contention を起こすため、LCP 候補を 1 つに絞るか media / art direction を設計し直す。
- LCP 画像に `loading="lazy"` を付けない。below-the-fold の画像、modal 内画像、非表示 carousel slide は lazy / lower priority に寄せる。
- `placeholder="blur"` は perceived performance には効くが、LCP resource 自体を速くしない。ぼかし placeholder の data URL が大きすぎる、skeleton と寸法が違う、blur の解除で shift するなら逆効果。
- `unoptimized` は small SVG、animated GIF、認証必須 image など例外だけ。remote image は `remotePatterns`、cache、CDN、same-origin proxy の connection cost を review する。

### Fonts and text LCP

- `next/font` を基本にし、font file を self-host して外部 network request を減らす。root layout で CSS variable として読み、ページごとに重複 import しない。
- weight / style / subset を最小化する。UI で 400 / 500 / 600 の 3 weight が必要か、variable font で済むかを確認する。
- Text が LCP の場合、font が render を待たせていないかを見る。`font-display`、fallback metric、line-height、letter spacing、Tailwind typography の差で reflow しないようにする。
- Icon font は避ける。shadcn / lucide は SVG icon を個別 import し、巨大 icon pack の namespace import を review する。Next.js の `optimizePackageImports` は一部 library を既定最適化するが、experimental 設定を追加する場合は production 非推奨であることを記録する。

### Scripts and third parties

- Third-party は「owner」「必要な page」「strategy」「削除条件」「failure mode」を PR に書かせる。タグは追加より削除の方が多くの場合 INP / TBT に効く。
- `beforeInteractive` は全ページで hydration 前に必要な script だけ。A/B testing で hero を隠してから切り替える実装は LCP element render delay と CLS の両方を悪化させる。
- `lazyOnload` は chat、social widget、survey、non-critical analytics に使う。UX 上は placeholder や explicit button で user intent 後に読み込む方が良い場合が多い。
- iframe / embed / ad は fixed aspect ratio、`min-height`、placeholder、late resize の扱いを持たせる。above-the-fold なら script owner に CWV budget を持たせる。

### Data fetching, rendering, streaming

- Server Components は client JS を減らし、FCP と progressive streaming に効く。`use client` は interactive leaf へ寄せ、layout / page / data formatting を Client Component に巻き込まない。
- Next.js 16 docs の App Router では、Server Component 内の同一 `fetch` は memoized されるが、`fetch` request 自体は既定で cache されず、完了まで render を block する。共有可能な data は `use cache`、`cacheLife`、`cacheTag` を検討する。
- Fresh data は `<Suspense>` で囲み、static shell に fallback を入れる。`loading.js` は route segment 全体の instant loading state に有効だが、runtime API や uncached fetch を layout で読むと同 segment の `loading.js` で覆えず navigation を block する。runtime access は page 側か小さな Suspense boundary に隔離する。
- `next/dynamic` は initial JS を減らす道具であり、above-the-fold の LCP content を client-only にする道具ではない。Modal、map、chart、editor、command palette、rich table、payment SDK など user intent 後でよいものに使う。
- `Link` の automatic prefetch は production のみ。Static route は full route を prefetch しやすいが、dynamic route は `loading.js` がないと prefetch されない。大量リンク、無限リスト、personalized routes では `prefetch={false}`、hover-triggered prefetch、manual `router.prefetch()` を使い分ける。Prefetch が analytics / mutation / auth side effect を起こす設計は禁止する。
- `experimental.inlineCss` は Tailwind のような atomic CSS で first-time visitor の FCP / LCP を改善し得るが、returning visitor の cached stylesheet benefit を失い、CSS duplication もある。production 非推奨の experimental なので、採用は計測付きの feature decision にする。

### Tailwind, Radix, shadcn implications

- Tailwind では `aspect-*`, `min-h-*`, `size-*`, responsive grid tracks を使い、image / card / skeleton / final content の寸法を固定する。`h-auto` と遅延 content に任せるカードは CLS の温床。
- Skeleton は shadcn の `Skeleton` をただ置くのではなく、最終 UI と同じ container、gap、line count、avatar size、button row height にする。`animate-pulse` / shimmer は `motion-reduce` で止め、短時間ロードでは出さない。
- Radix portal は layout shift を起こしにくいが、opening interaction の INP を悪化させることがある。初回 open で重い form、table、chart、syntax highlighter を mount するなら dynamic import、idle prefetch、または段階的 mount を選ぶ。
- `forceMount` は animation / measurement には便利だが、非表示 tree の hydration や initial JS を増やす。above-the-fold でない dialog / popover content を常時 mount する場合は理由を PR に残す。
- Hover / focus animation は transform / opacity を中心にし、layout property を動かさない。`width`, `height`, `top`, `left`, `grid-template-*` を interaction 中に変えると presentation delay や CLS に繋がる。

## Audit / review procedure

1. 対象 route と user journey を決める。URL 単体だけでなく、landing、search、detail、checkout、dashboard initial load、modal open、filter input、form submit など interaction を含める。
2. Field baseline を取る。PageSpeed Insights で URL / origin の p75 LCP / INP / CLS / TTFB を確認し、RUM がある場合は device、connection、country、navigationType、route pattern、release version で切る。
3. Lab で再現する。production build を使い、Chrome DevTools Performance の Web Vitals / Network / Main thread、Lighthouse mobile / desktop、Playwright trace を見る。development server の React overhead で判断しない。
4. LCP を分解する。LCP element、resource URL、request start、priority、transfer size、TTFB、render-blocking CSS / font / script、element render delay を記録する。初期 HTML の View Source で LCP resource が発見可能か確認する。
5. INP を interaction 名で見る。RUM の attribution があれば slow interaction を再現し、input delay / processing / presentation を分ける。handler 内の同期処理、state update 範囲、layout read/write、hydration 中の click、third-party long task を見る。
6. CLS source を見る。DevTools の layout shift record、RUM attribution、screenshot diff で動いた要素を特定する。画像、font、ad slot、banner、skeleton mismatch、accordion/table expansion を順に潰す。
7. 変更は 1 仮説ずつ行う。例: hero を Client Component から Server Component へ戻す、`sizes` を直す、third-party を `lazyOnload` にする、runtime fetch を Suspense boundary に移す、dialog content を dynamic import する。
8. 再計測する。Lab で regression がないことを見てから deploy し、RUM の p75 / p90、bad interaction count、route-level distribution を release 前後で比較する。CrUX / PSI は 28 日窓のため、即時判定には使わない。
9. Budget を更新する。改善で得た余白を「新機能で使ってよい余白」にせず、route family ごとの p75 target、first-load JS ceiling、third-party allowlist、image policy に反映する。

Code review questions:

- この PR は p75 LCP / INP / CLS のどれを悪化させ得るか。測定または理由が書かれているか。
- LCP element は viewport ごとに何か。初期 HTML で発見でき、lazy-load されず、priority が妥当か。
- `next/image` の `fill` に `sizes` と安定 container があるか。`width` / `height` が CSS 表示サイズと矛盾していないか。
- root layout や shared layout に `use client`、uncached fetch、`cookies()` / `headers()`、heavy provider、third-party script を追加していないか。
- New Client Component は本当に initial route に必要か。user intent 後でよい library は `next/dynamic` か event-driven import にできるか。
- Button / input / menu / dialog の初回 interaction は 200ms budget 内に feedback を返すか。handler 内で同期 parsing、large filter、DOM measurement をしていないか。
- Skeleton / loading state は final layout と同じ寸法か。短時間でちらつかないか。`prefers-reduced-motion` を尊重するか。
- Third-party は route-scoped か。`beforeInteractive` の理由は強いか。削除 / defer / consent 後 load の選択肢を比較したか。
- Prefetch が network を食いすぎたり side effect を起こしたりしないか。dynamic route に `loading.js` があるか。
- Performance fix が accessibility を壊していないか。見た目だけ早くして focus、keyboard、screen reader の feedback を遅らせていないか。

## Diagnosis by symptom

| 症状 | 見る指標 | よくある原因 | Next.js / UI 対応 |
| --- | --- | --- | --- |
| Hero が遅れて出る | LCP, TTFB, LCP subparts | TTFB 高い、hero が Client Component / JS 後挿入、CSS background、lazy image、font block | Server render、`next/image`、`preload` / `fetchPriority`、cache / streaming、render-blocking CSS 削減 |
| 画像は取れているのに表示が遅い | LCP element render delay | A/B script、hydration、main-thread long task、hidden class 切替 | hero を隠さない、third-party defer、Client JS 分割、critical CSS 見直し |
| Click してから menu / dialog が遅い | INP, TBT, long tasks | 初回 mount が重い、validation / filtering 同期、巨大 component tree | dynamic import、light shell、idle prewarm、state update 範囲縮小、virtualization |
| 入力中に lag する | INP, scripting, rendering | keystroke ごとに全 table/filter/render、layout thrash | debounce / defer non-urgent work、list virtualization、memoization、layout read/write 分離 |
| ページは見えるが押せない | INP, TBT, hydration | root `use client`、大量 JS、third-party scripts | Server Components、client boundary 縮小、script strategy、bundle analysis |
| 読み込み中にカードが伸びる | CLS | skeleton と final content の高さ違い、画像寸法なし、font fallback 差 | `aspect-*`, `min-h-*`, fixed slots、font fallback 調整、line clamp |
| Cookie banner / ad で内容が押される | CLS | late injection above content | reserved slot、overlay 化、server-side placement、ad size contract |
| PSI field は悪いが Lighthouse は良い | Field vs lab mismatch | real devices / 28-day window / user interaction / third-party variability | RUM を見る、device segmentation、lab は該当 interaction を再現 |
| Lighthouse は悪いが field は良い | Lab variability / route not representative | throttling、one-off network、test location、extension、bot path | trend と distribution で見る。PR regression guardrail としては使うが user impact は field で判断 |

## Common failure modes and anti-patterns

- Lighthouse Performance 90+ を user experience の証明として扱う。Field p75 と failing journey を見ない改善は外しやすい。
- LCP 画像を `loading="lazy"` にする、または carousel / responsive hero の全候補を preload する。
- `next/image fill` に `sizes` がなく、mobile で巨大画像を取る。
- Above-the-fold content を `ssr: false` の dynamic component や `useEffect` 後の client fetch で出す。
- `app/layout.tsx` に `use client`、tag manager、auth runtime API、uncached data を積み、全 route の TTFB / hydration を悪化させる。
- `beforeInteractive` script を増やして「早く読みたいから」と説明する。早く読むべき script は少数で、多くは遅らせるべき script。
- Skeleton が最終 UI と違う寸法で、perceived performance を上げるつもりが CLS を増やす。
- Dialog / command palette / data grid を常時 mount し、初期 JS と hydration を増やす。逆に完全 lazy にして初回 click が極端に遅くなる場合もあるため、interaction budget で選ぶ。
- Font を美観だけで多数 weight / external host にし、text LCP と CLS を壊す。
- TTFB 問題を画像圧縮で直そうとする。First byte が遅い限り frontend resource は取りに行けない。
- Prefetch を大量リンクに無制限で使い、重要 resource と bandwidth contention を起こす。Prefetch 中に analytics / mutation が走る設計も危険。
- Motion-heavy skeleton / shimmer を常時表示し、CPU、battery、accessibility を悪化させる。

## Checklist

- [ ] Field p75 で LCP <= 2.5s、INP <= 200ms、CLS <= 0.1、TTFB 目安 <= 0.8s を確認した。
- [ ] URL-level data がない場合の fallback が origin-level なのか RUM なのか明記した。
- [ ] LCP element と resource URL を viewport ごとに特定した。
- [ ] LCP resource は初期 HTML で発見可能、または preload / high priority の理由がある。
- [ ] Hero image は `next/image`、正しい `width` / `height` または stable `fill` + `sizes` を使う。
- [ ] Above-the-fold の text / image / CTA は Server Component と static shell で早く出る。
- [ ] `next/font` の weight / subset / fallback / layout shift を確認した。
- [ ] Third-party script は route-scoped、strategy 指定、owner 明記、削除条件あり。
- [ ] root/shared layout の runtime data access と uncached fetch を audit した。
- [ ] Fresh data は `<Suspense>` / `loading.js` / skeleton で static shell と分離した。
- [ ] New Client Component の initial JS 増加を `next build` で確認した。
- [ ] Slow interaction は RUM または lab user flow で input delay / processing / presentation に分けた。
- [ ] shadcn / Radix の heavy content は initial mount と first interaction の trade-off を測った。
- [ ] Skeleton、ads、embeds、banners は reserved dimensions を持つ。
- [ ] Prefetch は likely navigation に限定し、production での挙動と side effect を確認した。
- [ ] 改善前後の metric、仮説、変更、再計測結果を PR に残した。

## Sources

- https://web.dev/articles/vitals
- https://web.dev/articles/lcp
- https://web.dev/articles/inp
- https://web.dev/articles/cls
- https://web.dev/articles/ttfb
- https://web.dev/articles/optimize-lcp
- https://web.dev/articles/optimize-inp
- https://web.dev/articles/optimize-cls
- https://web.dev/articles/performance-budgets-101
- https://developers.google.com/speed/docs/insights/v5/about
- https://developer.chrome.com/docs/crux
- https://developer.chrome.com/docs/lighthouse/performance/performance-scoring
- https://nextjs.org/docs/app/api-reference/components/image
- https://nextjs.org/docs/app/getting-started/fonts
- https://nextjs.org/docs/app/api-reference/components/script
- https://nextjs.org/docs/app/api-reference/functions/use-report-web-vitals
- https://nextjs.org/docs/app/api-reference/config/next-config-js/webVitalsAttribution
- https://nextjs.org/docs/app/getting-started/fetching-data
- https://nextjs.org/docs/app/getting-started/caching
- https://nextjs.org/docs/app/getting-started/server-and-client-components
- https://nextjs.org/docs/app/guides/lazy-loading
- https://nextjs.org/docs/app/guides/prefetching
- https://nextjs.org/docs/app/api-reference/config/next-config-js/inlineCss
- https://nextjs.org/docs/app/api-reference/config/next-config-js/optimizePackageImports
- https://www.nngroup.com/articles/response-times-3-important-limits/
- https://www.nngroup.com/articles/skeleton-screens/

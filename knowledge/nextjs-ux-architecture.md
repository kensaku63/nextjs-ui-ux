# Next.js UX Architecture

最終確認日: 2026-06-13。Next.js公式docsはこの時点で Latest Version 16.2.2 と表示している。Context7は `ctx7 library nextjs ...` が `fetch failed` で失敗したため、Next.js/React/Web標準/ライブラリ一次資料を直接確認している。

## 1. When to read this file

- `app/` 配下の route, layout, loading, error, not-found, metadata, data fetching を設計・レビューするとき。
- 「見た目は同じだが、遷移が重い」「クリックしても反応が遅い」「初回表示が空白」「error/loading/404 が雑」「hydration が遅くて prefetch が始まらない」問題を扱うとき。
- Server Components と Client Components の境界、`"use client"` の置き場所、Radix/shadcn UI のclient island化を判断するとき。
- Cache Components, `use cache`, `cacheLife`, `cacheTag`, `revalidateTag`, `updateTag`, PPR, streaming のUX影響をレビューするとき。
- `next/image`, `next/font`, metadata, route groups, multiple root layouts が Core Web Vitals と perceived speed に与える影響を確認するとき。

## 2. Expert mental model

App RouterのUX設計は「どのUIを静的shellとして即時表示し、どのUIをserverで解決し、どのUIをstreamし、どのUIだけhydrateし、どの状態をnavigation間で保つか」を決める作業である。component treeの見た目だけでなく、route segmentごとのrendering/caching/hydration境界がUX品質を決める。

基本モデル:

- `layout.tsx` / `page.tsx` は既定で Server Components。データ取得、secret利用、大きな依存、静的UI、SEOに必要な本文はserver側へ寄せる。
- `"use client"` は機能追加ではなくbundle境界である。1ファイルに付けると、そのimportsと子componentがclient bundle側へ入る。root layoutや大きなpageに付ける判断は、UX debtとして扱う。
- `loading.tsx` はroute segmentを自動的に`<Suspense>`で包み、navigation中もshared layoutをinteractiveに保つためのUX contractである。単なるspinner置き場ではない。
- `error.tsx` はsegment単位のrecovery UIで、Client Componentでなければならない。ユーザーに再試行や代替導線を出し、詳細な例外情報はclientに漏らさない。
- `not-found.tsx` は`notFound()`がthrowされたsegmentのUI。streamed responseではHTTP statusが`200`になり得るため、SEOやanalyticsの前提をstatusだけに置かない。
- Cache Components有効時のNext.js 16系では、`cacheComponents: true` と `use cache` がcaching設計の中心になる。未cached/runtime dataはSuspense境界内のdynamic holeとしてstreamされるべきで、static shellを壊してはいけない。
- PPRは「全部をstaticにする」機能ではなく、static shellを先に送り、dynamic部分をresumeしてstreamする体感速度の設計である。shellに有用なlandmark、見出し、主要navigation、LCP候補を入れられるかが勝負になる。
- 体感速度はLCPだけではない。INPはクリック・タップ・キー入力から次のpaintまでの遅延を測る。client bundleの肥大、hydration遅延、main thread上の長い処理は「表示済みだが操作できない」UXを作る。
- Nielsen Norman Groupの古典的な目安では、0.1秒以内は直接操作感、1秒以内はflow維持、10秒超は明確な進捗と中断手段が必要。App Routerの`loading.tsx`、`useLinkStatus`、shadcn `Skeleton`/`Progress`はこの時間感覚に合わせて選ぶ。

## 3. Decision rules

### Server Components vs Client Components

- state, event handler, `useEffect`, browser API, DOM measurement, Radix/shadcnのinteractive primitiveが必要ならClient Componentにする。
- data fetching、Markdown/MDX変換、価格/記事/検索結果のserver-side整形、secret/API token利用、large dependency利用はServer Componentまたはserver-only functionに置く。
- Client Componentに渡すpropsはserializableにする。function, class instance, DB connection, secretを渡そうとしているPRは境界設計の失敗として止める。
- Providerはできるだけ深く置く。theme/auth/toast等のproviderを`app/layout.tsx`の`<html>`直下で巨大なclient boundaryにする前に、そのproviderを必要とするsubtreeを特定する。
- Radix/shadcnは「interactive primitiveだけclient island」にする。`Dialog`, `DropdownMenu`, `Popover`, `Select`, `Tooltip`, `Progress`などは必要最小のwrapperに`"use client"`を置き、周囲のlayout、copy、list、card shellはServer Componentのままにする。

### Streaming, Suspense, loading UI

- route遷移でユーザーが最初に見るべき形が決まっているなら`loading.tsx`にskeletonを置く。header/footerだけのframe-displayや空白fallbackは避ける。
- segment全体ではなく一部のdataだけ遅いなら、page内で局所的に`<Suspense fallback={...}>`を置く。重要本文までfallbackに隠すとperceived speedが悪化する。
- 1秒未満でほぼ解決する状態に大きなskeletonやshimmerを出さない。flashが増えて体感が悪くなる。
- 2-10秒程度のfull page waitはskeletonが適する。module単位の未知の待ちにはspinner、10秒超やupload/import/exportにはprogress barとcancel/retry導線を使う。
- fallbackには最終UIと近い寸法を与える。Tailwindなら`min-h-*`, `h-*`, `aspect-*`, `grid-cols-*`, `table-fixed`, `animate-pulse motion-reduce:animate-none`などでCLSとmotion sensitivityを抑える。
- `role="status"` / `aria-live="polite"` を使うのは、focusを移さずに処理結果や待機状態を伝える必要がある場合。純粋なdecorative skeletonは`aria-hidden`にして、別途短いstatus textを置く。

### Layouts, route groups, and navigation continuity

- shared navigation、sidebar、filter state、audio/player、persistent shellは`layout.tsx`に置く。layoutはnavigation間でstateを保ち、再renderを避けるためのUX boundaryである。
- route groups `(marketing)`, `(app)`, `(admin)` はURLを変えずに責務やlayoutを分けるために使う。team都合だけで深くしすぎるとroute treeが読みにくくなる。
- multiple root layoutsは、別root間のnavigationがfull page loadになる。marketing siteとauthenticated appのように体験が明確に分かれる場合だけ採用する。
- `template.tsx`はnavigationごとにremountしたいUIに使う。form draft、open accordion、scroll containerを保ちたいなら`layout.tsx`、毎回resetしたいなら`template.tsx`を検討する。
- `params` / `searchParams` はNext.js 15以降のdocsではPromiseとして扱う。古い同期前提のコードを新規設計に持ち込まない。

### Caching, revalidation, and PPR

- `cacheComponents: true` を採用しているなら、cache可能なdata/component/pageに`use cache`を明示し、`cacheLife`でfreshness契約を表現する。
- CMS、catalog、public contentは`cacheTag`を付け、mutation後に`revalidateTag`でstale-while-revalidateする。ユーザー自身が直後に変更結果を見る必要がある投稿・設定・profile更新はServer Action内で`updateTag`を使う。
- `revalidatePath`はpath単位で広くinvalidateするため、tag設計ができるならtagを優先する。
- `cookies()`, `headers()`, user-specific auth, geo, A/B bucketingなどrequest-time dataはcached scopeの外で読み、必要ならargumentとして渡す。cached scope内に隠すとpersonalization漏れやbuild/runtime errorにつながる。
- `Date.now()`, `Math.random()`, non-deterministic fetch, short-lived cacheはstatic shellに入れない。Suspense内のdynamic holeとして扱い、fallbackがUX上意味を持つようにする。
- PPR routeのレビューでは「page sourceにどこまで有用なshellが入るか」を見る。shellが空、またはroot layoutの`<Suspense fallback={null}>`で`<body>`全体をrequest timeへ逃がしているなら、PPRの利点を潰している。

### Metadata, images, and fonts

- title, description, canonical, Open Graph, robotsは`metadata`または`generateMetadata`で管理し、root layoutに手書き`<head>`を置かない。
- metadataがroute paramsや外部dataに依存する場合だけ`generateMetadata`を使う。静的に決まるものは`metadata` objectにする。
- dynamic metadataはUIと別にstreamされ得る。share crawlerやbot向けにhead内metadataが必須の画面では、bot時の挙動とcacheを確認する。
- hero/LCP画像、product image、avatar gridは`next/image`を優先する。remote imageは`remotePatterns`を絞り、`width`/`height`または`fill`+`sizes`でCLSを防ぐ。
- `preload`/priority相当の扱いはLCP候補だけに限定する。複数画像を一斉に優先すると本当に重要なresourceが遅くなる。
- `next/font`でGoogle/local fontsをself-hostし、root layoutに適用する。variable fontを優先し、font weightを大量に増やさない。font変更によるCLSをLighthouseだけでなく実機表示で確認する。

### Navigation latency and interaction readiness

- internal navigationは`<Link>`を使う。`<a>`で書くとApp Routerのprefetch/client-side transitionの恩恵を失う。
- viewportに入る大量linkを一括prefetchするとnetwork/cacheを圧迫する。infinite listや巨大tableでは`prefetch={false}`またはhover-prefetchを検討するが、主要navigationでは安易に切らない。
- slow networkではprefetchがclick前に終わらない。`useLinkStatus`や小さなpending indicatorで100ms程度遅延して表示し、短い遷移でindicatorがちらつかないようにする。
- hydration完了前は`<Link>`もprefetchできない。client JSが大きいほどnavigation preparationも遅れるため、`@next/bundle-analyzer`、Chrome Performance、React DevTools Profilerでclient islandの重量を確認する。
- optimistic UIやServer Actionsを使う場合でも、最初のpaint feedbackを先に出す。INPを悪化させる同期validation、large JSON parse、chart render、table sortはworker化、server化、virtualization、transition化を検討する。

### Tailwind, Radix, shadcn implications

- Tailwind classは完全な文字列として書く。`bg-${color}-600`のような動的組み立てはproduction CSS欠落の原因になる。variant mapで`{ intent: "bg-blue-600 ..." }`のように静的classへ写像する。
- skeletonやfallbackはcomponentの最終寸法を固定する。`h-4 w-32`, `aspect-video`, `grid minmax`, `min-h-[...]`を使い、stream完了時にlayout jumpしないようにする。
- Radix primitiveはaccessibilityの実装を助けるが、bundle costはゼロではない。dialog/menu/selectを必要なrouteだけに置き、global client providerにまとめて全部読み込まない。
- shadcn/uiはcopy-in componentである。追加したcomponentの`"use client"`、Radix dependency、Tailwind class、ARIA labelをreview対象に含める。
- `Progress`はtask completionを表す時に使う。単なるroute waitには`Skeleton`または短いstatus indicatorを選ぶ。

## 4. Next.js implementation guidance

### Minimal client island

```tsx
// app/dashboard/layout.tsx - Server Componentのまま
import { AccountMenu } from "./account-menu"
import { Sidebar } from "./sidebar"

export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <>
      <Sidebar />
      <AccountMenu />
      <main>{children}</main>
    </>
  )
}
```

```tsx
// app/dashboard/account-menu.tsx
"use client"

import * as DropdownMenu from "@radix-ui/react-dropdown-menu"

export function AccountMenu() {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger>Account</DropdownMenu.Trigger>
      <DropdownMenu.Content>{/* interactive menu only */}</DropdownMenu.Content>
    </DropdownMenu.Root>
  )
}
```

Review question: `AccountMenu`のために`layout.tsx`全体へ`"use client"`を広げていないか。

### Route loading with stable skeleton

```tsx
// app/products/loading.tsx
import { Skeleton } from "@/components/ui/skeleton"

export default function Loading() {
  return (
    <main aria-busy="true" aria-describedby="products-loading">
      <p id="products-loading" className="sr-only" role="status">
        商品一覧を読み込んでいます。
      </p>
      <div aria-hidden="true" className="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
        {Array.from({ length: 8 }).map((_, index) => (
          <div key={index} className="space-y-3">
            <Skeleton className="aspect-[4/3] w-full rounded-md motion-reduce:animate-none" />
            <Skeleton className="h-4 w-3/4 motion-reduce:animate-none" />
            <Skeleton className="h-4 w-1/2 motion-reduce:animate-none" />
          </div>
        ))}
      </div>
    </main>
  )
}
```

Review question: fallbackが最終UIの情報階層と寸法を近似しているか。screen readerに無意味なgray boxを読ませていないか。

### Cache Components and dynamic holes

```tsx
// next.config.ts
import type { NextConfig } from "next"

const nextConfig: NextConfig = {
  cacheComponents: true,
}

export default nextConfig
```

```tsx
// app/products/page.tsx
import { Suspense } from "react"
import { cacheLife, cacheTag } from "next/cache"
import { cookies } from "next/headers"

export default function ProductsPage() {
  return (
    <>
      <h1>Products</h1>
      <ProductGrid />
      <Suspense fallback={<p role="status">あなた向けの条件を読み込んでいます。</p>}>
        <PersonalizedFilters />
      </Suspense>
    </>
  )
}

async function ProductGrid() {
  "use cache"
  cacheLife("hours")
  cacheTag("products")
  const products = await getPublicProducts()
  return <Grid products={products} />
}

async function PersonalizedFilters() {
  const theme = (await cookies()).get("theme")?.value
  return <Filters theme={theme} />
}
```

Review question: public cached dataとrequest-specific dataが同じcached scopeに混ざっていないか。

### Segment error recovery

```tsx
// app/products/error.tsx
"use client"

import { useEffect } from "react"

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  useEffect(() => {
    // error reporting serviceへ送る。画面には詳細を出さない。
    console.error(error)
  }, [error])

  return (
    <main>
      <h1>商品一覧を表示できません</h1>
      <p>通信状態を確認して、もう一度お試しください。</p>
      <button type="button" onClick={reset}>
        再試行
      </button>
    </main>
  )
}
```

Review question: error UIがsegment内で回復できるか。root layoutまで落としてglobal blankにしていないか。

## 5. Audit / review procedure

1. Route treeを描く。`app/`内の`layout.tsx`, `template.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, `page.tsx`, route groupsを一覧化し、どのUIがpreserved/remounted/streamed/error-boundary配下か確認する。
2. Server/Client境界を確認する。`"use client"`を検索し、root layout、large page、data-heavy component、providerに広がっていないか見る。Radix/shadcnのためだけに巨大subtreeをclient化していたら差し戻す。
3. Initial shellを確認する。production build後にpage sourceとslow 4Gで、header/main heading/key content/LCP candidateが早く出るか、fallbackが空でないか、PPRのstatic shellが有用かを見る。
4. Navigationを手で測る。主要link、dynamic route、戻る/進む、route group間移動をslow networkでクリックし、immediate feedback、layout preservation、focus位置、scroll挙動、full reloadの有無を確認する。
5. Hydration readinessを見る。Chrome Performanceでinitial load中にclick/keyboard操作を試し、INPを悪化させるlong task、large client bundle、third-party script、chart/table renderを特定する。
6. Cache freshnessを読む。`use cache`, `cacheLife`, `cacheTag`, `revalidateTag`, `updateTag`, `revalidatePath`を追い、product promiseに合うfreshnessか、personalized dataがcacheに混ざっていないか確認する。
7. Error/404を強制する。API failure、permission failure、missing slug、network timeoutを再現し、segment-local error UI、`notFound()`, retry, analytics/logging、sensitive error非表示を確認する。
8. Asset/headを確認する。LCP画像が`next/image`で適切な`width`/`height`/`sizes`を持つか、remote domainが絞られているか、fontが`next/font`でself-hostされているか、metadataがServer Component側で管理されているかを見る。
9. Accessibilityを通す。keyboard-onlyでfocus orderが意味を保つか、loading/status/errorがscreen readerに伝わるか、landmarkが重複しないか、motion-reduce時にshimmerが止まるか確認する。
10. Production差分を確認する。Tailwindの動的class欠落、bundle analyzerのclient JS増加、`next build`のuncached data outside Suspense error、crawler metadata、slow networkでのprefetch失敗をPRチェックに含める。

## 6. Common failure modes and anti-patterns

- `app/layout.tsx`に`"use client"`を付け、全routeをclient bundleに入れる。
- Theme/Auth/Query providerをrootで巨大に包み、server-renderできるnavigationやcontentまでhydrate対象にする。
- `loading.tsx`が`return null`、または中央spinnerだけで、最終画面の構造・寸法・進捗を何も伝えない。
- root layoutの`<body>`全体を`<Suspense fallback={null}>`で包み、static shellを失う。
- Cache Components有効時に、uncached runtime dataをSuspenseなしで読む。build/dev errorだけでなく、UX上もblocking renderになる。
- `use cache`内で`cookies()`, `headers()`, user id, locale, AB bucketを直接読む。personalized response leakやcache key誤設計の原因になる。
- mutation後に`revalidateTag`だけを使い、投稿者本人が直後に古い一覧を見る。read-your-own-writesには`updateTag`を検討する。
- route groupsで複数root layoutを作り、app内の通常導線にfull page reloadを混ぜる。
- `generateMetadata`で重い外部fetchを毎回行い、crawler/head品質やrendering latencyを悪化させる。cache、static metadata、parent metadataのmergeを検討する。
- `next/image`に`fill`を使うが`sizes`を指定せず、過大画像を配る。remote image hostを広く許可する。
- LCP以外の大量画像に`preload`/priority相当を付け、critical resourceの競合を作る。
- internal navigationを`<a href>`で書き、prefetch/client transitionを失う。
- `prefetch={false}`を全linkに入れ、主要導線の体感速度を落とす。
- Tailwind classを文字列補間で組み立て、productionでfallbackや状態色が消える。
- shadcn componentをcopyした後、`"use client"`、ARIA label、keyboard behavior、bundle impactをreviewしない。
- error UIにstack traceやbackend messageを表示する。productionでは詳細が隠れる前提で、digest/logging/retryを設計する。
- streamed `not-found`でも常にHTTP 404が返ると思い込む。SEO/analytics/monitoringでstatusだけを見る設計にしない。

## 7. Checklist

- [ ] `app/` route treeに、必要な`loading.tsx`, `error.tsx`, `not-found.tsx`がsegment粒度で配置されている。
- [ ] `"use client"`はstate/event/browser API/Radix/shadcn primitiveの最小wrapperに限定されている。
- [ ] shared layoutはnavigation間でpreserveしたいstateだけを持ち、multiple root layoutによるfull reloadを意図的に使っている。
- [ ] Suspense fallbackは空白ではなく、最終UIの構造と寸法を近似している。
- [ ] Cache Components採用時、cache可能なdata/componentは`use cache` + `cacheLife` + 必要な`cacheTag`を持つ。
- [ ] request-specific dataはcached scopeに混ざっていない。
- [ ] mutation後のfreshnessは`revalidateTag`/`updateTag`/`revalidatePath`の違いに沿って選ばれている。
- [ ] PPR/static shellにheading、landmark、主要navigation、優先contentが含まれている。
- [ ] internal linksは`<Link>`で、prefetch抑制は大量linkなど明確な理由がある。
- [ ] hydration前後のprimary interactionを実測し、INP 200ms以下を狙う設計になっている。
- [ ] LCP画像は`next/image`で寸法、`sizes`、remote allowlist、必要最小のpreloadが設定されている。
- [ ] fontsは`next/font`でself-hostされ、weight/subsetが過剰ではない。
- [ ] metadataは`metadata`/`generateMetadata`で管理され、root layoutに手書き`<head>`がない。
- [ ] loading/status/error/result updateはWCAG 4.1.3のstatus message観点で支援技術に伝わる。
- [ ] keyboard focus orderがvisual/DOM/route transition後も意味を保つ。
- [ ] Tailwind classは静的に検出可能で、motion-reduceやforced-colorなどの状態もreviewされている。

## 8. Sources

- Next.js Docs, Server and Client Components: https://nextjs.org/docs/app/getting-started/server-and-client-components
- Next.js Docs, Linking and Navigating: https://nextjs.org/docs/app/getting-started/linking-and-navigating
- Next.js Docs, `loading.js`: https://nextjs.org/docs/app/api-reference/file-conventions/loading
- Next.js Docs, `error.js`: https://nextjs.org/docs/app/api-reference/file-conventions/error
- Next.js Docs, `not-found.js`: https://nextjs.org/docs/app/api-reference/file-conventions/not-found
- Next.js Docs, `layout.js`: https://nextjs.org/docs/app/api-reference/file-conventions/layout
- Next.js Docs, Route Groups: https://nextjs.org/docs/app/api-reference/file-conventions/route-groups
- Next.js Docs, Caching with Cache Components: https://nextjs.org/docs/app/getting-started/caching
- Next.js Docs, Revalidating: https://nextjs.org/docs/app/getting-started/revalidating
- Next.js Docs, `use cache`: https://nextjs.org/docs/app/api-reference/directives/use-cache
- Next.js Docs, `cacheComponents`: https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents
- Next.js Docs, PPR Platform Guide: https://nextjs.org/docs/app/guides/ppr-platform-guide
- Next.js Docs, Metadata and OG images: https://nextjs.org/docs/app/getting-started/metadata-and-og-images
- Next.js Docs, Image Optimization: https://nextjs.org/docs/app/getting-started/images
- Next.js Docs, Image Component: https://nextjs.org/docs/app/api-reference/components/image
- Next.js Docs, Font Optimization: https://nextjs.org/docs/app/getting-started/fonts
- React Docs, Suspense: https://react.dev/reference/react/Suspense
- React Docs, Server Components: https://react.dev/reference/rsc/server-components
- web.dev, Interaction to Next Paint: https://web.dev/articles/inp
- web.dev, Optimize Interaction to Next Paint: https://web.dev/articles/optimize-inp
- web.dev, Reduce JavaScript payloads with code splitting: https://web.dev/articles/reduce-javascript-payloads-with-code-splitting
- W3C WAI, WCAG 2.2 Understanding Status Messages: https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
- W3C WAI, WCAG 2.2 Understanding Focus Order: https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html
- W3C WAI-ARIA APG, Landmark Regions: https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/
- Nielsen Norman Group, Response Time Limits: https://www.nngroup.com/articles/response-times-3-important-limits/
- Nielsen Norman Group, Skeleton Screens 101: https://www.nngroup.com/articles/skeleton-screens/
- Radix Primitives, Introduction: https://www.radix-ui.com/primitives/docs/overview/introduction
- shadcn/ui, Next.js installation: https://ui.shadcn.com/docs/installation/next
- shadcn/ui, Skeleton: https://ui.shadcn.com/docs/components/skeleton
- shadcn/ui, Progress: https://ui.shadcn.com/docs/components/progress
- Tailwind CSS, Detecting classes in source files: https://tailwindcss.com/docs/detecting-classes-in-source-files

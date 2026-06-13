# UI Pattern: Marketing Landing Pages and Conversion UX

調査日: 2026-06-13

## 1. このファイルを読むタイミング

Next.js で marketing LP、product page、pricing page、comparison page、campaign page、waitlist page、launch page、feature page、testimonial page、FAQ つきの conversion flow を設計・実装・レビューするときに読む。

特に次の判断が必要なときに使う。

- ファーストビューで何を言うべきか、何を下げるべきかを決める。
- hero、CTA、pricing、social proof、trust proof、FAQ、comparison の順序を決める。
- きれいなだけの AI-generated LP を、実際に意思決定を助けるページに直す。
- Next.js App Router の `metadata`、OG image、`next/image`、JSON-LD、sitemap、robots、Core Web Vitals を conversion UX の一部として扱う。
- Tailwind、Radix、shadcn/ui の部品を、marketing UI で過剰装飾ではなく明確な導線として使う。

## 2. Expert mental model

LP は「説得するページ」ではなく「訪問者が自分に関係あるかを低コストで判断するページ」。評価軸は美しさではなく、訪問者が次の質問に迷わず答えられるか。

- これは何か。
- 誰のためのものか。
- どんな結果が得られるか。
- なぜ信じてよいか。
- いくら、またはどれくらいの負担があるか。
- 次に何をすればよいか。
- その行動にリスクはあるか。

ファーストビューは広告の続きではなく、ページ全体の要約である。H1、subhead、visual proof、primary CTA、secondary CTA、最小の trust proof が、最初の viewport で同じ主張を支える必要がある。NN/g の eye-tracking 調査では、注意は依然としてページ上部に偏るため、重要な情報を「下にスクロールすればある」前提にしない。

よい LP は主張と証拠の密度が高い。抽象的な「効率化」「成長」「AI-powered」だけでなく、対象ユーザー、状況、before/after、実画面、実績、価格、制約、導入手順を見せる。反論処理は FAQ の最後に隠すのではなく、離脱が起きる箇所に近づける。

## 3. Decision rules

### ファーストビュー

- H1 は product / offer / category を明示する。抽象スローガンだけにしない。
- subhead は「対象ユーザー」「主要アウトカム」「差別化または制約」を 1 から 2 文で補う。
- hero visual はできるだけ product screenshot、workflow、before/after、real object、real place、customer result を使う。抽象イラスト、暗い雰囲気写真、意味の薄い dashboard mock は弱い。
- primary CTA は 1 つに絞る。secondary CTA は「Demo」「Docs」「Pricing」「Watch product tour」など、低意図ユーザーの情報探索を助けるものにする。
- ファーストビューだけで完結させず、次セクションの一部が見える高さにする。`min-h-screen` や `100vh` hero で下の証拠を完全に隠すと false floor になりやすい。
- hero 下の最初の proof は、ロゴ列よりも「誰が何を達成したか」が分かる証拠を優先する。ロゴだけの場合は業種・規模・利用文脈を補う。

### CTA と pricing

- CTA label は行動後の結果を表す。`Get started` だけでなく、必要なら `Start free trial`、`Book demo`、`View pricing`、`Create waitlist profile` のように具体化する。
- CTA は hero、主要 proof 後、pricing 後、FAQ 後に繰り返す。ただし全セクションに強い CTA を置くとスキャンの邪魔になる。
- pricing が意思決定の主な不安なら、価格を隠さない。最低価格、無料枠、試用条件、利用制限、追加費用、キャンセル条件のいずれかを上位で示す。
- sales-led の場合も「Contact us」だけにしない。対象企業規模、導入期間、必要情報、デモで分かること、概算レンジや pricing page へのリンクを出す。
- sticky CTA は mobile で有効だが、cookie banner、chat widget、focus ring、bottom navigation を覆わない。

### social proof と trust

- social proof は「近い人の証拠」が強い。同じ業種、同じ職種、同じ会社規模、同じ use case の証拠を優先する。
- testimonial は匿名の称賛より、氏名、役職、会社、利用前の課題、結果、許諾済み logo / avatar を含める。
- 数字の主張には母数、期間、測定方法を付ける。`10x faster`、`trusted by thousands`、`99% accuracy` を根拠なしに置かない。
- trust は badge を増やすことではない。design quality、upfront disclosure、current content、外部との接続、ポリシー、連絡先、実在性、誤字脱字のなさで作る。
- 外部レビュー、case study、security page、status page、GitHub、docs、public roadmap など、サイト外または検証可能な場所へのリンクは信頼に効く。
- compliance / security / partner badge は実在と許諾を確認する。AI が生成した架空ロゴや架空レビューは絶対に使わない。

### content hierarchy

基本順序は次を出発点にする。

1. Hero: offer、ICP、outcome、CTA、visual proof。
2. Proof strip: customer logos、metric、press、review、usage stat のうち最も強いもの。
3. Problem / stakes: 訪問者が既に感じている摩擦を短く確認する。
4. Solution mechanics: 何がどう働くか。抽象 feature ではなく workflow で見せる。
5. Outcome proof: before/after、case study、screenshots、具体的な KPI。
6. Feature details: 検討者が比較に使う仕様、integrations、permissions、limits。
7. Pricing / plans / packaging: 価格、条件、誰向けか、FAQ への接続。
8. Objection handling: security、migration、support、cancellation、data ownership。
9. Final CTA: 読後の状態に合う CTA。

短い campaign LP では 3 から 6 を圧縮してよい。複雑な B2B SaaS では proof、pricing、security、comparison を早めに出す。

### SEO と shareability

- H1、`title`、`description`、OG title、OG description は同じ promise を別の長さで表現する。検索用だけ別人格にしない。
- product / pricing / comparison / use-case ページは、それぞれ検索 intent が違う。1 枚の LP にすべてを詰め込むより、URL と metadata を分ける。
- Google Search はユーザーと検索エンジンの両方が content を理解できることを重視する。重要情報を client-only rendering、画像内テキスト、accordion 内だけに閉じ込めない。
- JSON-LD は実在する構造化情報にだけ使う。`Product`、`SoftwareApplication`、`Organization`、`FAQPage` などを使う場合は、画面上の内容と一致させる。
- campaign の A/B test は SEO を壊さない。alternate URL には canonical、temporary redirect は `302`、cloaking は不可、終了後は test code を消す。

### accessibility と inclusive conversion

- CTA、pricing toggle、FAQ accordion、testimonial carousel、modal は keyboard だけで到達・操作できる。
- 重要な CTA は 24 x 24 CSS px 以上の pointer target を最低ラインにし、実務上は mobile primary CTA を 44 px 前後以上の高さで設計する。
- 背景画像上の hero text は contrast を実測する。WCAG 2.2 AA の通常テキスト 4.5:1、大きいテキスト 3:1 を下回るなら、画像差し替え、overlay、solid band のいずれかで直す。
- testimonial carousel や logo carousel を自動再生する場合は pause / stop、keyboard 操作、状態伝達が必要。原則として conversion-critical proof は carousel に隠さない。
- Pricing card の「おすすめ」強調は screen reader でも分かる text を含める。色だけでプラン差を伝えない。
- `aria-label` で見た目の曖昧さを隠すより、visible text を具体化する。

## 4. Next.js implementation guidance

### App Router と metadata

- 静的 LP では `app/(marketing)/page.tsx` か route group を使い、route 単位で `metadata` を export する。`metadata` と `generateMetadata` は Server Components で使う。
- ページ固有の OG image が必要なら、`app/.../opengraph-image.jpg`、`twitter-image.jpg`、または `opengraph-image.tsx` を route に置く。route に近い file-based metadata がより具体的に効く。
- 動的な comparison / use-case ページで `generateMetadata` と page が同じ data を読む場合は、React `cache` などで重複 fetch を避ける。
- JSON-LD を inline `<script type="application/ld+json">` で出す場合、ユーザー入力や CMS 由来文字列の `<` を escape し、XSS をレビューする。

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Acme CRM for Field Sales Teams",
  description:
    "Plan routes, capture visit notes, and forecast pipeline from one mobile-first CRM for field sales teams.",
  alternates: {
    canonical: "https://www.example.com/",
  },
  openGraph: {
    title: "Acme CRM for Field Sales Teams",
    description:
      "A mobile-first CRM that helps field sales teams plan routes, capture notes, and forecast pipeline.",
    url: "https://www.example.com/",
    siteName: "Acme CRM",
    images: [{ url: "https://www.example.com/og.png", width: 1200, height: 630 }],
  },
  twitter: {
    card: "summary_large_image",
  },
};
```

### Hero image と LCP

- Hero visual が LCP になりそうなら `next/image` を使い、実際の表示幅に合う `sizes` を必ず書く。`fill` と responsive CSS を使う場合、`sizes` がないと不要に大きい画像を落としやすい。
- Next.js 16 docs では `priority` は deprecated で、`preload` が明示的な API。LCP 画像にだけ `preload` を検討する。複数の候補画像に乱用しない。
- LCP 画像を `loading="lazy"` にしない。web.dev は LCP 画像の lazy-load を明確な悪手として扱っている。
- CSS background image を hero の主画像にする場合、HTML から discoverable ではなくなりやすい。Next.js では `Image` を absolute / `fill` で置き、text layer を重ねる方が audit しやすい。
- A/B testing script、tag manager、heavy animation、video background で LCP element の DOM 挿入や描画を遅らせない。

```tsx
import Image from "next/image";

export function HeroVisual() {
  return (
    <div className="relative aspect-[16/10] overflow-hidden rounded-lg border bg-background">
      <Image
        src="/marketing/field-sales-dashboard.webp"
        alt="Field sales route plan and customer notes in Acme CRM"
        fill
        sizes="(max-width: 768px) 100vw, (max-width: 1200px) 52vw, 620px"
        preload
        className="object-cover"
      />
    </div>
  );
}
```

### Tailwind layout

- mobile-first で設計する。unprefixed class が mobile、`md:` 以降が広い画面という前提を守る。
- hero は `min-h-svh` や `min-h-[calc(100svh-4rem)]` を使えるが、下の proof section が少し見える余白を残す。`h-screen` 固定で content overflow を起こさない。
- H1 は `text-balance` を使うと短い heading の改行が安定しやすい。ただし長文を balance に任せず copy を短くする。
- Visual proof、video、screenshot、pricing card は `aspect-*`、`min-h-*`、`grid` tracks で安定寸法を持たせる。hover、badge、long label で layout shift しないようにする。
- component が埋め込まれる幅で見た目が変わるなら Tailwind v4 の `@container` / container query variants を検討する。viewport breakpoint だけで pricing card や proof card を設計しない。
- `text-[8vw]` のような viewport-based heading、negative letter spacing、極端な gradient palette は避ける。marketing らしさより可読性と信頼性を優先する。

### Radix / shadcn/ui

- CTA が navigation なら HTML としては link。shadcn/ui `Button` を使う場合は `asChild` で `Link` / `a` を子にし、`button` でページ遷移を偽装しない。
- FAQ は Radix Accordion / shadcn Accordion を使えるが、critical pricing、security、trial condition を FAQ の中だけに隠さない。
- Accordion heading level はページ構造に合わせる。Radix Accordion は `Accordion.Header` の `asChild` で適切な heading level に合わせられる。
- Dialog で demo form や newsletter form を出す場合、focus management、escape、戻り focus、form error を確認する。LP の primary conversion を modal の中だけに閉じ込めるなら mobile keyboard と scroll lock を必ず試す。
- logo cloud、testimonial、pricing の repeated cards は card 内 card にしない。section は full-width band、card は個別 item に限定する。

### Analytics と experimentation

- experiment は「どの不安を減らすか」「どの行動を増やすか」を仮説化してから実装する。色だけの button test を乱発しない。
- primary conversion だけでなく guardrail metric を置く。例: trial start が増えても activation、refund、sales-qualified rate、support tickets、unsubscribe が悪化していないかを見る。
- dark pattern を test しない。fake urgency、hidden fees、preselected add-ons、confusing cancellation、misleading scarcity、forced continuity は conversion gain でも採用不可。
- test script は LCP と hydration を汚しやすい。できるだけ server-side assignment、edge-safe cookie、CSS class switching、short-lived scripts にし、終了後に削除する。
- crawler にだけ別内容を出さない。Google Search Central の A/B testing guidance に従い、alternate URL には canonical、temporary redirect には `302` を使う。

## 5. Audit / review procedure

1. Offer brief を作る。ICP、traffic source、search intent、primary CTA、secondary CTA、pricing model、主要 objections、証拠 asset、法務・compliance 制約を 1 ページにまとめる。
2. 390 x 844、768 x 1024、1440 x 900、wide desktop で first viewport screenshot を見る。5 秒で「何か、誰向けか、何を得るか、次に何をするか」が言えないなら hero を直す。
3. H1 と CTA だけを抜き出して読む。抽象語を削っても意味が残るか、広告・SNS・検索 result の promise と一致するか確認する。
4. visual proof を検査する。実画面か、実利用シーンか、本文 claim を証明しているか、alt text が代替になるか、LCP として早く読み込まれるかを確認する。
5. proof chain をたどる。ロゴ、testimonial、case study、metric、security claim、integration claim の各要素に出典・許諾・リンク・日付があるかを見る。
6. content hierarchy をスキャンする。claim の直後に proof があるか、feature の前に problem が明確か、pricing 前に価値が伝わっているか、FAQ が objections を処理しているか確認する。
7. CTA map を作る。各 CTA の label、href、placement、intent level、analytics event、post-click state を一覧化し、矛盾や過剰配置を消す。
8. SEO を確認する。`metadata`、canonical、OG / Twitter image、favicon、sitemap、robots、JSON-LD、H1、internal links、crawlable content が route intent と一致しているか確認する。
9. Performance を測る。LCP target は p75 で 2.5s 以下を目安にし、DevTools / Lighthouse / PageSpeed Insights で LCP element、resource discovery、image priority、JS blocking、font loading を確認する。
10. Accessibility を通す。keyboard tab order、focus visible、heading order、landmark、link purpose、form labels、error message、contrast、target size、reduced motion を確認する。
11. Experimentation review をする。仮説、期間、サンプル、stop rule、guardrail、SEO handling、privacy / consent、dark pattern risk、test cleanup owner を確認する。

## 6. Common failure modes and anti-patterns

- H1 が「Build faster with AI」「Supercharge your workflow」のような汎用句で、誰向けの何かが分からない。
- hero visual が抽象 gradient、floating cards、stock photo、存在しない dashboard で、product proof になっていない。
- ファーストビューが 100vh で閉じ、下に proof があることを示さない。
- primary CTA が複数あり、`Start now`、`Get started`、`Book demo`、`Contact sales` が同じ強さで並ぶ。
- 価格が意思決定に重要なのに、pricing への導線が footer か FAQ にしかない。
- anonymous testimonial、架空ロゴ、根拠のない usage stat を使う。
- logo carousel が自動再生で、読めない、止められない、keyboard で触れない。
- LCP hero image を lazy-load する、CSS background に隠す、client-side script で後から挿入する。
- `next/image` の `fill` に `sizes` がなく、mobile でも巨大画像を落とす。
- marketing page 全体を `use client` にして、静的 content、metadata、SEO、LCP を犠牲にする。
- H1 や pricing details を画像内テキストだけで表現する。
- FAQ accordion に重要条件を隠し、初期状態では pricing、security、trial limit が見えない。
- comparison table が競合を歪めるだけで、選定基準を説明しない。
- CTA click だけを成功指標にし、activation、qualified lead、refund、support burden を見ない。
- A/B test が長期間残り、alternate URL、test script、stale copy が本番に残る。
- AI-generated copy が全セクションで同じ主張を言い換えるだけで、具体例、制約、証拠、次行動が増えない。

## 7. Checklist

### Strategy

- [ ] ICP、traffic source、search intent、primary conversion が明文化されている。
- [ ] H1 が product / offer / category を明示している。
- [ ] subhead が対象、outcome、差別化または制約を補っている。
- [ ] hero visual が claim を証明している。
- [ ] primary CTA は 1 つで、secondary CTA は情報探索の逃げ道になっている。

### Content and trust

- [ ] ファーストビューに最低 1 つの proof がある。
- [ ] 各 claim に証拠、出典、測定条件、または具体例がある。
- [ ] pricing、fees、trial、cancellation、security、support の不安に近い場所で答えている。
- [ ] testimonial / logo / badge は実在・許諾・リンクを確認済み。
- [ ] typo、broken link、古い年号、古い product screenshot がない。

### Next.js and SEO

- [ ] route ごとに `metadata` または `generateMetadata` があり、H1 と promise が一致している。
- [ ] canonical、OG image、Twitter card、favicon、sitemap、robots が確認済み。
- [ ] JSON-LD は画面上の内容と一致し、injection risk を escape している。
- [ ] crawlable な HTML に主要 copy、pricing summary、CTA、proof が含まれる。
- [ ] A/B test URL は canonical / `302` / cleanup を設計済み。

### Performance

- [ ] LCP element を特定し、p75 mobile / desktop で 2.5s 以下を目標に測定している。
- [ ] LCP image は discoverable で、lazy-load されていない。
- [ ] `next/image` の responsive hero には `sizes` がある。
- [ ] heavy third-party script、video background、animation、experiment script が initial render を塞いでいない。
- [ ] layout shift を起こす badge、image、font、pricing toggle がない。

### Accessibility and interaction

- [ ] CTA、nav、pricing toggle、FAQ、modal、form が keyboard で操作できる。
- [ ] focus visible と focus order が自然。
- [ ] contrast は通常 text 4.5:1、大きい text 3:1 を満たす。
- [ ] pointer target は最低 24 x 24 CSS px、primary mobile CTA は十分な高さと余白がある。
- [ ] carousel / animation は pause でき、reduced motion に配慮している。
- [ ] link text と button text は単独で目的が分かる。

## 8. Sources

- Next.js docs, Metadata and OG images: https://nextjs.org/docs/app/getting-started/metadata-and-og-images
- Next.js docs, Image Component: https://nextjs.org/docs/app/api-reference/components/image
- Next.js docs, JSON-LD: https://nextjs.org/docs/app/guides/json-ld
- Next.js docs, sitemap file convention: https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap
- Next.js docs, robots file convention: https://nextjs.org/docs/app/api-reference/file-conventions/metadata/robots
- web.dev, Largest Contentful Paint: https://web.dev/articles/lcp
- web.dev, Optimize Largest Contentful Paint: https://web.dev/articles/optimize-lcp
- Google Search Central, SEO Starter Guide: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
- Google Search Central, A/B Testing Best Practices for Search: https://developers.google.com/search/docs/crawling-indexing/website-testing
- W3C WAI, WCAG 2.2 Quick Reference: https://www.w3.org/WAI/WCAG22/quickref/
- W3C WAI, Carousels Tutorial: https://www.w3.org/WAI/tutorials/carousels/
- W3C WAI, Target Size Minimum: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- W3C WAI, Contrast Minimum: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- Nielsen Norman Group, Scrolling and Attention: https://www.nngroup.com/articles/scrolling-and-attention/
- Nielsen Norman Group, Social Proof in the User Experience: https://www.nngroup.com/articles/social-proof-ux/
- Nielsen Norman Group, Trustworthiness in Web Design: https://www.nngroup.com/articles/trustworthy-design/
- Radix Primitives, Accessibility: https://www.radix-ui.com/primitives/docs/overview/accessibility
- Radix Primitives, Accordion: https://www.radix-ui.com/primitives/docs/components/accordion
- shadcn/ui, Button: https://ui.shadcn.com/docs/components/radix/button
- shadcn/ui, Accordion: https://ui.shadcn.com/docs/components/radix/accordion
- Tailwind CSS, Responsive design: https://tailwindcss.com/docs/responsive-design
- Tailwind CSS, min-height: https://tailwindcss.com/docs/min-height
- Tailwind CSS, aspect-ratio: https://tailwindcss.com/docs/aspect-ratio
- Tailwind CSS, text-wrap: https://tailwindcss.com/docs/text-wrap
- Federal Trade Commission, Bringing Dark Patterns to Light: https://www.ftc.gov/reports/bringing-dark-patterns-light

# UI Pattern: Search, Filter, and Navigation

## When to read this file

- サイト内検索、command palette、faceted filter、sort、tab、sidebar、breadcrumb、global nav、mobile nav、pagination を設計・レビューするとき。
- Next.js App Router で `searchParams`、`useSearchParams`、`usePathname`、`useRouter`、`Link`、prefetching、loading UI を使うとき。
- 「ユーザーが今どこにいるか」「条件をどう変えたか」「戻れるか」「共有できるか」が曖昧な画面を直すとき。

## Expert mental model

Search、filter、navigation は別部品ではなく、ユーザーの情報探索ループを支える同じ仕組みである。

1. orient: 今いる場所、対象範囲、現在条件を理解する。
2. narrow: query、filter、sort、scope、category で候補を絞る。
3. inspect: 結果を比較し、detail に入る。
4. recover: 条件解除、戻る、breadcrumb、recent、saved view で迷子から戻る。
5. repeat: URL、保存ビュー、履歴、共有リンクで同じ状態を再現する。

実装エージェントは、検索欄や sidebar を置くだけでなく、このループが Back button、keyboard、screen reader、slow network、mobile、permission 差分でも壊れないかを見る。

## Search decision rules

- Search box はユーザーが検索を期待する画面で見える場所に置く。NN/g は検索を complex website の lifeline と表現しており、隠れた advanced search を既定導線にしない。
- Placeholder を label の代わりにしない。対象範囲、例、scope は label/help text/chip で示す。
- Global search と local table search を混同しない。scope が違う場合は `All docs`、`This project`、`Current table` のように明示する。
- Search は typo、synonym、prefix、exact match、ID検索、空白、全角半角、case sensitivity の扱いを決める。仕様が未定なら「検索品質の未決定事項」として戻す。
- Typeahead は候補数、highlight、keyboard selection、IME composition、loading、no suggestions、recent searches、clear button を持つ。
- Command palette は power-user 向けの補助導線であり、主要 nav の代替にしない。権限がない command、危険 command、destructive action は実行前に明確化する。
- 0 results は失敗ではなく回復画面にする。query 修正、filter 解除、scope 拡大、spelling hint、support escalation を出す。
- Search result は relevancy だけでなく、更新日、type、owner、status、matched field、highlight を必要に応じて示す。

## Filter and sort decision rules

- Filter category はユーザーの言葉で、予測可能、重複が少なく、優先順位があるものにする。内部 DB column 名をそのまま出さない。
- Filter value は count、disabled reason、selected state、search within filter、range validation を必要に応じて持つ。
- Applied filters は results の近くに常時表示する。filter panel を閉じても条件が見えること。
- `Clear all` は便利だが危険な場合がある。保存ビューや必須 scope を消してよいかを分ける。
- Advanced filters は隠してよいが、適用中の advanced 条件まで隠してはいけない。
- Sort は filter ではない。sort order が結果集合を変えないこと、filter が結果集合を変えることを UI 上で区別する。
- Tabs を filter のように使う場合、URL に反映し、現在 tab が reload / share / Back で復元されるようにする。
- Saved view は filter preset ではなく、column、sort、density、scope、visibility、notification まで含むことがある。何を保存するかを UI で明示する。

## Navigation decision rules

- Navigation は IA の写像であり、画面の都合で項目を増やさない。主要タスク、権限、頻度、階層を先に整理する。
- Global nav は現在地を示す active state を持つ。active 判定は pathname だけでなく route group、dynamic segment、settings subpage も考慮する。
- Sidebar は広く深い IA に強いが、content width を奪う。collapsed state では icon-only にしすぎず、tooltip、active state、keyboard focus、label の復元を確保する。
- Breadcrumb は primary nav ではなく location recovery である。階層が深い、一覧から詳細へ入る、settings 配下が複雑な場合に効く。
- Breadcrumb の current page は link にしない。WAI-ARIA APG は breadcrumb trail を親 page への link list として扱う。
- Mobile nav は desktop nav を単に hamburger に隠さない。主要 action、current location、search、account、back path がどこにあるかを再設計する。
- Menu は hover 依存にしない。tap/click、Esc、outside click、focus return、roving/Tab navigation を決める。
- Tabs は同一 context 内の sibling view に使う。route を跨ぐ重要 view なら URL と document title / metadata も更新する。
- Back button と in-app back を競合させない。detail drawer、modal route、wizard、filter apply で履歴がどう積まれるかを確認する。

## Next.js implementation guidance

- Standard navigation は `<Link>` を優先する。Next.js docs は `<Link>` を route 間 navigation の primary way とし、client-side navigation と prefetching を提供すると説明している。
- Programmatic navigation は Client Component の `useRouter` を使うが、Next.js docs は特別な理由がなければ `<Link>` 推奨としている。
- `useSearchParams` は Client Component hook で read-only。server page は `searchParams` prop で query を読み、data fetch / filtering を server 側に寄せる。
- `usePathname` / `useSearchParams` は Client Component が必要だが、Client Component は de-optimization ではない。小さい interactive island として閉じ込める。
- `cacheComponents` と dynamic params の組み合わせでは `usePathname` に Suspense boundary が必要な場合がある。navigation state component を小さくし、fallback が layout を壊さないようにする。
- Search/filter URL 更新は `URLSearchParams` で既存条件を保ちながら変更する。未知 param を落とす場合は意図的に行う。
- Query update のたびに page を `push` すると履歴が汚れる。typing/debounce は `replace`、明示的な apply/page move は `push` を検討する。
- Navigation pending state は page 全体ではなく、対象 link、tab、result region、pagination button の近くに出す。`aria-current`、`aria-busy`、status message の扱いを決める。
- Prefetching は体感速度を上げるが、重い dynamic route や大量 link で帯域/サーバー負荷を増やす。Next.js prefetching guide を確認し、必要なら manual prefetch にする。
- App Router navigation は server response、prefetching、streaming、client transition が絡む。slow network で `loading.tsx` / Suspense が期待通り表示されるか実機確認する。
- Route state に PII や秘密情報を入れない。URL は logs、analytics、support screenshots、browser history に残る。

## Accessibility and keyboard guidance

- Search input は visible label、clear button、submit button または明確な auto-submit 挙動を持つ。IME 入力中に勝手に検索を確定しない。
- Results count や filter 適用後の変化は必要に応じて polite live region で伝える。ただし typing 中に毎文字読み上げる設計は避ける。
- Breadcrumb は `<nav aria-label="Breadcrumb">` と ordered list を使い、current page を `aria-current="page"` で示す。
- Menu、tabs、combobox、dialog、grid を custom 実装する場合は WAI-ARIA APG の keyboard interaction に従う。実装できないなら native/select/link/button に戻す。
- Site nav に ARIA menu role を安易に使わない。application menu の keyboard model と website nav は違う。link + disclosure pattern で十分なことが多い。
- Focus indicator は sidebar collapsed、mobile drawer、command palette、filter popover でも消さない。
- Route transition 後の focus は放置しない。page title / main heading / result region のどこへ focus または announcement を移すかを flow ごとに決める。
- Touch target、hover-only submenu、horizontal scroll、sticky header が keyboard / screen reader の順序と矛盾しないか確認する。

## Audit procedure

1. 主要タスクを選び、global nav から目的画面に到達できるか確認する。
2. Search / filter / sort / pagination を操作し、URL、Back、reload、share link が自然に動くか見る。
3. 0 results、too many results、loading、error、permission-limited results、stale data を確認する。
4. Keyboard だけで nav、search、filter panel、result list、pagination、breadcrumb、command palette を操作する。
5. Screen reader 相当で input label、current nav item、applied filters、result count、current page が分かるか見る。
6. Mobile で search、filter summary、nav drawer、current location、primary action が同時に迷子にならないか見る。
7. Slow network と disabled JavaScript / hydration delay を想定し、Link、form submit、server-rendered fallback が最低限機能するか確認する。
8. Analytics で query text や URL params を送る場合、PII、consent、taxonomy、sampling を確認する。

## Common failure modes and anti-patterns

- Search と filter が URL に残らず、support に状態を共有できない。
- Advanced filter を閉じると適用中条件が見えず、ユーザーが結果の理由を失う。
- `router.push` を input `onChange` で毎回呼び、入力遅延と履歴汚染を起こす。
- Sidebar の active state が `/settings/team` で外れ、現在地が分からなくなる。
- Breadcrumb が履歴の代替として実装され、階層ではなく訪問順を表示する。
- Mobile で hamburger の中に search/filter/account/action をすべて押し込み、主要作業が見えない。
- Command palette に未権限 action が混ざり、実行後に error になる。
- ARIA menu/grid/tab role を付けたが keyboard model を実装していない。
- Result count、loading、0 results が視覚的にしか分からず、screen reader に変化が伝わらない。
- Prefetching で大量 route を温め、低速回線や metered network で逆に体感が悪化する。

## Checklist

- [ ] Search、filter、sort、pagination、tab は URL / Back / reload / share に対応している。
- [ ] Scope、applied filters、result count、current location が常に見える。
- [ ] Search と filter の意味、適用タイミング、解除方法が分かる。
- [ ] 0 results と error と permission-limited state が分かれている。
- [ ] `<Link>` と `useRouter` の使い分けが Next.js App Router の推奨に合っている。
- [ ] Query param は server 側で validate され、PII を含まない。
- [ ] Navigation は keyboard、touch、screen reader、mobile で破綻しない。
- [ ] Breadcrumb、tabs、menu、combobox、dialog は APG または native HTML の期待に沿っている。
- [ ] Slow navigation で pending / loading / streaming state が適切な範囲に出る。
- [ ] Analytics event は検索語や URL を無制限に送らず、privacy と taxonomy を確認している。

## Sources

- Nielsen Norman Group, "Search: Visible and Simple" (2001): https://www.nngroup.com/articles/search-visible-and-simple/
- Nielsen Norman Group, "Defining Helpful Filter Categories and Values for Better UX" (2018): https://www.nngroup.com/articles/filter-categories-values/
- Nielsen Norman Group, "Menu-Design Checklist: 17 UX Guidelines" (2024): https://www.nngroup.com/articles/menu-design/
- Nielsen Norman Group, "Breadcrumb Navigation Increasingly Useful" (2007): https://www.nngroup.com/articles/breadcrumb-navigation-useful/
- Nielsen Norman Group, "Basic Patterns for Mobile Navigation" (2015): https://www.nngroup.com/articles/mobile-navigation-patterns/
- WAI-ARIA APG, Patterns: https://www.w3.org/WAI/ARIA/apg/patterns/
- WAI-ARIA APG, Breadcrumb Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/
- Adrian Roselli, "Link + Disclosure Widget Navigation" (2019, updated 2021): https://adrianroselli.com/2019/06/link-disclosure-widget-navigation.html
- Next.js `<Link>` component, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/components/link
- Next.js `useRouter`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/functions/use-router
- Next.js `useSearchParams`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/functions/use-search-params
- Next.js `usePathname`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/functions/use-pathname
- Next.js Linking and Navigating guide, last updated 2026-03-31: https://nextjs.org/docs/app/getting-started/linking-and-navigating
- Next.js Prefetching guide: https://nextjs.org/docs/app/guides/prefetching
- UX Patterns, Command Palette: https://uxpatterns.dev/patterns/advanced/command-palette

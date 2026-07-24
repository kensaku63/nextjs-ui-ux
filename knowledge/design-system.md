# Design System

## 1. When to read this file

Next.js のプロダクト UI で、色・余白・文字・コンポーネント・テーマ・レスポンシブ・アクセシビリティの判断を再利用可能にしたいときに読む。特に次の作業では必読にする。

- `components/ui`、`components/primitives`、`components/patterns`、`app/globals.css`、`tailwind.config.*`、`components.json` を編集する。
- Tailwind の raw color や one-off `className` が増えて、画面ごとの見た目がばらついている。
- shadcn/ui、Radix Primitives、独自コンポーネントのどれを採用するか判断する。
- dark mode、density、responsive layout、loading/error/disabled/focus state を設計またはレビューする。
- visual regression、Storybook、Playwright screenshot の基準を作る。

## 2. Expert mental model

Design system は「きれいな UI キット」ではなく、プロダクトで正しい UI 判断を速く再現するための運用契約である。良い system は、アクセシビリティ、状態表現、レスポンシブ、テーマ、コード API、レビュー基準をコンポーネントに焼き込む。悪い system は、見た目だけを固定して、業務フローや情報設計の問題を隠す。

基本レイヤーは `raw value -> primitive token -> semantic token -> component token -> component -> pattern -> page`。実装 agent は、画面から直接 raw value に飛ばず、最小限でも semantic token と component API を通す。例: `#2563eb` ではなく `primary`、`primary-foreground`、`ring`、`destructive`、`muted-foreground` を使う。

Token 名は色相や気分ではなく役割で付ける。`blue-600` は実装値、`primary` は役割、`success` は意味、`button-primary-bg` は部品固有の派生である。プロダクトコードが使うべきなのは原則 semantic token で、component token は再利用部品の内部に閉じる。

Next.js App Router では、design system も Server Components を基本にする。状態、event handler、browser API、Radix の interactive primitive、theme toggle のように client-side JavaScript が必要な境界だけ `'use client'` にする。大きな layout や page shell を安易に Client Component にすると、system が性能劣化の温床になる。

## 3. Decision rules

### Adopt / adapt / create

- 既存の shadcn/ui + Radix で表現できる場合は、まず採用または薄い拡張にする。Dialog、Popover、DropdownMenu、Select、Tabs、Accordion、Tooltip のような複雑な keyboard/focus semantics を独自実装しない。
- 独自 component は、同じ問題が 3 回以上出ていて、props API、状態表、アクセシビリティ、visual regression を同時に保守できるときだけ作る。
- 画面が 1 回限り、検証中、または情報設計が未確定なら full design system 化しない。小さな semantic token と既存 component の組み合わせで止める。
- library を「採用」するだけでは system にならない。命名、使用条件、禁止事項、状態 matrix、テスト、更新手順がない場合は単なる部品置き場である。

### Design tokens

- token は `core`、`semantic`、`component` に分ける。`core` は `neutral-950` や spacing scale のような材料、`semantic` は `background` や `destructive` のような役割、`component` は `button-primary-hover-bg` のような局所契約。
- product code で raw color、hex、arbitrary OKLCH、`bg-blue-600` を直接使わない。例外は spike、外部ブランド asset、データ可視化の一時調査だけで、残すなら semantic token に昇格する。
- shadcn/ui の標準 token は `background/foreground`、`card/card-foreground`、`popover/popover-foreground`、`primary/primary-foreground`、`secondary/secondary-foreground`、`muted/muted-foreground`、`accent/accent-foreground`、`destructive`、`border`、`input`、`ring`、`chart-*`、`sidebar-*` を軸にする。
- 色 token は light/dark の両方で検証する。text は WCAG 2.2 AA の 4.5:1、大きな text は 3:1、UI component の境界・状態・icon など non-text contrast は 3:1 を最低基準にする。
- error、warning、success、info は色だけで伝えない。icon、文言、border、status text、`aria-invalid`、`aria-describedby` をセットにする。
- Design Tokens Community Group の format は有用な共通語だが、2026-06-13 時点の公開 draft は preview であり W3C Standard ではない。実装の正規仕様として盲信しない。

### Spacing, type, radius, density

- spacing は原則 4px 系の scale に寄せる。one-off `mt-[17px]` は、外部 asset の alignment など理由が説明できる場合だけ許可する。
- type scale は「見出しの階層」と「UI control の密度」を分ける。dashboard や settings の panel 内で hero size を使わない。
- line-height は本文で読みやすさを優先し、UI label だけを詰める。text resize 200% と 320 CSS px 相当の reflow で壊れないか見る。
- density は `comfortable`、`compact`、`spacious` のような mode として設計する。個々の画面で padding を削って密度を作ると target size と可読性が崩れる。
- pointer target は WCAG 2.2 AA の 24x24 CSS px を最低線、touch-heavy UI や primary action は 44x44 CSS px 以上を実務基準にする。
- radius は `--radius` から派生させる。card、input、button、popover で別々の丸みを raw value 指定しない。

### Component state matrix

各 component は最低でも次の状態を持つ。見た目だけでなく、DOM 属性、keyboard 動作、screen reader への伝達、pointer 動作、animation、loading 中の二重送信防止まで定義する。

| State | 実装で確認すること |
| --- | --- |
| default | semantic HTML、accessible name、初期 contrast、サイズ、layout shift の有無 |
| hover | hover でしか情報を出していない箇所がないか、touch で同等に使えるか |
| focus-visible | `outline`/`ring` が見え、sticky header や overlay に隠れないか |
| active/pressed | `aria-pressed`、`data-state`、押下 feedback が意味と一致するか |
| disabled | native `disabled` か `aria-disabled` かを使い分け、focus 可否と tooltip 方針を明示する |
| loading/pending | 二重 submit を防ぎ、spinner だけでなく text または `aria-busy`/status を検討する |
| invalid/error | `aria-invalid`、error message、`aria-describedby`、色以外の手がかりを持つか |
| selected/checked/open | `aria-selected`、`aria-checked`、`data-state`、keyboard navigation が合うか |
| readonly | disabled と混同せず、copy/select できる必要があるか |
| empty/skeleton | data absence、loading、permission denied、filtered zero results を区別する |

### Theming and dark mode

- dark mode は component ごとの `dark:bg-*` 乱用ではなく、同じ semantic token を `.dark` や `[data-theme=dark]` で上書きする。
- Tailwind の dark variant は既定では `prefers-color-scheme` に従う。manual toggle を使うなら selector/attribute driven に変え、Next.js では `next-themes` のような provider で初期 theme と hydration mismatch を管理する。
- `ThemeProvider` は Client Component だが、root layout 全体を Client Component にしない。`app/layout.tsx` の `<html>` と `<body>` は Server Component のまま、provider を body 内に薄く挟む。
- theme switch は「light / dark / system」の 3 状態を扱う。system を削るなら、ユーザーの OS 設定を上書きする理由が必要。
- dark mode では shadow に頼りすぎない。暗色背景では border、surface elevation、contrast、focus ring を再調整する。

### Responsive rules

- Tailwind は mobile-first。base class は小さい viewport、`sm:` 以降は拡張として書く。
- breakpoint は「端末名」ではなく「content が壊れる幅」で決める。card grid、table、form、navigation、sidebar ごとに崩れる点を screenshot で確認する。
- responsive で機能を消さない。desktop にある action、help、error recovery、filter が mobile で到達不能なら system の失敗。
- 横 scroll は data table、map、timeline など二次元性が意味を持つ UI だけに限定し、それ以外は 320 CSS px 相当の reflow を満たす。
- container 内で再利用される component は viewport breakpoint だけに依存しない。必要なら container query か親からの density/size prop を検討する。

### Tailwind architecture

- Tailwind v4 系では design token を CSS の `@theme` / `@theme inline` に置く。Tailwind v3 の project では `tailwind.config.*` を使う。必ず project の実バージョンを確認してから編集する。
- Next.js では global CSS と Tailwind stylesheet は root layout から読まれる entry に集約する。CSS import order が production build で変わる問題を避けるため、global CSS は token、base、reset、本当に global な layer に限定する。
- shadcn/ui を使う場合、`components.json` の `tailwind.cssVariables` を前提に `bg-background`、`text-foreground`、`border-border`、`ring-ring` のような semantic utility を使う。
- `className` は layout の調整に使い、component の色・typography・状態を画面側で上書きしない。必要なら variant を追加し、component source と Storybook を更新する。
- variant は `class-variance-authority` などで `variant`、`size`、`density`、`tone` を型付き union にする。`primary destructive compact loading iconOnly` の boolean 爆発を避ける。
- conditional class は `cn()` に寄せる。template literal の複雑な三項演算子が増えたら variant 設計に戻す。
- shadcn/ui 方針では、spacing は `gap-*` を優先し、同じ幅高は `size-*`、長文省略は `truncate` を使う。raw `space-x-*`/`space-y-*` や icon の個別 sizing override は component contract を壊しやすい。
- `cn()`（`clsx` + `tailwind-merge`）は variant 単位でグループ化して重複排除する。component 側のベースクラスに `sm:max-w-sm` のような **variant 付き** utility があるとき、呼び出し側で無印の `max-w-[...]` を渡しても打ち消せない（variant なし/ありは別グループ扱いのため）。CSS の source 順で variant 側が勝ち、`sm` 以上の viewport でだけ意図と逆の幅になる回帰を生む。ベースの utility と同じ variant 接頭辞を付けて override する（例: `DialogContent`/`SheetContent` のデフォルトが `sm:max-w-sm` なら、上書きは `sm:max-w-2xl` のように `sm:` を付ける。無印 `max-w-2xl` だけでは効かない）。疑わしいときは `twMerge(base, override)` を実際に評価して結果を確認する。

### shadcn/ui and Radix primitives

- shadcn/ui は package ではなく、component source を project に取り込むモデルである。導入後は自分たちの codebase として review、test、update する。
- Radix Primitives は unstyled で、accessibility、role/aria、focus management、keyboard navigation の多くを提供するが、overlay の寸法、scroll area、z-index strategy、animation、surface token、focus ring は実装側の責任である。
- Radix の state は `data-state` などに出る。Tailwind では `data-[state=open]:...`、`aria-invalid:...`、`disabled:...`、`focus-visible:...` を使って状態 matrix と同期させる。
- `Dialog`、`Sheet`、`Drawer` は必ず title を持つ。視覚的に不要なら `sr-only` や Radix `VisuallyHidden` を使う。close button は accessible name を持つ。
- `asChild` を使うときは、渡す子が正しい semantic element、ref forwarding、event propagation、keyboard behavior を保っているか確認する。`div` を button に見せるだけの実装は禁止。
- Select、DropdownMenu、Command、Tabs、NavigationMenu は item/group/list の構造を崩さない。見た目のために primitive の階層を削ると keyboard navigation と screen reader context が壊れる。
- Button に独自の `isLoading` prop を生やす前に、`disabled`、`aria-busy`、`Spinner`、icon slot、children の組み合わせで表現できるか確認する。

## 4. Next.js implementation guidance

### File and ownership layout

- `app/globals.css`: Tailwind import、theme token、base layer、global focus ring。screen 固有 style を入れない。
- `components/ui/*`: shadcn/ui または最小 primitive wrapper。低レベルで再利用されるものだけ。
- `components/primitives/*`: product 固有だが低レベルな primitive。例: `StatusBadge`、`FieldError`、`IconButton`。
- `components/patterns/*`: workflow に近い reusable pattern。例: `SettingsSection`、`DataTableToolbar`、`EmptyState`。
- `lib/ui/variants.ts` または component 横: `cva` variant 定義。画面側で class をばらまかない。
- `stories/*` または `*.stories.tsx`: variant、state、theme、density、viewport の visual regression seed。

### Server / Client boundary

Next.js App Router では layout と page は既定で Server Components。data fetching、static shell、typography、token-driven layout は server 側に残す。`'use client'` は event handler、state、effect、browser API、theme provider、Radix interactive component などが必要な leaf にだけ置く。

Client Component に渡す props は serializable にする。function、class instance、非 serializable object を Server Component から渡さない。design system component の API は `variant="destructive"`、`size="sm"`、`disabled` のような serializable primitives を基本にする。

### Token scaffold example

Tailwind v4 + shadcn/ui では、概念的には次の形を基準にする。実際の token 値は product の contrast audit 後に決める。

```css
@import "tailwindcss";
@import "shadcn/tailwind.css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --radius-md: calc(var(--radius) * 0.8);
  --radius-lg: var(--radius);
}

:root {
  --radius: 0.625rem;
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --border: oklch(0.922 0 0);
  --input: oklch(0.922 0 0);
  --ring: oklch(0.708 0 0);
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  --primary: oklch(0.922 0 0);
  --primary-foreground: oklch(0.205 0 0);
  --border: oklch(1 0 0 / 10%);
  --input: oklch(1 0 0 / 15%);
  --ring: oklch(0.556 0 0);
}
```

### Component API guidance

Button の API は command の意味を表す。

```tsx
<Button variant="destructive" size="sm" disabled={isPending} aria-busy={isPending}>
  {isPending ? <Spinner data-icon="inline-start" /> : null}
  Delete project
</Button>
```

レビュー観点:

- `variant` は visual style ではなく intent と emphasis を表しているか。例: `primary`、`secondary`、`ghost`、`destructive`。
- `size` と `density` は target size を壊していないか。
- loading 中も label が残り、操作結果が分かるか。
- `disabled` にした理由をユーザーが理解できるか。権限不足なら disabled より説明付きの affordance が必要なことがある。

Form control は label、description、error を部品 contract に含める。`aria-invalid` は control、invalid visual state は wrapper、message linkage は `aria-describedby` で結ぶ。

Overlay は focus lifecycle を必ず見る。open 時の初期 focus、Tab trap、Esc、outside click、close 後の focus return、scroll lock、mobile viewport、reduced motion を state matrix に含める。

## 5. Audit / review procedure

1. Inventory: `rg "#[0-9a-fA-F]{3,8}|bg-[a-z]+-[0-9]{2,3}|text-[a-z]+-[0-9]{2,3}|dark:|style=\\{\\{" app components` で raw styling を洗う。
2. Token mapping: raw value を `core`、`semantic`、`component` に分類し、product code が直接 core に依存している箇所を減らす。
3. Contrast: `background/foreground`、`muted/muted-foreground`、`primary/primary-foreground`、`destructive`、`ring`、`border`、`input` を light/dark で測る。
4. State matrix: Button、Input、Select、Dialog、DropdownMenu、Tabs、Table row、Toast、Empty state の default/hover/focus/active/disabled/loading/error/open/selected を Storybook または fixture page で並べる。
5. Keyboard audit: Tab order、focus-visible、Esc、arrow key navigation、typeahead、focus return、no keyboard trap を実機ブラウザで確認する。
6. Responsive audit: 320px、375px、768px、1024px、1440px、200% zoom、long localized text、empty/error/loading data で破綻を見る。
7. Next.js boundary audit: `use client` が layout 全体に広がっていないか、interactive leaf に閉じているか、Client Component props が serializable かを読む。
8. Visual regression: Storybook の component snapshot と Playwright の key route screenshot を分ける。OS/browser/font 差で揺れるため baseline と CI 環境を固定する。
9. UX usefulness: component 数、variant 数、one-off override 数、UI bug 再発率、PR review 時間、実装者が迷った箇所を見て、system が判断を減らしているか評価する。

Code review questions:

- この画面は既存 component/pattern で表現できるか。できないなら新規 abstraction の再利用見込みはあるか。
- raw color、raw spacing、arbitrary value は semantic token にすべきではないか。
- state は mouse、keyboard、touch、screen reader で同じ意味になるか。
- disabled、loading、empty、error、permission denied を混同していないか。
- dark mode と density は component 内の token contract で動くか、画面側 override でしか動かないか。
- Server Component で済む UI を Client Component にしていないか。
- visual regression の baseline 更新は意図された UI 変更として review されているか。

## 6. Common failure modes and anti-patterns

- Token soup: `primary-2`、`blue-new`、`card-bg-2` のような意味不明 token が増え、誰も使い分けを説明できない。
- Semantic bypass: design system component の外で `bg-zinc-950 text-white dark:bg-white` のような raw theme を直接書く。
- Dark-mode fork: light と dark で別 component のように class を分岐し、状態追加時に片方だけ壊れる。
- Focus erasure: `outline-none` を入れて代替 focus ring を定義していない。sticky header、toast、bottom bar が focus indicator を隠す。
- Disabled opacity only: `opacity-50` だけで操作不能に見せ、実際には click できる。または `disabled` にして説明も recovery もない。
- Color-only state: error/success/selected/required を色だけで示す。
- Primitive breakage: Radix/shadcn の parts を見た目のために削り、Title、Description、Group、Trigger、Portal、Close、Label の関係を壊す。
- Boolean explosion: `isPrimary isSmall isDanger isLoading isActive isCompact` が増え、組み合わせが未定義になる。
- Density as squeeze: compact mode で padding だけ削り、target size、line-height、focus ring、hit area が基準未満になる。
- Visual regression theater: screenshot はあるが state、dark、mobile、error、long text を撮っていない。baseline 更新が review されない。
- System-as-bottleneck: 小さな UX 改善も design system 変更待ちになり、現場が one-off override で回避し始める。
- Component library without patterns: Button や Card はあるが、settings form、data table toolbar、filter empty state、confirmation flow のような業務 pattern がない。

## 7. Checklist

- [ ] Product code は semantic token を使い、raw color/spacing は理由付きの例外に限られている。
- [ ] Light/dark の token pair は text 4.5:1、large text 3:1、UI state 3:1 を満たす。
- [ ] Button/Input/Dialog/Select/Tabs/Table/Toast/Empty state に state matrix がある。
- [ ] Focus-visible は見え、隠れず、選択状態と区別できる。
- [ ] Pointer target は最低 24x24 CSS px、主要 touch target は 44x44 CSS px を目安にしている。
- [ ] Next.js の `'use client'` は interactive leaf に限定され、theme provider も薄い client wrapper になっている。
- [ ] shadcn/ui component は source として review され、local override が component contract に反映されている。
- [ ] Radix primitive の `data-state`、accessible label、keyboard behavior、focus return を壊していない。
- [ ] Responsive で機能が消えず、320 CSS px 相当と 200% zoom で主要 flow が使える。
- [ ] Storybook または fixture に variant/state/theme/density/viewport が並び、Playwright/Chromatic 等で visual changes を review している。
- [ ] Design system の採用が UX を助けているか、one-off override 数、component 重複、UI bug、実装速度で定期的に見直している。

## 8. Sources

Last checked: 2026-06-13.

- Next.js CSS: https://nextjs.org/docs/app/getting-started/css
- Next.js Server and Client Components: https://nextjs.org/docs/app/getting-started/server-and-client-components
- Next.js `use client`: https://nextjs.org/docs/app/api-reference/directives/use-client
- Next.js `layout.js`: https://nextjs.org/docs/app/api-reference/file-conventions/layout
- Tailwind CSS theme variables: https://tailwindcss.com/docs/theme
- Tailwind CSS dark mode: https://tailwindcss.com/docs/dark-mode
- Tailwind CSS responsive design: https://tailwindcss.com/docs/responsive-design
- Tailwind CSS hover, focus, and states: https://tailwindcss.com/docs/hover-focus-and-other-states
- shadcn/ui theming: https://ui.shadcn.com/docs/theming
- shadcn/ui dark mode for Next.js: https://ui.shadcn.com/docs/dark-mode/next
- shadcn/ui Dialog: https://ui.shadcn.com/docs/components/dialog
- shadcn/ui Button: https://ui.shadcn.com/docs/components/button
- Radix Primitives accessibility: https://www.radix-ui.com/primitives/docs/overview/accessibility
- Radix Primitives styling: https://www.radix-ui.com/primitives/docs/guides/styling
- Radix Primitives Dialog: https://www.radix-ui.com/primitives/docs/components/dialog
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- WAI-ARIA Authoring Practices patterns: https://www.w3.org/WAI/ARIA/apg/patterns/
- WAI-ARIA keyboard interface practice: https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/
- Nielsen Norman Group, Design Systems 101: https://www.nngroup.com/articles/design-systems-101/
- Playwright visual comparisons: https://playwright.dev/docs/test-snapshots
- Storybook visual tests: https://storybook.js.org/docs/writing-tests/visual-testing
- Design Tokens Format Module draft: https://www.designtokens.org/tr/drafts/format/
- U.S. Web Design System design tokens: https://designsystem.digital.gov/design-tokens/

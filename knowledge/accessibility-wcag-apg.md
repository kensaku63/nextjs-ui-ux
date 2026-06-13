# Accessibility: WCAG, APG, Keyboard, Screen Readers

Last researched: 2026-06-13

## When to read this file

- Next.js の画面、フォーム、ナビゲーション、モーダル、ドロップダウン、combobox、検索候補、toast、loading UI、skeleton、animation を実装またはレビューするとき。
- shadcn/ui、Radix Primitives、Headless UI、React Aria などの既製 primitive を使うが、アプリ側の composition、ラベル、focus、routing、streaming で壊していないか確認するとき。
- WCAG 2.2 AA を満たす必要がある UI で、どの失敗が自動検査ではなく手動 keyboard / screen reader 確認を要するか切り分けるとき。

## Expert mental model

Accessibility は「最後に axe を通す」作業ではない。UI component の contract は、見た目、状態、入力方法、DOM semantics、focus movement、announcement、routing 後の文脈復元まで含む。

WCAG は合否判定の基準、WAI-ARIA APG は custom widget の操作仕様、HTML は最初の実装手段として扱う。ARIA は semantic patch であり、native behavior を作らない。`role="button"` を付けた瞬間に、Enter / Space、disabled、focus ring、name、pressed state などの約束も実装責任になる。

Next.js App Router では、server-rendered HTML、Client Component hydration、client-side transition、streaming fallback、shared layout の保持が accessibility state に影響する。特に `document.title`、`h1`、focus target、live region、`aria-busy`、hydration 前の interactive state が不整合になると、画面は見えていても assistive technology には「変化が分からない」「操作できない」「別の名前に聞こえる」状態になる。

## Decision rules

- Baseline は WCAG 2.2 AA。AAA は法的 baseline にしないことが多いが、focus appearance、reduced motion、animation suppression、large targets は安価に満たせるなら設計要件に入れる。
- ARIA の前に HTML を選ぶ。link は `<a>` / `next/link`、action は `<button>`、form control は `<input>` / `<select>` / `<textarea>`、group は `<fieldset>` + `<legend>`、details disclosure は `<details>` + `<summary>` を第一候補にする。
- custom widget は APG の該当 pattern を満たせないなら作らない。menu、combobox、grid、tree、tabs は keyboard contract が重い。
- visible label があるなら accessible name にも同じ文字列を含める。WCAG 2.5.3 Label in Name の観点で、`aria-label="Delete item"` が見た目の「削除」とずれる UI は speech input と screen reader の両方で壊れる。
- `aria-label` は最後の手段。visible text、`<label>`, `aria-labelledby` の順に検討する。`placeholder` と `title` を label 代替にしない。
- focus ring を消さない。`outline-none` / `focus:outline-none` を使うなら、同等以上の `focus-visible` ring と 3:1 以上の差を実装する。
- `tabindex` は原則 `0` または `-1` だけ。正の `tabindex` は DOM order と screen reader reading order を分離するので禁止扱いにする。
- hover だけで出る情報は focus でも出す。hover/focus で出る popover は dismissible、hoverable、persistent であることを確認する。
- motion は opt-in と考える。重要でない移動、parallax、auto-scroll、scale/translate animation は `prefers-reduced-motion` で止める。Tailwind では `motion-safe:*` を既定にし、必要な解除に `motion-reduce:*` を使う。
- color は state の唯一の手掛かりにしない。error、selected、active、required、success は text、icon、border、shape、programmatic state も併用する。

## WCAG 2.2 anchors to remember

- 1.3.1 Info and Relationships: 見た目の構造は semantic にも表す。heading、landmark、list、table、label、fieldset を崩さない。
- 1.3.5 Identify Input Purpose: user data を集める input には適切な `autocomplete` を付ける。OTP、email、name、address、tel、current-password/new-password など。
- 1.4.1 Use of Color: 色だけで状態を伝えない。
- 1.4.3 Contrast Minimum: 通常 text は 4.5:1、large text は 3:1。brand color や disabled 風 opacity で本文を読めなくしない。
- 1.4.10 Reflow / 1.4.12 Text Spacing: 320 CSS px 相当、200% zoom、user text spacing で content や controls が欠けない。
- 1.4.11 Non-text Contrast: icon button、input border、focus indicator、chart mark など UI component の識別に必要な非 text も 3:1 を見る。
- 2.1.1 Keyboard / 2.1.2 No Keyboard Trap: 全機能を keyboard で実行でき、trap から Escape や通常 navigation で抜けられる。
- 2.2.2 Pause, Stop, Hide: moving / blinking / auto-updating content は停止できる。carousel、ticker、auto-refresh dashboard は対象。
- 2.3.1 Three Flashes or Below Threshold: 1 秒に 3 回を超える flashing を入れない。red flash は特に避ける。
- 2.4.1 Bypass Blocks: `main` への skip link を用意し、focus 時に見えるようにする。
- 2.4.2 Page Titled: route ごとに topic/purpose が分かる title を設定する。Next.js route announcer にも効く。
- 2.4.3 Focus Order: keyboard order は DOM order と一致させる。CSS `order`、absolute positioning、portal で視覚順だけ変えたら手動確認する。
- 2.4.7 Focus Visible / 2.4.11 Focus Not Obscured: focus は見え、sticky header、toast、command bar、bottom sheet に完全に隠れない。
- 2.5.7 Dragging Movements / 2.5.8 Target Size Minimum: drag only にせず button 操作も用意する。target は原則 24 x 24 CSS px 以上、隣接 target と間隔を確保する。
- 3.2.1 On Focus / 3.2.2 On Input: focus しただけ、選択しただけで page transition や destructive action を起こさない。必要なら事前説明と explicit submit を置く。
- 3.3.1 Error Identification / 3.3.2 Labels or Instructions / 3.3.3 Error Suggestion: error は text で出し、field と programmatic に関連付け、修正方法を伝える。
- 4.1.2 Name, Role, Value / 4.1.3 Status Messages: interactive component の name/role/state/value を AT が取得でき、非 focus の status change は live region 等で伝わる。

## Native HTML-first design

- Clickable `div` / `span` は原則不可。action は `<button type="button">`、submit は `<button type="submit">`、navigation は `<Link href>` または `<a href>`。
- nested interactive は禁止。`<Link><button>...</button></Link>`、`<button><a>...</a></button>`、Radix `asChild` に複数 child や interactive child を渡す実装は hydration error と accessibility failure の両方になりやすい。
- icon-only button は visible text がないので `aria-label` が必要。隣に tooltip があるだけでは name にならない。decorative `svg` は `aria-hidden="true"` にする。
- label は control と明示的に結び付ける。React/Next.js では `id` / `htmlFor` を安定させる。random id、time-based id、client-only id 差分は hydration mismatch と label 断絶を起こす。
- group label は `fieldset` + `legend`。radio group、checkbox group、shipping/billing address のまとまりは `div` + heading だけにしない。
- hidden text は `display:none` / `visibility:hidden` では AT からも消える。screen-reader-only text は project の `sr-only` utility を使う。ただし interactive element 自体を visually hidden にして操作させる設計は避ける。

## Next.js implementation guidance

### Page structure and routing

- App Router の `layout.tsx` に skip link、stable landmarks、`<main id="main">` を置く。route segment が変わっても main landmark が消えない設計にする。
- 各 route は unique な `metadata.title` または `generateMetadata` と、ページ内容を表す一つの primary `h1` を持つ。Next.js の route announcer は client-side transition 後に `document.title`、次に `h1`、最後に pathname を見て announcement するため、title/h1 が generic だと「変化したが何のページか分からない」。
- `next/link` は underlying `<a>` なので link として実装する。action button の代用にしない。外部 URL、新規 tab、download は通常の anchor semantics と accessible name を確認する。
- sticky header がある場合、`html { scroll-padding-top: ... }` または target 側の `scroll-margin-top` を設定する。Next.js の scroll management や hash navigation 後に focus/target が header の裏に隠れると WCAG 2.4.11 を落とす。
- query-only update、sort、filter、pagination を `window.history.pushState` / `router.push` で行う場合、ページ全体の route announcement に頼らない。結果件数や sort 変更は `role="status"` などで短く伝え、focus を不用意に奪わない。

### Streaming, Suspense, loading UI

- `loading.tsx` は route segment を Suspense boundary で包み、fallback を即時表示する。fallback は軽量で、focusable placeholder を含めない。skeleton の fake headings、fake buttons、fake form fields は `aria-hidden="true"` にする。
- loading 中にユーザーが操作すべき region は `aria-busy="true"` を検討する。長い navigation や mutation は visual spinner だけでなく `role="status"` / `aria-live="polite"` で「保存中」「検索中」「結果 12 件」などを伝える。
- shared layout は interactive のまま残るため、route segment だけが loading のときに nav や previous page action が古い state を操作しないか確認する。disabled にするなら native `disabled`、または `aria-disabled` と click/key suppression をセットで行う。
- Suspense fallback から real content へ swap される瞬間に focus された node が unmount されないようにする。fallback 内へ focus を入れた場合は、完了後の logical target へ明示的に移す。
- `loading.tsx` が layout の uncached/runtime data を包まない場合がある。navigation が無反応に見える route は、data fetching を `page.tsx` 側へ寄せるか layout 内で明示的な Suspense boundary を設ける。

### Hydration and Client Components

- Hydration mismatch は accessibility bug として扱う。React が server HTML に event handler を付ける前後で text、role、label、`aria-*`、id、interactive nesting が変わると、AT の tree と実 DOM 操作がずれる。
- 初回 render に `Date()`, `Math.random()`, `typeof window !== 'undefined'` 分岐、`localStorage` 読み取り、viewport 幅で label を変更する処理を入れない。client-only 差分は `useEffect` 後に出すが、初期 HTML でも name/role/value が成立する fallback を置く。
- `dynamic(..., { ssr: false })` は最後の手段。map、chart、editor などで使う場合も、server HTML 側に heading、説明、操作不能時の代替、loading status を出す。
- `suppressHydrationWarning` は timestamp 等の text 差分用であり、interactive component の semantics 差分を黙らせる用途に使わない。
- Client Component の bundle が大きいと `<Link>` の hydration と prefetch が遅れ、navigation feedback も遅れる。large dropdown、command palette、chart library を route shell に入れすぎない。

### Forms and server actions

- form は native submit を基本にする。`form action={serverAction}` や progressive enhancement を使う場合でも、label、required、autocomplete、error relation は server HTML で成立させる。
- validation error は field 直下の text と error summary の両方で出す。field に `aria-invalid="true"`、hint/error の id を `aria-describedby` で連結する。summary の link は field へ飛ぶ。
- submit 後に error が返ったら、error summary または最初の invalid field へ focus を移す。成功なら `role="status"` で短く伝える。focus を toast の close button に飛ばさない。
- button を loading 中に `disabled` にする場合、なぜ押せないかが見える/聞こえる必要がある。単に opacity を下げるだけ、spinner だけ、label を空にする実装は不可。
- passwordless、2FA、captcha は WCAG 2.2 の Accessible Authentication を意識する。記憶・転記・認知パズルだけに依存せず、password manager、copy/paste、autocomplete、WebAuthn 等を妨げない。

## APG pattern implications

### Dialogs

- Modal dialog は背景を inert にし、focus を dialog 内に閉じ込め、Escape で閉じ、close/cancel button を tab sequence に含め、閉じたら trigger または logical next target に focus を戻す。
- 初期 focus は内容で決める。短い確認なら primary/least destructive action、長い説明や表を含むなら title や先頭 paragraph に `tabIndex={-1}` を付けて focus する。構造化 content を `aria-describedby` で一文のように読ませない。
- Radix Dialog / shadcn Dialog は有用な primitive だが、`DialogTitle` と必要な `DialogDescription`、trigger、close control、custom `asChild` の child、controlled open state をアプリ側が壊していないか見る。
- `showCloseButton={false}` のように close icon を消す場合は、同等に見える Cancel / Close action と Escape 動作を残す。

### Menus and dropdowns

- site navigation は多くの場合 `nav > ul > li > Link` と disclosure で足りる。`role="menu"` / `menuitem` は desktop application 風の command menu であり、Tab が item 間を移動しない、arrow key が主操作になる、disabled item が focusable などの重い contract を伴う。
- menu button は trigger が button role/name を持ち、`aria-haspopup="menu"`、open 中の `aria-expanded`、menu item への initial focus、Escape で trigger に戻ることを確認する。
- menu item の中に button、checkbox、link をさらに入れない。`DropdownMenuItem asChild` に Link を渡すなら、結果 DOM が単一 interactive で、activation 後に menu が閉じるか、現在 route が分かるかを確認する。
- hover-only dropdown は不可。keyboard で開閉でき、pointer が外れた瞬間に読めなくならず、screen reader で menu の存在と item count が分かる必要がある。

### Comboboxes and search suggestions

- simple single select は native `<select>` を第一候補にする。free text + suggestions、remote search、multi-column suggestions が必要な場合だけ combobox pattern を検討する。
- combobox は visible label と value が別に必要。collapsed state でも name、current value、expanded/collapsed が分かるようにする。
- editable combobox では DOM focus を input に残し、listbox/grid/tree option は `aria-activedescendant` で示すのが一般的。virtualization で active option が unmount されると AT が追えない。
- JavaScript で Arrow key、Home/End、Backspace、Delete、IME 入力を奪いすぎない。APG は text editing keys を browser に任せるのが最も robust としている。
- shadcn/ui の Combobox 系 example は `Popover` + `Command` composition になりがちなので、コピー後に APG combobox と照合する。`role="combobox"`、`aria-expanded`、`aria-controls`、label、Escape、Tab sequence、active descendant、result announcement を必ず手動確認する。

## Audit / review procedure

1. Semantics pass: headings が飛びすぎていないか、landmark が多すぎないか、interactive element が native か、list/table/form/group が semantic に表現されているか確認する。
2. Name/role/value pass: Chrome DevTools Accessibility tree または Testing Library query で、icon button、input、dialog、menu trigger、combobox、toast/status の name/role/state/value を見る。
3. Keyboard pass: mouse を使わず、Tab、Shift+Tab、Enter、Space、Escape、Arrow keys、Home/End で主要 flow を完走する。focus ring、focus order、trap、return focus、hidden focus、scroll obstruction を記録する。
4. Zoom/reflow pass: 200% zoom、narrow viewport、text spacing、mobile width で content loss、horizontal scroll、overlap、fixed footer/header による focus 隠れを見る。
5. Color/motion pass: contrast checker で text と non-text を確認し、OS/devtools の reduced motion、forced colors、dark mode で focus、state、animation を見る。
6. Routing/streaming pass: initial load、client-side `<Link>` transition、Back/Forward、hash link、slow network、dynamic route without warm prefetch、`loading.tsx` swap を試す。title announcement、status feedback、focus persistence を確認する。
7. Forms pass: label click、autocomplete、required、invalid、error summary、server error、success status、resubmission、disabled/loading state、copy/paste/password manager を確認する。
8. Screen reader sanity pass: target audience に合わせ、最低 1 つの desktop SR/browser combination で page title、heading navigation、landmark navigation、links list、form mode、dialog、menu、combobox、route transition、live status を確認する。mobile/touch 対象なら VoiceOver iOS または TalkBack も確認する。
9. Automated pass: `eslint-plugin-jsx-a11y`、`@axe-core/playwright` / `jest-axe`、Testing Library の role/name query を入れる。ただし自動検査は focus order、screen reader wording、keyboard trap、route announcement、motion discomfort を保証しない。

## Code-review questions

- この UI は native HTML だけで表現できない理由があるか。ARIA を使うなら APG pattern の keyboard table と roles/states を満たしているか。
- clickable なものは link か button か。見た目ではなく、ユーザーの mental model と browser behavior で決めているか。
- visible label と accessible name は一致しているか。translation 後も一致するか。
- focus は常に見えるか。開く、閉じる、削除する、route が変わる、fallback が swap される、error が出る、list item が消える時に logical target へ残るか。
- DOM order、visual order、screen reader order、Tab order は同じか。違うなら理由と手動検証があるか。
- loading、saving、filtering、error、success、empty state は視覚以外でも伝わるか。live region が騒がしすぎないか。
- shadcn/Radix の `asChild` で nested interactive、missing title、missing description、unlabeled trigger、focus return 破壊を起こしていないか。
- skeleton や placeholder が AT に本物の content として読まれないか。逆に long load の状態が完全に沈黙していないか。
- hydration 前の HTML だけで最低限の name/role/value と navigation が成立するか。

## Common failure modes and anti-patterns

- `onClick` 付き `div`、`role="button"` だけ、Space key 非対応、`cursor-pointer` だけで済ませる。
- `outline-none`、低 contrast ring、box-shadow だけの focus、focus と selected state が同じ見た目。
- `aria-hidden="true"` を focusable element またはその ancestor に付ける。portal/dialog の inert 処理で trigger や dialog 自体を隠す。
- icon button の name を tooltip、placeholder、`title` attribute に頼る。
- `aria-label` で visible text を上書きし、speech input で見た文字を発話しても操作できない。
- CSS `order`、grid placement、absolute positioning で DOM と視覚順を分離する。
- disabled を opacity と `pointer-events-none` だけで表し、keyboard や AT ではまだ操作可能。
- menu role を navigation dropdown に使い、Tab で item に入れないことを bug として後から patch する。
- combobox の active option が virtualized list から unmount され、`aria-activedescendant` が存在しない id を指す。
- modal open 中に背景が scroll/click/focus できる、または閉じた後に focus が `body` へ落ちる。
- route transition 後も focus が前ページの link に残り、screen reader が新 content を読めない。
- `loading.tsx` skeleton に fake `h1` や fake buttons があり、route announcer や screen reader navigation を汚す。
- hydration mismatch を `suppressHydrationWarning` で隠し、label/id/role の server-client 差分を残す。
- reduced motion user にも translate/scale/parallax/view transition を強制する。
- error を赤枠だけで示す、または toast だけで出して field との関連がない。

## Checklist

- [ ] WCAG 2.2 AA の relevant criteria を component acceptance criteria に落とした。
- [ ] native HTML で実装できる箇所に custom ARIA widget を使っていない。
- [ ] 全 interactive element に正しい role、accessible name、visible focus、keyboard operation がある。
- [ ] label、description、error、hint が programmatic に関連付いている。
- [ ] dialog/menu/combobox は APG の keyboard interaction と focus management を満たす。
- [ ] route ごとに unique title と meaningful `h1` があり、Next.js route announcer で読まれる文言を確認した。
- [ ] streaming fallback は decorative skeleton を `aria-hidden` にし、必要な loading/status は live region で短く伝える。
- [ ] hydration 前後で id、label、role、text、interactive nesting が変わらない。
- [ ] 200% zoom、mobile width、dark mode、forced colors、reduced motion で破綻しない。
- [ ] keyboard-only と screen reader sanity check を、主要 flow と edge state で実施した。

## Sources

- W3C, WCAG 2.2: https://www.w3.org/TR/WCAG22/
- W3C WAI, How to Meet WCAG 2.2 Quick Reference: https://www.w3.org/WAI/WCAG22/quickref/
- W3C WAI-ARIA APG: https://www.w3.org/WAI/ARIA/apg/
- W3C WAI-ARIA APG, Read Me First: https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/
- W3C WAI-ARIA APG, Keyboard Interface: https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/
- W3C WAI-ARIA APG, Names and Descriptions: https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/
- W3C WAI-ARIA APG, Dialog Modal Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/
- W3C WAI-ARIA APG, Menu Button Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/
- W3C WAI-ARIA APG, Menu and Menubar Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/menubar/
- W3C WAI-ARIA APG, Combobox Pattern: https://www.w3.org/WAI/ARIA/apg/patterns/combobox/
- W3C WAI Forms Tutorial, Labeling Controls: https://www.w3.org/WAI/tutorials/forms/labels/
- W3C WAI, Easy Checks: https://www.w3.org/WAI/test-evaluate/preliminary/
- Next.js Accessibility docs: https://nextjs.org/docs/architecture/accessibility
- Next.js Linking and Navigating: https://nextjs.org/docs/app/getting-started/linking-and-navigating
- Next.js Link Component API: https://nextjs.org/docs/app/api-reference/components/link
- Next.js loading.js convention: https://nextjs.org/docs/app/api-reference/file-conventions/loading
- Next.js hydration error guide: https://nextjs.org/docs/messages/react-hydration-error
- Tailwind CSS state variants and `prefers-reduced-motion`: https://tailwindcss.com/docs/hover-focus-and-other-states#prefers-reduced-motion
- Radix Dialog docs: https://www.radix-ui.com/primitives/docs/components/dialog
- shadcn/ui Dialog docs: https://ui.shadcn.com/docs/components/dialog
- web.dev, `prefers-reduced-motion`: https://web.dev/articles/prefers-reduced-motion

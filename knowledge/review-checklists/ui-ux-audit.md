# Review Checklist: UI/UX Audit

## When to read this file

既存の Next.js 画面、PR、prototype を UI/UX 観点で監査するときに読む。画面の美観レビューではなく、ユーザーの task completion を妨げる摩擦を発見し、優先度付きの code/design change に変換するための checklist である。

## Expert mental model

UI/UX audit は3つの層を同時に見る。

- Outcome: ユーザーは目的を完了できるか。誤操作、離脱、不安、記憶負荷、support 行きが増えないか。
- Interface: 情報 scent、visual hierarchy、readability、interaction、error prevention、trust が成立しているか。
- Implementation: Next.js App Router、Server/Client boundary、loading/error/form state、accessibility semantics、performance が UI の約束を支えているか。

指摘は「見た目」ではなく「摩擦」で書く。例: 「CTA が弱い」ではなく「初回ユーザーが plan を選ぶ時点で価格差と制約を比較できず、primary CTA の判断根拠が不足している。Plan card に制約 summary と recommended rationale を追加し、CTA label を `Start Pro trial` に変える」。

## Decision rules

- 完了不能、データ損失、誤課金、privacy/security、accessibility blocker は最優先。
- 主要タスクの first screen、decision point、confirmation、error recovery は細かく見る。
- Desktop screenshot だけで判断しない。keyboard、mobile/touch、slow network、loading、error、empty、permission、session expiry を必ず通す。
- Design system component の採用は合格条件ではない。label、description、state、focus、keyboard、responsive behavior を実装で確認する。
- Copy は短さより具体性を優先する。ユーザーが次の action と結果を予測できるかを見る。
- Aesthetic polish は hierarchy と comprehension に寄与するときだけ優先する。
- すべての指摘に再現手順、観察事実、ユーザー影響、改善案、severity/priority を付ける。

## Next.js implementation guidance

- Server/Client boundary: page/layout は Server Components default。state、event、browser API が必要な leaf だけ `"use client"` にする。不要な Client boundary は JS 増加、hydration 遅延、INP 悪化の原因として見る。
- Navigation: `next/link` の prefetch、dynamic route、slow network を確認する。遷移が無反応に見える場合は `loading.tsx`、route segment 分割、cache、link affordance を検討する。
- Loading: `loading.tsx` と component-level Suspense は、最終 layout に近い skeleton、意味ある progress、interruptible navigation を支える。spinner だけで長時間待たせない。
- Error: `error.tsx` は Client Component。retry、戻る、support、safe copy、logging correlation を持つ。server の詳細 error を user-facing に出さない。
- Forms: native form semantics、`label`、`autocomplete`、client hint、server validation、authz/authn、pending、success、field error、error summary を確認する。`useActionState` と `useFormStatus` は accessibility とセットで見る。
- Metadata: `metadata` / `generateMetadata` の title、description、OG image は search/share からの information scent を作る。画面内容と promise がズレていないか確認する。
- Images/media: `next/image` の width/height/fill、alt、representative thumbnail、lazy/priority、CLS を確認する。decorative image が primary information を押し下げていないか見る。
- Tailwind: `focus-visible:*`、`aria-*`、`data-*`、`disabled:*`、`motion-reduce:*`、responsive variants、`min-h-*` / `min-w-*` / `aspect-*` / `scroll-mt-*` を使って state と layout stability を実装する。
- Radix/shadcn: Dialog、AlertDialog、Tabs、Select、Dropdown、Toast、Form は label、description、keyboard、focus return、destructive confirmation、error state を確認する。`asChild` で semantics を壊していないか見る。

## Audit / review procedure

1. Context を固定する。
   - Route:
   - User group:
   - Top task:
   - Entry point:
   - Device/viewport:
   - Success criteria:

2. 実操作で happy path を通す。
   - [ ] First viewport で「ここで何ができるか」が分かる。
   - [ ] Primary action は見える、押せる、結果を予測できる。
   - [ ] 必要な比較情報、制約、価格、期限、risk が decision point にある。
   - [ ] Browser back/refresh/deep link で文脈や入力が不必要に失われない。

3. 情報設計と information scent を見る。
   - [ ] Page title、H1、nav label、CTA、card title がユーザー語彙で書かれている。
   - [ ] `Learn more`、`Details`、`Continue` だけに頼らず、遷移先の価値が分かる。
   - [ ] 検索結果、metadata、OG preview、breadcrumb、current nav state が画面内容と一致する。
   - [ ] Category image、thumbnail、icon は代表性があり、generic decoration になっていない。
   - [ ] Empty state は原因、次の action、復旧先を示す。

4. Visual hierarchy を見る。
   - [ ] 文字を読まなくても primary path、secondary action、danger、status、grouping が分かる。
   - [ ] 色、contrast、scale、spacing、grouping が重要度順を表している。
   - [ ] 複数の hero、card、badge、gradient、shadow が競合していない。
   - [ ] First viewport に主要価値と次 section の手掛かりがある。
   - [ ] Long content は heading、summary、progressive disclosure、table/list 構造で scan できる。

5. Readability と content を見る。
   - [ ] Heading は task outcome を表し、内部用語だけになっていない。
   - [ ] Body copy は短く、具体的で、ユーザーが使う言葉で書かれている。
   - [ ] Error、warning、confirmation は原因、影響、次 action を示す。
   - [ ] Legal/privacy/security copy は隠さず、必要な decision point に置く。
   - [ ] Numeric data、価格、日付、単位、time zone は曖昧でない。

6. Interaction と control を見る。
   - [ ] Click/tap/keyboard で同じ操作ができる。
   - [ ] Hover-only の情報や action がない。
   - [ ] Cancel、close、undo、clear filter、edit、retry、save draft が必要な flow にある。
   - [ ] Destructive action は `AlertDialog` などで明確に確認し、対象名と影響を示す。
   - [ ] Disabled state は理由と解消方法が分かる。単に押せないだけで放置しない。
   - [ ] Optimistic update は失敗時の rollback と message を持つ。

7. Forms と error prevention を見る。
   - [ ] 各 input に visible label があり、placeholder を label 代わりにしていない。
   - [ ] Required/optional、format、example、constraint、privacy reason が入力前に分かる。
   - [ ] `autocomplete` が適切で、重複入力を避けている。
   - [ ] Client-side hint と server-side validation の両方がある。
   - [ ] Error は field-level に紐付き、summary から該当 field に移動できる。
   - [ ] Pending state は `useFormStatus` などで表示され、二重送信を防ぐ。
   - [ ] Success state は保存/送信/次 step を明確に伝える。
   - [ ] Server Action 内で authorization/authentication を再検証している。

8. Accessibility を見る。
   - [ ] Semantic HTML を優先し、button/link/input を `div` で代替していない。
   - [ ] Accessible name は visible label と一致または包含している。
   - [ ] Keyboard focus order が視覚順とタスク順に合う。
   - [ ] Focus indicator は visible で、`outline-none` のまま消していない。
   - [ ] Sticky header/footer、toast、dialog が focused element を完全に隠さない。
   - [ ] Text contrast は通常 4.5:1、large text 3:1 を満たす。
   - [ ] UI component/icon/focus boundary など non-text contrast は 3:1 を目安に見る。
   - [ ] Pointer target は WCAG 2.2 AA の 24 by 24 CSS px 以上、できれば touch では余裕を持たせる。
   - [ ] 320 CSS px 相当で二方向 scroll なしに使える。例外は data table、map、editor など意味上必要なものだけ。
   - [ ] Status、success、progress、error は `role=status`、`aria-live`、focus move などで認識できる。
   - [ ] Motion/animation は `prefers-reduced-motion` に配慮し、自動更新や点滅は停止手段を持つ。

9. Mobile/touch を見る。
   - [ ] 320px、375px、414px、tablet、landscape で主要 task が完了できる。
   - [ ] Thumb reach と sticky CTA の位置が操作を助ける。
   - [ ] Virtual keyboard で input、error、submit が隠れない。
   - [ ] Touch target 間隔が十分で、隣接 icon を誤 tap しない。
   - [ ] Hover affordance の代替が touch にある。
   - [ ] Orientation を不必要に固定しない。

10. State design を見る。
    - [ ] Initial loading、route loading、component loading、submit pending が区別されている。
    - [ ] Skeleton は最終 layout と寸法が近く、CLS を増やさない。
    - [ ] Empty result は filter reset、create、import、help など次 action を持つ。
    - [ ] Permission denied は要求方法、管理者への依頼、戻り先を示す。
    - [ ] Offline/network error は retry と data preservation を持つ。
    - [ ] Session expiry 後も可能な限り入力を失わない。

11. Performance と perceived speed を見る。
    - [ ] Core Web Vitals は LCP、INP、CLS を中心に見る。
    - [ ] Main visual/hero/image は `next/image`、適切な size、priority/lazy、blur placeholder を検討している。
    - [ ] Client Components、third-party scripts、heavy chart/editor、icon bundles が過剰でない。
    - [ ] Route transition は prefetch、streaming、loading state により反応が見える。
    - [ ] Font loading、layout shift、late content insertion が readability と trust を壊していない。

12. Trust と risk を見る。
    - [ ] Price、trial terms、billing date、cancellation、data use、permission scope が隠れていない。
    - [ ] Confirmation screen は最終 submit 前に重要情報を再確認できる。
    - [ ] Destructive/costly action は対象名、影響、復旧可否を明示する。
    - [ ] Security-sensitive flow は copy と UI が安心感だけでなく正確性を持つ。
    - [ ] User data を扱う UI は保存状態と visibility を明確にする。

13. Design system fit を見る。
    - [ ] Button、link、input、select、dialog、toast、table、badge の variant が一貫している。
    - [ ] Color token は semantic role に対応している。danger/success/info を装飾色として濫用しない。
    - [ ] Component composition が card-in-card、nested modal、overloaded toolbar になっていない。
    - [ ] Repeated issue は個別画面修正ではなく shared component/token で直せるか検討した。

## Issue output format

```md
### [S3/P1] Plan comparison CTA lacks decision context on mobile
- Route/component:
- User/task:
- Viewport/state:
- Steps to reproduce:
- Observation:
- UX principle:
- User impact:
- Recommended change:
- Implementation notes:
- Verification:
- Sources:
```

Severity:

- S0: 問題ではない、または根拠不足。
- S1: Cosmetic。
- S2: Minor friction。
- S3: Major usability/accessibility/trust issue。
- S4: Release-blocking catastrophe。

Priority:

- P0: release blocker。
- P1: next patch。
- P2: planned improvement。
- P3: backlog or research follow-up。

## Common failure modes and anti-patterns

- Screenshot だけで合否を判断し、keyboard、mobile、loading、error を見ない。
- 「shadcn/ui を使っているから accessible」とみなし、実際の label/focus/error を見ない。
- Skeleton や spinner があるだけで、ユーザーに意味ある progress を伝えていない。
- CTA copy が generic で、結果や対象を示さない。
- Form の placeholder が消えると何を入力すべきか分からない。
- Error を toast だけで出し、field と screen reader に届かない。
- `disabled` で問題を隠し、なぜ進めないかを伝えない。
- Mobile sticky footer が content、focus、keyboard、error message を隠す。
- Tiny icon-only buttons に accessible name、tooltip、target size がない。
- Metadata、card title、page H1 が別々の約束をしていて trust と information scent を壊す。
- Design critique が「余白」「色」「雰囲気」で止まり、task impact と patch に落ちていない。

## Final checklist

- [ ] User/task/device/success criteria を明記した。
- [ ] Happy path と failure path の両方を操作した。
- [ ] Visual hierarchy、information scent、readability、trust を確認した。
- [ ] Keyboard、screen reader 影響、focus、target size、contrast、reflow を確認した。
- [ ] Mobile/touch と virtual keyboard を確認した。
- [ ] Loading、empty、error、pending、success、permission、network failure を確認した。
- [ ] Next.js の Server/Client boundary、routing、forms、metadata、images、Web Vitals への影響を確認した。
- [ ] Issue は再現手順、観察事実、ユーザー影響、改善案、severity、priority を含む。
- [ ] 改善案は component/copy/layout/state/test のどれを変えるか明確である。
- [ ] Sources section に直接 URL を残した。

## Sources

- Nielsen Norman Group, 10 Usability Heuristics for User Interface Design: https://www.nngroup.com/articles/ten-usability-heuristics/
- Nielsen Norman Group, How to Conduct a Heuristic Evaluation: https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/
- Nielsen Norman Group, Severity Ratings for Usability Problems: https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/
- Nielsen Norman Group, Evaluate Interface Learnability with Cognitive Walkthroughs: https://www.nngroup.com/articles/cognitive-walkthroughs/
- Nielsen Norman Group, Information Scent: https://www.nngroup.com/articles/information-scent/
- Nielsen Norman Group, Visual Hierarchy in UX: https://www.nngroup.com/articles/visual-hierarchy-ux-definition/
- W3C, Web Content Accessibility Guidelines (WCAG) 2.2: https://www.w3.org/TR/WCAG22/
- W3C, How to Meet WCAG 2.2 Quick Reference: https://www.w3.org/WAI/WCAG22/quickref/?versions=2.2
- WAI-ARIA APG, Providing Accessible Names and Descriptions: https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/
- web.dev, Web Vitals: https://web.dev/articles/vitals
- GOV.UK Service Manual, Learning about users and their needs: https://www.gov.uk/service-manual/user-research/start-by-learning-user-needs
- GOV.UK Service Manual, Structuring forms: https://www.gov.uk/service-manual/design/form-structure
- Next.js docs, Server and Client Components: https://nextjs.org/docs/app/getting-started/server-and-client-components
- Next.js docs, Linking and Navigating: https://nextjs.org/docs/app/getting-started/linking-and-navigating
- Next.js docs, loading.js: https://nextjs.org/docs/app/api-reference/file-conventions/loading
- Next.js docs, error.js: https://nextjs.org/docs/app/api-reference/file-conventions/error
- Next.js docs, Forms with Server Actions: https://nextjs.org/docs/app/guides/forms
- Next.js docs, Image Optimization: https://nextjs.org/docs/app/getting-started/images
- Next.js docs, Metadata and OG images: https://nextjs.org/docs/app/getting-started/metadata-and-og-images
- Tailwind CSS, Responsive design: https://tailwindcss.com/docs/responsive-design
- Tailwind CSS, Hover, focus, and other states: https://tailwindcss.com/docs/hover-focus-and-other-states
- Radix Primitives, Accessibility: https://www.radix-ui.com/primitives/docs/overview/accessibility
- shadcn/ui, Forms: https://ui.shadcn.com/docs/forms

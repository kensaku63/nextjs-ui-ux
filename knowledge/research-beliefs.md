# Research Beliefs

## When to read this file

UI/UX のレビュー、設計案、改善提案、実装方針を書く前に読む。特に、根拠が「見た目の好み」「一般論」「古い framework 記憶」に寄っていないかを確認するときに使う。

このファイルは、調査結果を implementation agent が実装へ変換できる粒度に保つための基準である。個別のチェック手順は `heuristic-evaluation.md` と `review-checklists/ui-ux-audit.md` を併用する。

## Expert mental model

UX 調査の目的は、画面をきれいにすることではなく、特定のユーザーが特定の文脈で目的を達成できる確率を上げることである。批評は必ず「誰が」「何をしようとして」「どこで止まり」「なぜそれが起き」「何を変えると成功率が上がるか」に分解する。

証拠の強さを区別する。

- 一次仕様: Next.js、React、W3C/WAI、library docs。API、accessibility、runtime behavior の根拠にする。
- 研究・標準: NN/g、WCAG、GOV.UK Service Manual、web.dev。評価手法、ユーザー行動、品質基準の根拠にする。
- プロダクト証拠: analytics、search logs、support tickets、session replay、user interviews、usability tests。対象サービス固有の優先度を決める。
- 専門家仮説: heuristic evaluation、cognitive walkthrough、code review。早く問題を見つけるが、ユーザーテストの代替ではない。

事実、推奨、仮説を混ぜない。

- 事実: 「Next.js docs は `loading.js` が route segment の fallback UI を作ると説明している」
- 観察: 「モバイル幅で primary CTA が first viewport から消える」
- 推論: 「新規ユーザーは次に進む操作を見落とす可能性が高い」
- 提案: 「CTA を最初の意思決定領域へ移し、secondary action は text button に下げる」

Jobs-to-be-Done は persona の装飾ではなく、優先順位の道具として使う。「ユーザーはこの画面を何の進歩のために雇うのか」「その成功を何で測るのか」「不安、制約、代替手段は何か」を先に置く。年齢や業種だけでは UX 判断の根拠にしない。

## Decision rules

- 不安定な framework/API 事実は必ず live docs で確認する。Next.js App Router、React hooks/actions、Tailwind、Radix、shadcn/ui は更新されるため、古い知識だけで断定しない。
- UI 批評は必ずタスクに結び付ける。「余白が広い」ではなく「注文確認前に合計額と取消手段が同時に見えず、誤購入を防ぎにくい」と書く。
- ユーザーの言葉を優先する。navigation label、form label、empty state、error copy は内部用語やブランド造語ではなく、ユーザーが探す語彙に合わせる。
- 情報設計は information scent で判断する。link label、周辺 copy、thumbnail、現在地、検索結果 snippet が、クリック先の価値とコストを正しく予告しているかを見る。
- Visual hierarchy は「最初に見るべきものが最初に見えるか」で判断する。色、contrast、scale、grouping、spacing は目的順を表すために使い、装飾のために増やさない。
- Accessibility は後付けの QA ではなく、設計制約である。WCAG 2.2 AA、semantic HTML、keyboard、focus、accessible name、status messages を初期設計に入れる。
- Trust は文言、状態、失敗時の挙動で作る。価格、制約、保存状態、権限、データ利用、error recovery を隠す UI は見た目が整っていても信頼を落とす。
- Mobile review は画面幅だけでなく、片手操作、touch target、sticky UI、virtual keyboard、orientation、遅い network、戻る操作で評価する。
- 重大度は好みで決めない。task completion、error risk、frequency、recoverability、business/user harm、accessibility impact の組み合わせで決める。
- 改善案は最小の可逆変更から出す。ただし、完了不能、法務/金融/個人データの誤送信、accessibility blocker、security/trust 問題は cosmetic より先に直す。

## Next.js implementation guidance

- App Router の page/layout は Server Components が default。state、event handlers、browser APIs、custom hooks が必要な部分だけ Client Components にする。UI 全体を安易に `"use client"` にしない。
- `loading.tsx` は「待たされている」だけでなく「正しい場所に向かっている」ことを伝える fallback にする。skeleton は最終 layout と近い寸法にし、CLS と誤解を避ける。
- `error.tsx` は Client Component で、復旧可能な retry、support path、非技術的な説明を持たせる。production では server error の詳細が隠されるため、user-facing copy と logging を分ける。
- Forms は native `<form>`, `<label>`, `required`, `type`, `autocomplete` を活用し、Server Actions でも authentication/authorization と server-side validation を必ず行う。`useActionState` / `useFormStatus` を使う場合は pending、error、success を `aria-live` や focus management と合わせて設計する。
- `next/image` は visual stability と sized images に効くが、UX では `alt`、representative image、aspect ratio、priority/lazy の判断も見る。decorative image と informative image を分ける。
- Metadata は search result、share preview、information scent に影響する。title/description/OG image は画面の primary job と一致させる。
- Tailwind は responsive variants、state variants、`focus-visible:*`、`motion-reduce:*`、`min-h-*`、`min-w-*`、`scroll-mt-*` などで review 指摘を実装へ落としやすい。utility の羅列で意味が隠れる場合は component variant に寄せる。
- Radix/shadcn/ui は accessible pattern の土台になるが、label、description、error message、focus return、destructive confirmation、disabled reason は実装者が埋める責任を持つ。

## Audit / review procedure

1. 対象画面、user group、top task、device、entry point、success metric を1つに絞る。
2. 公式 docs で framework/API の現行挙動を確認する。URL と確認日を残す。
3. 画面を実操作する。mouse、keyboard、touch/mobile viewport、slow network、loading、error、empty、permission denied、validation failure を見る。
4. 観察を evidence として書く。screenshot だけではなく、route、viewport、再現手順、状態、実際の文言を残す。
5. heuristic、WCAG、information scent、JTBD、visual hierarchy、readability、trust のどれに関係するかを紐付ける。
6. severity と priority を分ける。severity はユーザー影響、priority は修正コスト、戦略、リリース時期も加味する。
7. 最小改善案を code/design change に落とす。例: label rename、CTA placement、`loading.tsx` 追加、form error summary、Radix Dialog focus 修正、Tailwind focus ring 追加。
8. 残る仮説は user test、analytics、A/B test、support log、search log のどれで検証するかを書く。

## Common failure modes and anti-patterns

- 「best practice」とだけ書き、対象ユーザーやタスクに結び付いていない。
- 最新 docs を見ずに Next.js の旧 API、Pages Router 前提、古い React form pattern を勧める。
- 見た目の polish を、完了不能、誤操作、accessibility blocker より優先する。
- `aria-label` で見た目の文言を上書きし、visible label と accessible name を食い違わせる。
- Skeleton や spinner を置くだけで、何が読み込まれているか、どのくらい待つべきか、失敗時に何ができるかを示さない。
- Desktop screenshot だけでレビューし、mobile keyboard、touch target、sticky header/footer、focus not obscured を見ない。
- Form を1画面に詰め込み、不要な質問、重複入力、hidden input の過信、server validation 不足を見逃す。
- Design system component を使ったことで accessibility が完了したと誤解し、label、description、error、focus behavior を確認しない。
- 「ユーザーは読むはず」という前提で、link label、heading、summary、metadata の情報 scent を弱くする。

## Checklist

- [ ] 主要な主張に一次情報または対象プロダクトの証拠がある。
- [ ] framework/API の現行仕様は公式 docs で確認した。
- [ ] 指摘は user group、task、context、impact と結び付いている。
- [ ] 事実、観察、推論、提案が分かれている。
- [ ] Accessibility、mobile、loading、error、empty、permission、slow network を含めて見た。
- [ ] 提案は実装可能な変更単位になっている。
- [ ] severity と priority の理由が書かれている。
- [ ] 残る不確実性と検証方法が明示されている。
- [ ] Sources section に直接 URL を残した。

## Sources

- Nielsen Norman Group, 10 Usability Heuristics for User Interface Design: https://www.nngroup.com/articles/ten-usability-heuristics/
- Nielsen Norman Group, Information Scent: https://www.nngroup.com/articles/information-scent/
- Nielsen Norman Group, Visual Hierarchy in UX: https://www.nngroup.com/articles/visual-hierarchy-ux-definition/
- Harvard Business Review, Know Your Customers' "Jobs to Be Done": https://hbr.org/2016/09/know-your-customers-jobs-to-be-done
- GOV.UK Service Manual, Learning about users and their needs: https://www.gov.uk/service-manual/user-research/start-by-learning-user-needs
- W3C, Web Content Accessibility Guidelines (WCAG) 2.2: https://www.w3.org/TR/WCAG22/
- WAI-ARIA APG, Providing Accessible Names and Descriptions: https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/
- web.dev, Web Vitals: https://web.dev/articles/vitals
- Next.js docs, Server and Client Components: https://nextjs.org/docs/app/getting-started/server-and-client-components
- Next.js docs, Linking and Navigating: https://nextjs.org/docs/app/getting-started/linking-and-navigating
- Next.js docs, Forms with Server Actions: https://nextjs.org/docs/app/guides/forms
- Next.js docs, Image Optimization: https://nextjs.org/docs/app/getting-started/images
- Next.js docs, Metadata and OG images: https://nextjs.org/docs/app/getting-started/metadata-and-og-images
- Radix Primitives, Accessibility: https://www.radix-ui.com/primitives/docs/overview/accessibility

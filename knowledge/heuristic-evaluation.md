# Heuristic Evaluation

## When to read this file

Next.js 画面、prototype、PR、design handoff を専門家レビューするときに読む。レビューを「好みの感想」から、再現可能な UX inspection に変えるための手順である。

Heuristic evaluation は早く広く問題を見つける方法であり、user research や usability test の代替ではない。新規ユーザーの learnability を見る場合は cognitive walkthrough、既存ユーザーの効率を含める場合は task-based review を併用する。

## Expert mental model

評価対象は画面単体ではなく「ユーザーが目的を達成する一連の行為」である。1つの問題は、UI 部品ではなく次の構造で記録する。

- User/task: 誰が何を達成しようとしているか。
- Observation: どの状態で何が起きたか。
- Principle: どの heuristic、WCAG、task rule に反するか。
- Impact: 完了不能、遅延、誤操作、不安、記憶負荷、信頼低下のどれか。
- Recommendation: 最小の code/design change は何か。
- Severity: 影響、頻度、回避可能性、継続性、business/user harm。

実装 agent は、指摘をそのまま issue や patch に変えられる粒度で書く。例えば「form が分かりにくい」ではなく「`billingEmail` の visible label がなく、placeholder だけに依存している。WCAG 3.3.2 と accessible name の観点で、`<Label htmlFor>` と helper text、server validation error を紐付ける」と書く。

## Decision rules

- Scope を狭くする。1 review は原則として1 user group、1 top task、1 device class から始める。
- 先にタスクを1回通す。未知の画面なら、評価前に1回だけ通常ユーザーとして触り、全体の流れを把握する。
- 独立評価を優先する。複数人で行う場合は先に個別に issue を出し、後で統合する。
- 画面静止状態だけを評価しない。loading、empty、error、validation、permission、offline/slow network、back/refresh、session expiry を見る。
- Nielsen heuristics は checklist ではなく発見のレンズとして使う。指摘には該当 heuristic を1つ以上紐付ける。
- Cognitive walkthrough は「初めて使う人が次の正しい行動を推測できるか」を見る。novice-heavy、複雑、低頻度、critical flow で使う。
- Task-based review は「完了までの摩擦」を見る。既存ユーザー、dashboard、workflow tool、checkout、form submission で使う。
- Severity は issue 発見中に雑に決めず、統合後に比較して決める。個別評価者がいる場合は独立に rating する。
- Priority は severity と同じではない。P0/P1 は release blocker になり得るが、P2/P3 は roadmap、design system、cleanup に回すことがある。

## Nielsen heuristics as review questions

1. Visibility of system status
   - Submit、save、route transition、filter apply、upload、sync、AI generation、payment で、状態と次の見通しがすぐ分かるか。
   - Next.js: `loading.tsx`、Suspense fallback、`useFormStatus`、toast/status region、optimistic UI が実状態と食い違っていないか。

2. Match between system and the real world
   - Heading、label、CTA、navigation がユーザーの語彙で書かれているか。内部 DB 名、plan code、brand jargon を露出していないか。
   - 情報の順序はユーザーの意思決定順か、実装や組織構造の順か。

3. User control and freedom
   - Cancel、undo、back、edit、clear filter、close dialog、retry、save draft があるか。
   - Destructive action は確認、undo、または可逆性を持つか。browser back で form state が失われないか。

4. Consistency and standards
   - 同じ action が同じ label、icon、placement、keyboard behavior を持つか。
   - Radix/shadcn component を variant ごとに壊していないか。native control を `div` で再実装していないか。

5. Error prevention
   - 高コスト error を事前に防いでいるか。format hints、constraints、default、preview、confirmation、review step があるか。
   - Server Actions では server-side validation と authorization を必ず確認する。hidden input を信頼しない。

6. Recognition rather than recall
   - 必要情報が近くに見えているか。前 step の入力、選択済み条件、価格、制約、期限を覚えさせていないか。
   - Breadcrumb、current nav state、summary、sticky context が適切か。

7. Flexibility and efficiency of use
   - novice に分かりやすく、expert には keyboard、bulk action、saved view、recent items、defaults、search/filter shortcuts があるか。
   - Shortcut は発見可能で、touch と keyboard の代替手段があるか。

8. Aesthetic and minimalist design
   - 主要タスクに関係しない情報が first viewport や decision point を奪っていないか。
   - Visual hierarchy は primary action、required field、risk、price、status を正しい順で見せているか。

9. Help users recognize, diagnose, and recover from errors
   - Error message は plain language、問題箇所、修正方法、復旧 action を含むか。
   - Form error は field-level と summary の両方を検討し、screen reader に伝わるか。

10. Help and documentation
    - Help はタスクの瞬間に短く出ているか。長い説明で UI の欠陥を隠していないか。
    - Empty state、first-use state、tooltip、inline docs は次の行動に直結しているか。

## Cognitive walkthrough

使う場面:

- 新規ユーザー、低頻度タスク、複雑な setup、checkout、onboarding、権限設定、destructive flow。
- 「何を押せばいいか分からない」「次に進んだか分からない」「label が専門用語」という問題を探すとき。

手順:

1. Persona ではなく、具体的な user state を置く。例: 「初めて請求書を作る経理担当、顧客情報は手元にあるが税区分は不明」。
2. Success outcome を書く。例: 「draft invoice を保存し、送信前に合計と税額を確認できる」。
3. Happy path の step を1つずつ列挙する。画面遷移、dialog、validation、loading を分ける。
4. 各 step で4問を答える。
   - ユーザーは正しい結果を得ようとするか。
   - 正しい action が見えるか、探せるか。
   - その action と望む結果を結び付けられるか。
   - 実行後、進捗や成功を認識できるか。
5. どこかで No/Unclear なら issue 化する。文言、placement、state feedback、step order、progress indicator、error prevention のどれを変えるか決める。

Code review questions:

- `page.tsx` の first render で、ユーザーが次にやることを判断できる heading/CTA/context が出るか。
- `loading.tsx` は次の画面の構造を予告しているか、それとも単なる spinner か。
- `error.tsx` / form validation は復旧先を持つか。
- `router.push` や optimistic update 後に、成功/失敗/rollback が見えるか。
- Focus は dialog open/close、route transition、error summary、toast 後に論理的な場所へ戻るか。

## Task-based review

準備:

- Top task: ユーザーが最も達成したい行為。
- Entry point: search result、email link、dashboard、deep link、marketing page、notification。
- Constraints: mobile、slow network、low literacy、assistive tech、time pressure、comparison shopping、legal risk。
- Success criteria: completion、time、error count、confidence、data accuracy、support deflection、conversion。

実行:

1. Task を開始し、迷った箇所、読み直した箇所、戻った箇所、待った箇所を記録する。
2. Decision point ごとに、必要情報が見えているかを見る。価格、期限、条件、required fields、selected filters、save state、risk。
3. 情報 scent を見る。link/button/card が遷移先の価値を予告しているか。`Learn more`、`Continue`、`Details` だけに依存していないか。
4. Visual hierarchy を squint test 的に見る。文字を読まなくても primary path、grouping、danger、status が分かるか。
5. 失敗 path を通す。validation、network error、empty result、permission denied、expired session、cancel/back。
6. 修正案を「route/component/copy/state/test」に落とす。

## Next.js implementation guidance

- Navigation: App Router は route を server-render し、prefetching、streaming、client-side transitions で体感速度を支える。動的 route や slow network で無反応に見える場合は `loading.tsx`、partial prerendering/cache、prefetch 設計、link placement を確認する。
- Loading: `loading.tsx` は route segment を Suspense boundary で包む。軽量で、最終 layout に近く、layout shift を起こさず、shared layout を操作可能に保つ。
- Errors: `error.tsx` は Client Component。user-facing fallback、retry、support path、logging を分ける。production では server error details を client に出さない前提で copy を作る。
- Forms: Server Actions は server で動くが、rendered page が authenticated でも action 内で authz/authn を検証する。HTML validation、server validation、`useActionState`、`useFormStatus`、`aria-live` を組み合わせる。
- Images: `next/image` で CLS を抑えつつ、`alt` と representative media を確認する。category card や search result の画像は information scent の一部。
- Metadata: `metadata` / `generateMetadata` は SEO だけでなく、検索結果と share preview の scent を作る。title/description は top task と一致させる。
- Tailwind: `focus-visible:*`, `disabled:*`, `aria-*`, `data-*`, `motion-reduce:*`, responsive variants で state を明示する。`outline-none` だけの修正は blocker とみなす。
- Radix/shadcn: APG 準拠の focus/keyboard 土台を活かす。`DialogTitle`、`DialogDescription`、`Label`、`FormMessage`、destructive `AlertDialog`、focus return を省略しない。

## Severity and priority

Severity rating:

- 0: usability 問題ではない、または根拠不足。
- 1: Cosmetic。タスク成功にほぼ影響しない polish。
- 2: Minor。迷い、遅延、軽い理解負荷。回避可能で被害が小さい。
- 3: Major。完了率、誤入力、信頼、accessibility、conversion に明確な影響。高優先で修正。
- 4: Catastrophe。完了不能、データ損失、課金/法務/医療/金融の重大誤操作、keyboard/screen reader blocker、release 前に修正必須。

Severity 判断材料:

- Frequency: 主要タスクで何度起きるか。
- Impact: 起きたらどれだけ困るか。
- Persistence: 一度学べば済むか、毎回邪魔するか。
- Recoverability: undo/retry/support なしで戻れるか。
- Harm: 金銭、法務、privacy、accessibility、trust、brand への影響。

Priority mapping:

- P0: release blocker。S4、または S3 でも主要 flow を壊すもの。
- P1: next patch。主要 task の S3、high frequency、低コスト修正。
- P2: planned improvement。中程度の摩擦、複数画面にまたがる design system 課題。
- P3: backlog。cosmetic、rare edge、検証待ち。

## Audit / review procedure

1. Scope: user group、top task、device、entry point、success criteria を書く。
2. Baseline: happy path を1回完了し、route と component を把握する。
3. Independent pass: Nielsen heuristics を使って issue を出す。
4. Walkthrough pass: critical flow を cognitive walkthrough で step ごとに見る。
5. Accessibility pass: keyboard、focus、labels、status messages、contrast、target size、reflow、errors を見る。
6. State pass: loading、empty、error、validation、permission、offline/slow network、session expiry を見る。
7. Mobile pass: 320px相当、実機または device emulation、touch target、virtual keyboard、sticky UI を見る。
8. Consolidate: 重複 issue を統合し、severity を付ける。
9. Recommend: 最小修正、design system 修正、test 追加、検証方法を書く。

Issue template:

```md
### Problem
- User/task:
- Route/component:
- State/viewport:
- Observation:
- Principle:
- Impact:
- Severity:
- Recommendation:
- Verification:
- Sources:
```

## Common failure modes and anti-patterns

- Heuristic 名だけを付け、ユーザー影響を書かない。
- Severity を「見た目の気持ち悪さ」で決める。
- `loading.tsx` があるだけで体感速度問題を閉じる。fallback の意味、寸法、遷移の割り込み、slow network を見ない。
- Error copy に技術エラーや digest を出す。逆に、support/log correlation に必要な情報を内部で残さない。
- Disabled button だけで error prevention したつもりになる。なぜ disabled か、どう直すか、keyboard/screen reader に伝わるかを見る。
- Radix/shadcn component の visible label、description、error message、focus behavior を省略する。
- Mobile で hover-only affordance、tiny icon button、sticky footer による focus obstruction を見逃す。
- `aria-live="assertive"` を乱用し、重要でない更新を割り込ませる。
- Information scent の弱い `Click here`、`Learn more`、`Continue`、generic card image を放置する。
- 改善案が「もっと分かりやすく」止まりで、copy、layout、component、state、test に落ちていない。

## Checklist

- [ ] Review scope は user group、task、device、entry point まで具体化した。
- [ ] Nielsen heuristics を10項目すべて一度は通した。
- [ ] Critical flow は cognitive walkthrough の4問で見た。
- [ ] Information scent、visual hierarchy、readability、trust を確認した。
- [ ] Keyboard、focus、accessible name、error message、status message、target size、contrast、reflow を確認した。
- [ ] Loading、empty、error、pending、success、permission、slow network を確認した。
- [ ] Next.js の `loading.tsx`、`error.tsx`、Server/Client boundary、forms、metadata、images の該当箇所を確認した。
- [ ] Issue は observation、principle、impact、recommendation、severity を含む。
- [ ] Priority は severity と修正コストを分けて決めた。
- [ ] 残る仮説は user test、analytics、search log、support log の検証案へ回した。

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
- GOV.UK Service Manual, Structuring forms: https://www.gov.uk/service-manual/design/form-structure
- Next.js docs, Linking and Navigating: https://nextjs.org/docs/app/getting-started/linking-and-navigating
- Next.js docs, loading.js: https://nextjs.org/docs/app/api-reference/file-conventions/loading
- Next.js docs, error.js: https://nextjs.org/docs/app/api-reference/file-conventions/error
- Next.js docs, Forms with Server Actions: https://nextjs.org/docs/app/guides/forms
- Radix Primitives, Accessibility: https://www.radix-ui.com/primitives/docs/overview/accessibility

# UI Pattern: Forms and Validation

2026-06-13 調査。ここでは実装 API ではなく、フォーム UX の判断基準、validation timing、error recovery、mobile input、destructive action、autosave のパターンを扱う。Next.js / React の API 詳細は `knowledge/interaction-and-forms.md` も読む。

## When to read this file

- 問い合わせ、申込、設定、checkout、プロフィール、複数ステップ、管理画面の編集フォームを設計するとき。
- inline validation、error summary、required / optional、入力補助、mobile keyboard、autosave、undo の仕様を決めるとき。
- フォームのレビューで「使えるが、失敗時につらい」状態を検出するとき。

## Expert mental model

フォームは質問の順序、回答の負荷、確認の安心感、失敗時の回復を設計する画面である。入力欄を並べる前に、ユーザーが次の4つを常に理解できるようにする。

- 何を入力するのか。
- なぜ必要なのか。
- どの形式なら受け付けられるのか。
- 失敗したとき何を直せばよいのか。

良い validation は「止める」より「先に迷わせない」。required、format、例、制約、補助テキストを先に見せ、エラーは field の近くと summary の両方で、同じ文言で、修正可能な形にする。

## Decision rules

### Validation timing

- 初期表示ではエラー表示しない。required field が空でも、ユーザーが触る前から赤くしない。
- 基本は submit 時に全体 validation、blur 後に個別 validation、エラー表示後は change で再評価。
- `onChange` validation は短い field、即時 preview、password strength、username availability など、入力中 feedback が価値を持つ場合に限定する。
- 高コストな server validation は debounce し、`確認中`、`使用できます`、`使用できません` を明示する。入力のたびに blocking spinner を出さない。
- 入力中にユーザーの文字を勝手に破棄しない。format は許容して server / submit 時に normalize するか、変換を見える形にする。

### Inline errors

- error message は該当 field の直後、hint text の後に置く。
- message は label の語彙を含める。例: label が `住所 line 1` なら `住所 line 1 を入力してください`。
- 「無効です」「エラーです」だけにしない。原因と修正方法を入れる。
- エラーが複数ある field でも最初に直すべき1つを表示する。password rule のように複数条件が学習になる場合だけ checklist 化する。
- 入力済み値は消さない。失敗値を残すことが、原因理解と修正の最短経路になる。

### Error summary

- submit 後に validation error がある場合は、上部に error summary を出す。1件でも出す。
- summary は heading、件数または問題の存在、各エラーへのリンクを持つ。
- summary の文言と inline error の文言を一致させる。
- submit 後は summary に keyboard focus を移すか、少なくとも screen reader が変化を認識できる live region に入れる。
- summary link は該当 input か fieldset legend に移動する。checkbox / radio group は個別 item より group に飛ばす方が理解しやすいことが多い。

### Required / optional

- required / optional のどちらか一方を一貫して表示する。長いフォームでは optional を示す方がノイズが少ないことが多い。
- required は label 内または label 直後に text で示す。色や `*` だけにしない。
- `required` 属性は使う。ただし custom validation を使う場合も、server validation と accessible error を必ず用意する。
- required の理由が不明な field は helper text で説明するか、収集自体を疑う。

### Mobile inputs

- `type`、`autocomplete`、`inputmode`、`enterkeyhint` を field ごとに指定する。
- email は `type="email"` + `autocomplete="email"`。
- phone は `type="tel"` + `autocomplete="tel"`。数値ではなく文字列として扱う。
- 郵便番号、電話番号、credit card、認証コードは先頭ゼロやスペースを保持するため `type="text"` + 適切な `inputmode` を検討する。
- OTP は `autocomplete="one-time-code"` を検討する。複数 box UI は paste、screen reader、autofill を壊しやすいので、単一 input または十分検証された component を優先する。
- date は locale と browser 差が大きい。重要フォームでは例、入力順、server parse error を明示し、必要なら day / month / year を分ける。

### Multi-step forms

- step はユーザーの意思決定単位で分ける。技術的 schema や DB table で分けない。
- 戻る操作で入力を保持する。browser back、route navigation、refresh の挙動を確認する。
- step indicator は現在地だけでなく、未完了・エラーあり・完了を表せるとよい。
- 最終 submit 前に、法的・金銭・削除・公開など高リスク項目を review させる。
- step ごとの validation は、その step の完了に必要なものだけにする。後続 step の条件で前 step をブロックしない。

### Destructive and high-risk actions

- まず reversible にできるか考える。soft delete、trash、undo window、cancel window が作れるなら confirmation より有効。
- irreversible な削除、支払い、権限変更、公開は confirmation を必須にする。
- confirmation copy は対象、影響、復旧可否、次の操作を具体化する。`本当に実行しますか` だけでは不足。
- `AlertDialog` では destructive action を primary 風にしない。cancel を安全な既定選択にする。
- type-to-confirm は高リスク操作に限定する。通常の削除や日常的な archive に使うと作業効率を下げる。

### Autosave and drafts

- autosave は状態表示が仕様の中心。`保存中`、`保存済み`、`保存できませんでした`、`未保存の変更` を定義する。
- 下書きは手動保存と併用する。特に公開、送信、注文、申請では autosave と final submit を分ける。
- field ごとの autosave では、server response の順序逆転で古い値が戻らないよう version を持つ。
- offline 時は local draft を保持し、再接続後に再送するか、明示的に「再試行」を出す。
- 複数端末編集では conflict を隠さない。最後に保存した人、保存時刻、差分の扱いを見せる。

## Next.js implementation guidance

- App Router の mutation は、まず Server Action + `useActionState` で expected error を返す設計にする。
- 検索フォームや filter form は Next.js `next/form` の string action が合う。URL に状態を残すと back / share / reload が強くなる。
- form state を URL に持たせるか server state に持たせるか、client state に持たせるかを最初に決める。filter は URL、draft は server または local persistence、transient validation は client が基本。
- server validation で返す field key は UI の `name` と一致させる。動的配列では stable id を持たせ、index だけに依存しない。
- Server Action 成功時は cache revalidation を忘れない。成功表示だけ出して list / badge / count が古いままになるのは信頼を壊す。
- route segment の `error.tsx` は予期しない障害用。validation failure の代用品にしない。
- file upload は Next.js `<Form action="/path">` の string action では制限に注意し、必要なら native `<form encType="multipart/form-data">` や Route Handler を使う。
- React Hook Form を使う場合も submit 先の Server Action / Route Handler は同じ Zod schema で再検証する。

## Tailwind / Radix / shadcn implications

- shadcn は `Field` family を基本にする。`FieldLabel`、`FieldDescription`、`FieldError` を分け、error message を custom `<p>` で散らさない。
- `FieldSet` + `FieldLegend` は checkbox / radio / grouped date / address block に使う。
- `data-invalid` は wrapper、`aria-invalid` は control。Tailwind は `[data-invalid]` や `aria-invalid:` に寄せ、raw red class を重複させない。
- `InputGroup` 内に raw `Input` や absolute button を入れない。addon を使って layout と focus order を保つ。
- error summary は `Alert` で構成できるが、各 error link の focus と heading を必ず設計する。
- destructive confirmation は `AlertDialog`。通常の `Dialog` で destructive action を曖昧にしない。
- toast / `sonner` は success、undo、network failure の補助に使う。field validation の主表示にしない。

## Audit / review procedure

1. フォームの目的を1文にする。ユーザーが何を完了し、サービス側が何を mutation するか。
2. field ごとに、label、required / optional、hint、autocomplete、inputmode、validation rule、server field key を表にする。
3. 初期表示を確認する。未操作 field に error style が出ていないか、placeholder が label 代わりでないか。
4. 空 submit を試す。summary が出るか、focus が移るか、inline error と文言が一致するか。
5. 1 field だけ修正する。error が消える timing が自然か、他の field の値が保持されるか。
6. 不正 format を試す。message が format requirement と修正例を説明しているか。
7. network を Slow 3G / offline にする。pending、retry、入力保持、duplicate submit の挙動を見る。
8. mobile viewport で入力する。keyboard、autocomplete、scroll、fixed footer、error visibility を確認する。
9. screen reader または accessibility tree で label、description、error、group name、status message を確認する。
10. 高リスク操作では reversible / checked / confirmed のどれを満たすか確認する。

## Common failure modes and anti-patterns

- `*` だけで required を示し、説明がない。
- placeholder が消えると入力形式が分からなくなる。
- `:invalid` で初期表示から全 field が error になる。
- error summary はあるが、リンク先が page top か hidden input。
- inline error と summary の文言が違い、ユーザーが同じ問題だと分からない。
- `申し訳ありません`、`不正です`、`invalid`、`forbidden`、`error 500` のように、ユーザーが直せない言葉を使う。
- API error を toast だけに出し、フォーム内には何も残さない。
- submit 中に全 field を disable して、screen reader や FormData から必要な値が落ちる。
- mobile で `type="number"` を使い、郵便番号やカード番号の先頭ゼロを消す。
- password rule を submit 後まで隠す。
- autosave の失敗を無言にする。
- 破壊的操作を optimistic に消し、失敗時に戻さない。
- 複数ステップの戻るで入力が消える。

## Checklist

- [ ] すべての field に visible label がある。
- [ ] helper text は `aria-describedby` で control に関連付いている。
- [ ] required / optional の表示方針が一貫している。
- [ ] validation rule は入力前に理解できる。
- [ ] submit 後の error summary は focus、heading、links、同一文言を持つ。
- [ ] inline error は field の近くにあり、修正方法を示す。
- [ ] client validation と server validation の差分が設計されている。
- [ ] pending state は何が処理中か分かる copy になっている。
- [ ] failure 後も入力値を保持し、再試行できる。
- [ ] mobile keyboard と autofill が field に合っている。
- [ ] high-risk action は undo、review、confirmation のいずれかを持つ。
- [ ] autosave には saved / saving / failed / unsaved の状態がある。

## Sources

- WAI Form Instructions: https://www.w3.org/WAI/tutorials/forms/instructions/
- WAI Validating Input: https://www.w3.org/WAI/tutorials/forms/validation/
- WAI User Notifications: https://www.w3.org/WAI/tutorials/forms/notifications/
- WCAG 2.2 Error Identification: https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html
- WCAG 2.2 Error Suggestion: https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html
- WCAG 2.2 Labels or Instructions: https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html
- WCAG 2.2 Error Prevention: https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html
- WCAG 2.2 Status Messages: https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
- GOV.UK Error Message: https://design-system.service.gov.uk/components/error-message/
- GOV.UK Error Summary: https://design-system.service.gov.uk/components/error-summary/
- web.dev form validation: https://web.dev/learn/forms/validation/
- web.dev autofill: https://web.dev/learn/forms/autofill/
- MDN `inputmode`: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inputmode
- MDN `autocomplete`: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/autocomplete
- Next.js Forms guide: https://nextjs.org/docs/app/guides/forms
- Next.js Form Component: https://nextjs.org/docs/app/api-reference/components/form
- React `<form>`: https://react.dev/reference/react-dom/components/form
- shadcn Field: https://ui.shadcn.com/docs/components/field
- shadcn Forms: https://ui.shadcn.com/docs/forms
- shadcn Alert Dialog: https://ui.shadcn.com/docs/components/alert-dialog
- shadcn Sonner: https://ui.shadcn.com/docs/components/sonner

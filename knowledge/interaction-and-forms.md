# Interaction and Forms

2026-06-13 調査時点では、Next.js docs は Latest Version 16.2.2、React docs は 19.2 を前提にしている。Next.js / React の Actions 系 API は変化しやすいので、実装前に公式 docs を再確認する。

## When to read this file

- Next.js App Router でフォーム送信、Server Actions、`useActionState`、`useFormStatus`、`useOptimistic` を設計するとき。
- pending / submitting / optimistic update / autosave / retry / rollback の状態設計をレビューするとき。
- React Hook Form + Zod、Radix / shadcn、Tailwind で validation UI を作るとき。
- ネットワーク失敗、サーバー validation、権限エラー、重複送信、破壊的操作の回復導線を決めるとき。

## Expert mental model

フォームは「入力 UI」ではなく「ユーザーがリスクを持つ mutation を完了する契約」である。良いフォーム実装は、成功時よりも、遅延・失敗・再送信・戻る・編集再開で品質が出る。

重要な分離:

- Client validation は入力補助。セキュリティ境界ではない。
- Server validation は最終判定。`FormData`、hidden input、Server Function の引数はすべて信頼しない。
- Expected errors は UI state。validation failure、重複、権限不足、外部 API の通常失敗は throw ではなく戻り値で表す。
- Uncaught exceptions は障害。route segment の `error.tsx` や Error Boundary に任せ、ユーザーには retry と状態保持を提供する。
- Pending は「何が処理中か」を示す。フォーム全体を盲目的に disable しない。
- Optimistic UI は「成功確率が高く、rollback が理解できる操作」に限定する。

## Decision rules

- 送信の第一候補は native `<form action={serverAction}>`。JS 未ロードでも成立させたい mutation は Server Action と progressive enhancement を優先する。
- 検索や URL search params 更新は Next.js `next/form` の `<Form action="/search">` を検討する。mutation では Server Action を使い、`method`、`encType`、`target` が必要なら native `<form>` に戻す。
- Server Action では必ず action 内で authentication / authorization を再確認する。認証済みページからしか呼べない想定にしない。
- hidden input は UX 用の値渡しであり、権限や価格や所有者の根拠にしない。追加引数は `bind` を使えるが、それでも server 側で再検証する。
- validation error、重複、在庫切れ、支払い失敗などユーザーが回復できるエラーは `useActionState` の state で返す。
- 予期しない bug、DB 接続障害、invariant violation は throw して Error Boundary に流す。ただしユーザー入力は失わない設計にする。
- `useFormStatus` は `<form>` の子コンポーネントで呼ぶ。同じコンポーネント内で描画している `<form>` は追跡しない。
- `useOptimistic` の setter は Action または Transition 内で呼ぶ。成功後の確定 state と optimistic state が同じ形に収束するよう reducer を設計する。
- irreversible な操作は optimistic delete にしない。取り消せる delete、like、並び替え、軽量設定保存は optimistic の候補になる。
- 送信成功後に uncontrolled input が reset される前提で、失敗時は state に `fields` を返して `defaultValue` に戻す。入力保持が必須なら controlled field か React Hook Form の state を使う。

## Next.js implementation guidance

### Server Action state shape

Server Action の戻り値は UI がそのまま描画できる形にする。例外文字列や Zod の内部形式をそのまま渡さない。

```ts
export type FormState = {
  ok?: boolean
  message?: string
  fields?: {
    email?: string
  }
  fieldErrors?: {
    email?: string[]
  }
}
```

推奨する action:

```ts
'use server'

import { revalidatePath } from 'next/cache'
import { z } from 'zod'

const schema = z.object({
  email: z.string().trim().email('メールアドレスの形式で入力してください'),
})

export async function createSubscriber(
  _prevState: FormState,
  formData: FormData,
): Promise<FormState> {
  const email = String(formData.get('email') ?? '')

  // ここで auth / permission / CSRF 相当の前提を再確認する。
  const parsed = schema.safeParse({ email })

  if (!parsed.success) {
    return {
      message: '入力内容を確認してください',
      fields: { email },
      fieldErrors: parsed.error.flatten().fieldErrors,
    }
  }

  const result = await saveSubscriber(parsed.data)

  if (!result.ok) {
    return {
      message: '保存できませんでした。時間をおいてもう一度送信してください',
      fields: { email },
    }
  }

  revalidatePath('/subscribers')
  return { ok: true, message: '保存しました' }
}
```

推奨する client form:

```tsx
'use client'

import { useActionState } from 'react'
import { useFormStatus } from 'react-dom'
import { createSubscriber, type FormState } from './actions'

const initialState: FormState = {}

function SubmitButton() {
  const { pending } = useFormStatus()

  return (
    <button type="submit" disabled={pending} aria-disabled={pending}>
      {pending ? '保存中' : '保存する'}
    </button>
  )
}

export function SubscriberForm() {
  const [state, formAction] = useActionState(createSubscriber, initialState)
  const emailError = state.fieldErrors?.email?.[0]

  return (
    <form action={formAction} noValidate={false}>
      {state.message && (
        <p id="form-status" aria-live="polite">
          {state.message}
        </p>
      )}

      <label htmlFor="email">メールアドレス</label>
      <p id="email-hint">連絡を受け取れるメールアドレスを入力してください。</p>
      <input
        id="email"
        name="email"
        type="email"
        autoComplete="email"
        defaultValue={state.fields?.email}
        aria-invalid={emailError ? true : undefined}
        aria-describedby={emailError ? 'email-hint email-error' : 'email-hint'}
      />
      {emailError && <p id="email-error">エラー: {emailError}</p>}

      <SubmitButton />
    </form>
  )
}
```

実装上の注意:

- `noValidate={false}` を基本にして HTML constraint validation を活かす。独自 summary を完全制御したいときだけ `noValidate` を使い、同等以上の accessible feedback を実装する。
- `aria-live` は status message に使う。validation summary を post-submit で差し込む場合は、フォーカス移動または `role="alert"` を検討する。
- `aria-invalid` はエラーが存在するときだけ付ける。初期表示から赤枠にしない。
- `aria-describedby` は hint と error を両方参照する。`aria-errormessage` だけに依存しない。
- Server Action の return は serializable にする。`Error`、class instance、DB record object をそのまま返さない。

### React Hook Form + Zod を使う判断

App Router の単純な mutation は `useActionState` で足りる。React Hook Form を使うのは次の条件があるとき:

- field array、依存 field、step ごとの dirty / touched 管理が必要。
- blur 後の再 validation、client side preview、masked input、draft autosave が多い。
- shadcn の Form examples や既存 codebase が React Hook Form を標準にしている。

推奨:

- `zodResolver(schema)` で client と server の schema を共有する。ただし server で必ず `safeParse` し直す。
- `mode: 'onBlur'`、`reValidateMode: 'onChange'` を初期候補にする。最初の keypress から全 field を赤くする `mode: 'onChange'` は慎重に使う。
- `criteriaMode: 'firstError'` を基本にし、password rule のように複数条件を見せる必要がある場合だけ `all` を検討する。
- number は `valueAsNumber` または `z.coerce.number()` を使うが、空文字、桁区切り、locale decimal をどう扱うか明示する。
- `handleSubmit` だけの client submit に閉じず、Server Action / Route Handler で同じ schema と権限確認を実行する。

### Pending, latency, and duplicate submission

- Submit button は pending 中に disable する。フォーム全体は、編集中の値を確認できるよう原則 disable しない。
- pending label は具体的にする。`Loading...` より `保存中`、`招待を送信中`、`支払いを確認中`。
- pending が 300 ms 未満で終わる操作では layout shift する spinner を避け、button label や icon slot 内で状態を置換する。
- 長い処理は段階を分ける。`送信中`、`検証中`、`反映中`、`完了` のうちユーザーに意味があるものだけ見せる。
- retry 可能な失敗は同じ入力を保持し、同じ submit button を `再試行` として使えるようにする。
- idempotency が必要な決済・招待・注文・予約は、client の disable だけでなく server 側の duplicate guard を持つ。

### Optimistic UI

使ってよい:

- Like、bookmark、既読、軽量設定 toggle。
- 並び替え、タグ付け、下書き保存のように rollback の意味が明確な操作。
- delete でも soft delete と undo window がある場合。

避ける:

- 支払い、予約確定、権限付与、不可逆削除、法的合意。
- server が複雑な business rule で結果を変える操作。
- 失敗時の rollback がユーザーに説明できない操作。

実装ルール:

- optimistic item には temporary id と `pending` / `failed` state を持たせる。
- server 成功時に `revalidatePath` / `revalidateTag` / router refresh などで canonical data に収束させる。
- 失敗時は単に消すだけでなく、toast / inline message で「反映できなかった」「再試行」「元に戻した」を示す。
- optimistic delete は undo snackbar / toast の action か trash pattern を伴わせる。

### Autosave

- autosave は「保存されたか不明」を生みやすい。`未保存`、`保存中`、`保存済み 14:32`、`保存できませんでした` の状態を必ず設計する。
- debounce は field の入力ではなく draft mutation にかける。短すぎる debounce は server 負荷と競合を増やす。
- 古い response が新しい入力を上書きしないよう request id / version / updatedAt を比較する。
- offline / network failure では local draft を保持し、再接続時に再送または conflict resolution を出す。
- autosave だけに依存せず、重要操作には明示的な `保存` または `公開` を残す。

### Destructive actions

- reversible なら undo を第一候補にする。confirmation dialog だけで事故を防げるとは考えない。
- irreversible なら `AlertDialog` で対象名、影響、復旧不能性、代替案を短く示す。
- type-to-confirm は、削除対象が高価・共有・復旧不能なときだけ使う。日常操作に乱用すると確認疲れを起こす。
- destructive submit は button variant / placement / copy を分け、primary action と並べて誤クリックを誘発しない。
- server 側で対象 ownership、version、already-deleted を検証し、競合時は「すでに削除済み」などの回復可能 state を返す。

## Tailwind / Radix / shadcn implications

- Tailwind は error state を色だけで表現しない。text、icon、border、`aria-invalid` を組み合わせる。
- shadcn では `FieldGroup`、`Field`、`FieldLabel`、`FieldDescription`、`FieldError` をフォームの基本単位にする。
- shadcn validation は `data-invalid` を `Field` に、`aria-invalid` を control に付ける。
- checkbox / radio / switch のまとまりは `FieldSet` + `FieldLegend` を使う。見た目だけの見出しで grouping しない。
- pending button は `isPending` prop を想像して渡さない。`Spinner` と `disabled` を button 内に合成する。
- destructive confirmation は shadcn / Radix の `AlertDialog` を使い、title と description を省略しない。
- undo / toast は `sonner` の action を使えるが、toast だけを唯一の error 表示にしない。フォームエラーは該当 field と summary に残す。

## Audit / review procedure

1. Form boundary を確認する。native submit、Server Action、Route Handler、client fetch のどれか。JS 無効または hydration 前にどう動くかを確認する。
2. Server Action を読む。auth、authorization、schema validation、duplicate guard、cache revalidation、expected error の戻り値があるかを見る。
3. State shape を読む。field error、form error、success、pending、submitted values が UI で直接使えるかを見る。
4. Label / hint / error の関連付けを確認する。`htmlFor`、`id`、`aria-describedby`、`aria-invalid`、fieldset / legend が揃っているか。
5. Pending を試す。低速 network で submit button、入力保持、二重送信、戻る操作、reload を確認する。
6. Failure を試す。validation error、500、timeout、offline、権限切れ、競合、duplicate submit で入力が残り再試行できるか。
7. Optimistic を試す。成功、失敗、連打、別タブ更新、並び替え競合で canonical data に戻るか。
8. Mobile を試す。keyboard type、autocomplete、viewport scroll、error summary focus、submit button の到達性を確認する。

## Code-review questions

- この field error はユーザーが次に何をすればよいかを言っているか。
- client validation と server validation の rule が食い違ったとき、server の結果が UI に出るか。
- hidden input や client state に権限・価格・role を信頼していないか。
- pending 中にフォームを編集した場合、送信される値と画面表示は矛盾しないか。
- 失敗後に再送できるか。成功したか不明な場合の確認手段はあるか。
- `useFormStatus` が正しい form の子にあるか。
- `useOptimistic` の失敗時に rollback と説明があるか。
- uncontrolled reset によって、ユーザーが成功前に入力した値を失わないか。
- destructive action は reversible、checked、confirmed のどれかを満たしているか。

## Common failure modes and anti-patterns

- `try/catch` で validation error を throw し、Error Boundary に飛ばす。
- `useFormStatus` を form と同じ component で呼び、`pending` が永遠に `false`。
- submit 後に入力値を消してから server error を表示する。
- placeholder を label 代わりにする。
- 初期表示から `:invalid` で全 required field を赤くする。
- toast だけで validation error を表示する。
- optimistic delete が失敗したのに、消えた item を復元しない。
- `type="number"` を電話番号、郵便番号、クレジットカード番号に使い、先頭ゼロや記号を壊す。
- `disabled` にして値を FormData から落とすべきでない field を disable する。読み取り専用なら `readOnly` を検討する。
- Server Action の返り値に raw exception、stack、DB 内部エラー、個人情報を含める。

## Checklist

- [ ] Server Action 内で auth / authorization / validation を実行している。
- [ ] Expected errors は `useActionState` などの state として返している。
- [ ] `useFormStatus` は form の子 component で使っている。
- [ ] pending 中の duplicate submit を client と server の両方で抑止している。
- [ ] field error は label と同じ語彙で、修正方法を含む。
- [ ] error summary と inline error の文言が一致している。
- [ ] 入力値は validation / network failure 後も保持される。
- [ ] optimistic update は rollback / retry / canonical revalidation を持つ。
- [ ] destructive action は undo、confirmation、review のいずれかを持つ。
- [ ] mobile keyboard、autocomplete、inputmode、enterkeyhint を確認している。
- [ ] screen reader で label、hint、error、status が読まれる。

## Sources

- Next.js Forms guide: https://nextjs.org/docs/app/guides/forms
- Next.js Form Component: https://nextjs.org/docs/app/api-reference/components/form
- Next.js Error Handling: https://nextjs.org/docs/app/getting-started/error-handling
- React `useActionState`: https://react.dev/reference/react/useActionState
- React `useFormStatus`: https://react.dev/reference/react-dom/hooks/useFormStatus
- React `useOptimistic`: https://react.dev/reference/react/useOptimistic
- React `<form>`: https://react.dev/reference/react-dom/components/form
- React `'use server'`: https://react.dev/reference/rsc/use-server
- Zod basics: https://zod.dev/basics
- React Hook Form resolvers: https://github.com/react-hook-form/resolvers
- WAI Form Instructions: https://www.w3.org/WAI/tutorials/forms/instructions/
- WAI Validating Input: https://www.w3.org/WAI/tutorials/forms/validation/
- WAI User Notifications: https://www.w3.org/WAI/tutorials/forms/notifications/
- GOV.UK Error Message: https://design-system.service.gov.uk/components/error-message/
- GOV.UK Error Summary: https://design-system.service.gov.uk/components/error-summary/
- web.dev form validation: https://web.dev/learn/forms/validation/
- web.dev autofill: https://web.dev/learn/forms/autofill/
- MDN `inputmode`: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inputmode
- shadcn Field: https://ui.shadcn.com/docs/components/field
- shadcn Alert Dialog: https://ui.shadcn.com/docs/components/alert-dialog
- shadcn Sonner: https://ui.shadcn.com/docs/components/sonner

# UIパターン: 認証とオンボーディング

## このファイルを読むタイミング

- Signup、login、passwordless、passkey、MFA、SSO、account recovery、初回設定、activation checklist、permission request、空状態からの初回行動を設計またはレビューするとき。
- 認証が「安全だが離脱が多い」「簡単だが危険」「初回体験が説明だらけ」「Next.js App Router の redirect / pending / error surface が不安定」という状態になっているとき。
- 2026-06-13 時点の公式 docs では Next.js latest は 16.2.2。App Router の auth guidance、Forms、Redirecting、`unauthorized` / `forbidden` は現行 docs を確認済み。ただし Context7 は `fetch failed` で利用できなかったため、Next.js API の細部は必ず公式 docs URL を優先して再確認する。

## 専門家のメンタルモデル

認証とオンボーディングは、価値提供の前に置かれる「必要な摩擦」である。摩擦をゼロにすることではなく、リスクに比例させ、ユーザーが何を得るために何を渡すのかを理解でき、失敗しても回復できる状態にする。

ユーザーの目的は「ログインすること」ではなく、注文を完了する、チームに参加する、ダッシュボードを見る、設定を終えること。認証 UI はこの目的地への通路なので、以下を同時に満たす必要がある。

- セキュリティ: 攻撃者に情報を与えない、session を守る、risk-based step-up を設計する。
- アクセシビリティ: パスワードマネージャー、copy/paste、autocomplete、明示ラベル、テキストのエラー、キーボード操作を妨げない。
- 理解しやすさ: 必須・任意・後でできる項目を分け、なぜ必要かを説明する。
- 回復可能性: 失敗、期限切れ、ロック、機種変更、MFA 紛失、SSO domain mismatch から戻れる。
- Activation: 初回成功は「アカウント作成」ではなく、ユーザーが価値を得た最初の具体行動で測る。

## 判断規則

### 認証方式を選ぶ

- Consumer / low-risk SaaS: email link、OAuth / OIDC、passkey conditional UI、password + optional MFA を候補にする。初回は最小情報で入れ、value moment 後に progressive profiling する。
- Enterprise / B2B: SSO を優先導線にし、email domain discovery から IdP に誘導する。fallback として magic link または password を残す場合も、enterprise policy と監査ログの要件を確認する。
- Sensitive action: ログイン時に常時強い認証を要求するより、支払い、API key 発行、email 変更、管理者権限付与、MFA 追加・削除で step-up authentication を要求する。
- High-risk / regulated: NIST AAL を基準にし、AAL2 以上では phishing-resistant option を提供する。SMS OTP は UX 補助としては使えても phishing-resistant ではないため、passkey / WebAuthn / security key を優先候補にする。

### Signup で求める情報を削る

- 「今ないとプロダクト価値が出ない」情報だけを required にする。会社名、役職、電話番号、用途、チーム規模、請求情報、通知設定は多くの場合 onboarding 後の progressive profiling で足りる。
- required にするなら、その場で user benefit を説明する。「電話番号を入力してください」ではなく「SMS でログイン回復できるように電話番号を追加できます」のように、価値と任意性を分ける。
- email verification は必要でも、作業を完全に止めない選択肢を検討する。高リスク操作だけ verified email まで gated にし、低リスクの exploration は pending verification banner で許可できるか判断する。

### Password / passwordless / passkey

- パスワードを使う場合は、長さ、blocklist、password manager compatibility を重視する。NIST SP 800-63B-4 は single-factor password に 15 文字以上、MFA と併用する password に 8 文字以上、少なくとも 64 文字の最大長、composition rule や定期変更の禁止、compromised password blocklist を求めている。
- `new-password` / `current-password` / `username` / `one-time-code` / `username webauthn` の `autocomplete` を正しく付ける。random な `id` / `name` は password manager と autofill を壊す。
- password field では paste を禁止しない。OTP も 6 桁を 6 input に分けるなら、全桁 paste、auto-advance、Backspace、screen reader の読み上げ、mobile keyboard を実装し、難しければ single input を選ぶ。
- passkey は「別ボタンで選ばせる」より、既存 username field の autofill に統合する。`autocomplete="username webauthn"` と WebAuthn conditional UI を検討し、password 利用者を同じフォームで扱う。
- magic link / email OTP は入力負担を下げるが、メールアプリ遷移、リンク期限、同一ブラウザに戻れない問題がある。リンクには「この端末で続ける」「別端末で開いた場合のコード入力」を設計する。

### MFA と recovery

- MFA を必須化するなら、必ず複数手段を用意する。TOTP、passkey/security key、push approval、backup codes、verified recovery email / phone など。1 つの紛失で永久ロックしない。
- SMS OTP は phone hijack、recycled number、phishing のリスクを前提に、低リスクの回復補助または fallback として扱う。高リスクでは WebAuthn / passkey を前面に出す。
- backup code は enrollment 直後に提示し、保存済みかの確認を取る。再表示できない設計なら「今保存しないと後で見られない」を明示する。
- account recovery は login より不便でよいが、不透明にしない。所要時間、必要な確認、通知、できない操作、次のステップを表示する。NIST は recovery event で通知を送ることを要求している。
- security questions / KBA は使わない。推測可能で、記憶負荷が高く、WCAG の accessible authentication とも相性が悪い。

### SSO / 組織 discovery

- B2B signup では email 入力後に domain を見て SSO を発見する。ただし「このメールの組織が存在するか」を露出しすぎると enumeration になるため、表示文言は慎重にする。
- SSO エラーは IdP 側の一般エラーで止めない。`domain_not_allowed`、`user_not_assigned`、`email_not_verified`、`clock_skew`、`saml_response_invalid` などを人間が取れる行動に翻訳する。
- 個人 account と組織 account が衝突する場合は、選択肢を出す前に email ownership を確認する。勝手に merge しない。
- logout は app session だけか IdP session も切るのかを明示する。共有端末や kiosk では「このブラウザからサインアウトしました」だけでは不足する。

### Onboarding と activation

- onboarding は説明を見せることではなく、初回 value moment までの task design。NN/g は、ほとんどの app では事前 tutorial より UI 自体を学習可能にし、必要なら contextual help を使うべきだとしている。
- first-run で使ってよい onboarding は、初期価値に不可欠な情報収集、ユーザー文脈に応じた personalization、標準 UI と異なる新しい workflow の練習に限る。
- deck-of-cards tutorial、全機能紹介、標準 icon の説明は原則避ける。必要なら短く、skip 可能、1 screen 1 concept、操作直前に出す。
- activation checklist は「設定を埋めるリスト」ではなく、価値に近い行動を並べる。例: `Invite teammate`、`Connect data source`、`Create first project`、`Publish first report`。完了率だけでなく、time to first value と後続 retention を見る。
- empty state は「空です」で終わらせない。初回 action、sample data、import、template、permission request の理由、後でできる選択を出す。空状態で長文説明を読ませるより、1 つの primary action と 1 つの secondary escape を置く。

### Permission / privacy / trust の文言

- permission は action の直前に求める。初回起動で camera、contacts、location、notifications をまとめて求めない。ユーザーがカメラボタンを押した直後なら camera permission は自然だが、起動直後なら不信になる。
- permission copy は「[app] would like to access [resource] so that you can [benefit/task]」の構造で書く。feature ではなく user benefit を言う。
- privacy copy は約束を小さく具体的にする。「安全に保管します」より「連絡先は招待候補の表示にだけ使い、送信前に確認できます」のように、目的、保存範囲、共有、取り消しを分ける。
- consent は認証サービスの利用条件にしてはいけない追加利用と、サービス提供に不可欠な処理を分ける。拒否しても続けられるなら secondary にする。
- dark pattern を使わない。拒否導線を隠す、推奨ラベルで圧をかける、後戻り不能に見せる、permission を情報ダイアログに偽装する設計は trust debt を作る。

## Next.js 実装ガイド

### Route 構成

- `app/(auth)/login/page.tsx`、`app/(auth)/signup/page.tsx`、`app/(auth)/reset-password/page.tsx` のように auth 専用 route group を作り、authenticated app shell と layout state を分ける。
- public route と protected route の判定を 1 箇所に寄せる。ただし Next.js docs は、Proxy は initial check には使えるが唯一の防衛線にせず、data source 近くの DAL / Server Action / Route Handler で認可するよう求めている。
- return URL は allowlist する。`?next=https://evil.example`、protocol-relative URL、encoded slash、nested redirect を拒否し、内部 path だけを保存する。
- session cookie は server で発行・削除する。Next.js docs の例は `httpOnly: true`、`secure: true`、`sameSite: 'lax'`、`path: '/'` を推奨している。client component で session secret を扱わない。

### Forms / Server Actions / pending 状態

- signup/login は native `<form>` + Server Action を基本にする。Next.js docs は Server Actions が server で実行され、auth provider API / DB 呼び出しに使えると説明している。
- expected validation error は throw せず、typed state として返す。React `useActionState` は state と `pending` を返せるため、field error、form-level error、retry message、rate-limit message を同じ surface に出す。
- `useFormStatus` は submit button など form 内の小さな client component に閉じ込める。pending 中は二重送信を防ぐが、フォーム未入力時から submit button を disabled にし続けない。押したときに何が足りないかがわかるほうが回復しやすい。
- `aria-live="polite"` は form-level result に使う。field error は `aria-describedby` で input に紐づける。WAI はエラーをテキストで示し、top summary では各 field label、修正方法、該当 input への link を含めることを推奨している。
- Server Action 内の `redirect()` は mutation 成功後に使う。Next.js docs では Server Action の `redirect()` は 303 になり、`try/catch` の外で呼ぶべきとされる。失敗時は state を返し、成功時だけ session 作成後に redirect する。

### Redirect / unauthorized / forbidden

- Server Component / Server Function / Route Handler での navigation は `redirect()`。Client Component の event handler では `useRouter().push()`。静的な旧 URL 移行は `next.config.js` の `redirects`。request 前の条件付き auth gate は `proxy.ts` の `NextResponse.redirect` を使う。
- login 済みユーザーが `/login` や `/signup` に来たら、直前の intent があればそこへ、なければ product home へ送る。ただし invite accept、checkout、oauth callback などは redirect loop を必ずテストする。
- Next.js 16 docs の `unauthorized()` / `forbidden()` と `unauthorized.tsx` / `forbidden.tsx` は 401 / 403 UI を作れるが、`authInterrupts` は experimental で production 推奨ではない。採用前に version と risk を確認する。
- 401 と 403 の文言を分ける。401 は「ログインが必要」。403 は「ログイン済みだが権限がない」。403 でログイン画面に戻すと、ユーザーは credential が間違っていると誤解する。

### Tailwind / Radix / shadcn への含意

- Tailwind では `sr-only` をラベル代替に濫用しない。視覚ラベルを基本にし、密な UI で隠す場合も accessible name を残す。
- `focus-visible`、`disabled:`、`aria-invalid:`、`data-[invalid]` など state variant を使い、error / pending / disabled を色だけに依存させない。icon、text、border、message を組み合わせる。
- Radix Form は native constraint validation、accessible validation messages、server-side validation、focus management を持つ。既存 stack に Radix Form があるなら field wiring と `Form.Message` を優先し、独自 `div role="alert"` 乱立を避ける。
- shadcn/ui の Form は React Hook Form / Zod 前提の構成が多い。Server Actions と組み合わせる場合は、client validation は補助、server validation を source of truth にし、server error を field-level `FormMessage` に再注入する。
- OTP input、password toggle、Dialog、Toast を使う場合は、Radix / shadcn component の keyboard behavior と focus trap をそのまま壊さない。Toast だけで auth error を伝えず、form 内にも永続表示する。

### エラーとセキュリティの表示面

- login error は enumeration を避ける。「メールまたはパスワードが違います」のように account existence を隠す。ただし signup、recovery、SSO admin flow では必要な範囲で次の行動を示す。
- rate limit は silent failure にしない。「しばらくしてから再試行」だけでなく、待ち時間、別の方法、support link を出す。認証疲労を防ぐため push MFA 連打には cooldown と attempt visibility を入れる。
- password reset request は、account が存在しなくても同じ確認画面にする。メール本文には reset link の期限、心当たりがない場合、support path を含める。link 使用後は token を失効し、必要なら既存 session を無効化する。
- sensitive change の通知は in-app だけでなく out-of-band に送る。email 変更、MFA 追加・削除、recovery code 再発行、admin role 変更、new device sign-in は通知対象。

## 監査・レビュー手順

1. Funnel map を作る: entry point、required fields、external hops、email/app switch、MFA、permission、redirect destination、first value action を 1 本の図にする。
2. すべての gate に理由を付ける: その gate が security、legal、billing、personalization、team setup、abuse prevention のどれか。理由が曖昧なら後回しにする。
3. Credential compatibility を検査する: password manager autofill、paste、mobile keyboard、`autocomplete`、stable `name` / `id`、show password、OTP paste、passkey conditional UI。
4. Failure matrix を作る: wrong password、unknown email、expired magic link、used reset token、rate limit、MFA lost、SSO not assigned、permission denied、offline、server error、redirect loop。
5. Accessibility を手動で確認する: keyboard only、screen reader form labels、error summary、focus movement、`aria-live`、high contrast、zoom 200%、mobile viewport with keyboard。
6. Security review を通す: session cookie flags、CSRF on state-changing routes、open redirect、account enumeration、token expiry、replay prevention、re-auth for sensitive action、audit log。
7. Activation を計測する: signup completion ではなく first meaningful action、time to first value、onboarding checklist completion、permission grant after rationale、recovery success rate を見る。

## コードレビュー質問

- この field は初回価値に必須か。後で聞けるなら signup から外しているか。
- `autocomplete` は正しいか。`username`、`current-password`、`new-password`、`one-time-code`、`username webauthn` を使い分けているか。
- password / OTP の paste を妨げていないか。single OTP input で済む場面に 6 input を作っていないか。
- expected auth error を Error Boundary に投げていないか。`useActionState` / form state で回復可能にしているか。
- 成功時の `redirect()` は `try/catch` の外か。session 作成、cache invalidation、redirect の順序は正しいか。
- Proxy の auth check に依存しきっていないか。DAL、Server Action、Route Handler で data-level authorization をしているか。
- return URL は内部 path allowlist か。invite / checkout / oauth callback の redirect loop テストはあるか。
- 401 と 403 の UI が分かれているか。権限不足を再ログインで解決できるように見せていないか。
- MFA enrollment は backup / recovery の登録まで含むか。紛失時の導線と通知があるか。
- permission request はユーザー操作直後か。copy は user benefit を説明し、拒否と後から有効化の道を示しているか。
- activation checklist は product value に直結するか。単なる profile completeness になっていないか。

## よくある失敗とアンチパターン

- Signup で marketing profiling を必須化し、価値到達前に離脱させる。
- 「安全のため」とだけ書いて MFA / phone / ID verification を求める。
- password composition rule を増やし、長い passphrase と password manager を邪魔する。
- password paste を禁止する、OTP を 1 桁ずつしか paste できない、`type="number"` で先頭ゼロを壊す。
- show password button に `type="button"` を付け忘れ、Enter で submit より先に発火する。
- unknown email と wrong password で異なる status / timing / message を返し、enumeration できる。
- email verification や magic link で別端末遷移を想定せず、ユーザーが元の flow に戻れない。
- SSO エラーを IdP の raw error のまま出し、ユーザーにも管理者にも次の行動がわからない。
- permission を初回起動で一括要求し、拒否された後の手動設定導線がない。
- onboarding carousel で全部説明し、実際の empty state には primary action がない。
- Toast だけで auth error を出し、screen reader や再確認に残らない。
- Proxy redirect だけでデータ保護したつもりになり、API / Server Action から権限外データが取れる。
- `redirect()` を `try/catch` 内で握りつぶし、成功したのに form error になる。
- session cookie を client-readable にする、logout で server session を失効しない、reset 後も古い session が残る。

## チェックリスト

- [ ] Signup の required fields は初回価値に必要なものだけ。
- [ ] SSO、OAuth、passkey、password、magic link の優先順位が user segment と risk に合っている。
- [ ] Password policy は長さ、blocklist、paste、password manager、show password を満たし、composition rule と定期変更を避けている。
- [ ] MFA は複数手段、backup code、紛失時 recovery、通知、step-up 条件を持つ。
- [ ] OTP は `type="text"`、`inputmode="numeric"`、`autocomplete="one-time-code"`、paste 対応。
- [ ] Passkey は conditional UI と `autocomplete="username webauthn"` を検討済み。
- [ ] Account recovery は token expiry、single-use、rate limit、通知、session invalidation、support path を含む。
- [ ] Auth forms は native `<form>`、明示 `label`、`aria-describedby`、form-level `aria-live`、top error summary を持つ。
- [ ] Next.js Server Actions は server validation を source of truth にし、expected error を state として返す。
- [ ] Success redirect は session 作成後、`try/catch` 外で実行される。
- [ ] Protected data は Proxy だけでなく DAL / Server Action / Route Handler で認可される。
- [ ] `returnTo` / `next` は内部 allowlist で open redirect を防ぐ。
- [ ] 401 / 403 / expired / rate-limited / SSO mismatch の UI が別々に設計されている。
- [ ] Permission request は文脈内、benefit copy、拒否後の代替導線、後から変更する道を持つ。
- [ ] Onboarding は skip 可能、短い、文脈内、activation action に接続している。
- [ ] Empty state は primary action、sample/template/import、後でできる選択を示す。

## Sources

- Next.js Authentication guide: https://nextjs.org/docs/app/guides/authentication
- Next.js Forms guide: https://nextjs.org/docs/app/guides/forms
- Next.js Redirecting guide: https://nextjs.org/docs/app/guides/redirecting
- Next.js `unauthorized` API: https://nextjs.org/docs/app/api-reference/functions/unauthorized
- Next.js `forbidden` API: https://nextjs.org/docs/app/api-reference/functions/forbidden
- React `useActionState`: https://react.dev/reference/react/useActionState
- W3C WAI WCAG 2.2 Accessible Authentication (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html
- W3C WAI WCAG 2.2 Accessible Authentication (Enhanced): https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-enhanced.html
- W3C WAI Forms: Labeling Controls: https://www.w3.org/WAI/tutorials/forms/labels/
- W3C WAI Forms: Form Instructions: https://www.w3.org/WAI/tutorials/forms/instructions/
- W3C WAI Forms: User Notification: https://www.w3.org/WAI/tutorials/forms/notifications/
- W3C WAI WCAG 2.2 Error Identification: https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html
- web.dev Sign-in form best practices: https://web.dev/articles/sign-in-form-best-practices
- web.dev Passkey form autofill: https://web.dev/articles/passkey-form-autofill
- web.dev SMS OTP form best practices: https://web.dev/articles/sms-otp-form
- web.dev Discoverable credentials deep dive: https://web.dev/articles/webauthn-discoverable-credentials
- NIST SP 800-63B-4 Authentication and Authenticator Management: https://pages.nist.gov/800-63-4/sp800-63b.html
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP Multifactor Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html
- Nielsen Norman Group, Mobile-App Onboarding: https://www.nngroup.com/articles/mobile-app-onboarding/
- Nielsen Norman Group, Permission Requests: https://www.nngroup.com/articles/permission-requests/
- Radix Form docs: https://www.radix-ui.com/primitives/docs/components/form
- shadcn/ui Forms docs: https://ui.shadcn.com/docs/forms
- Tailwind CSS state variants: https://tailwindcss.com/docs/hover-focus-and-other-states
- Tailwind CSS screen-reader-only utilities: https://tailwindcss.com/docs/display#screen-reader-only

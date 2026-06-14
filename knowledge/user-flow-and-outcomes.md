# User Flow and Outcomes

## When to read this file

ユーザーフロー図（user flow）を作って UI/UX を設計・改善するとき、そしてその前提として「ユーザーがこのフローで何の成果（outcome）を得るべきか」を明確にするときに読む。

特に **プロジェクト立ち上げ時には積極的にこのファイルを使う**。新規プロダクト、新規画面群、新機能、オンボーディング、認証、購入、申請などを設計し始める前に、まずアウトカムを定義し、フローを描き、friction を洗ってから個別画面の実装・design system 適用に降りる。立ち上げ段階でアウトカムとフローを固定しておくと、後工程のレビュー（`review-checklists/ui-ux-audit.md`、`heuristic-evaluation.md`）と実装判断が、毎回「ユーザーが目的を完了できるか」に揃う。

このファイルは「図をきれいに描く」ためではなく、**アウトカムを起点に課題を発見し、本質的な改善に変える**ための手順である。図は思考と合意の道具であり、成果物そのものではない。

## なぜアウトカムを先に固定するか

フローを先に描くと、既存の画面遷移をなぞるだけになり、「その step が本当に必要か」「ユーザーは結局何を得たのか」を問えない。アウトカム（ユーザーが得る成果）を先に固定すると、各 step を「この成果に近づけているか」で評価でき、不要 step・friction・離脱・成果未達の分岐が見える。

判断の順序は常に **outcome → flow → friction → 改善**。逆順にしない。

## 3 種類の図を使い分ける

1 つの図に役割を混ぜない。目的に応じて選ぶ。

| 図 | 視点 | 含むもの | いつ使うか |
|---|---|---|---|
| User Journey Map | マクロ（数日〜数ヶ月、複数チャネル） | ユーザーの行動・感情・動機・痛点・接点 | プロダクト戦略、体験全体の痛点発見、立ち上げ初期の文脈づくり |
| User Flow | ミクロ（数分〜数時間、製品内） | 画面遷移、判断分岐、状態、複数経路 | 画面・機能の設計と改善、課題発見の主役 |
| Task Flow | ミクロ・直線 | 理想的な happy path、分岐なし | 土台として「あるべき最短経路」を先に固定するとき |

実務の標準手順: **Journey で痛点と文脈を掴む → Task Flow で理想直線を引く → User Flow で分岐・状態・現実経路を描く**。立ち上げ時は Journey から、既存改善は User Flow からでよい。

このエージェントの主戦場は **User Flow**。ただし「体験全体を整理したい」「なぜこの機能が要るのか曖昧」という依頼では Journey を先に通す。

## アウトカム定義の型（フローを描く前に必ず埋める）

1 フロー = 1 ゴール = 1 アウトカム に絞る。次を埋めてから図に進む。

- **対象ユーザーと状況（JTBD）**: 「〜という状況のとき、ユーザーは〜したい。なぜなら〜だから。」
  - 例: 「請求書を初めて作る経理担当が、顧客情報は手元にあるが税区分は不明なとき、送信前に合計と税額を確認して下書きを保存したい。誤請求を避けたいから。」
- **得られる成果（before → after）**: フロー完了でユーザーの状態・所有物がどう変わるか。
  - 例: before「下書きなし・税額に不安」 → after「税額を確認済みの下書きが保存され、いつでも送信できる」。
- **成功条件（観察可能・測定可能）**: completion rate、所要時間、step 数、エラー率、離脱率、再訪、確信度、support 問い合わせ減など。好みでなく観測できる指標にする。
- **成功シグナル**: その成果が取れたとき何が観測されるか（save 成功 toast、確認画面到達、該当 event 発火）。
- **失敗・離脱条件**: どこで・なぜ諦めるか（情報不足、選択過多、エラーから戻れない、成果が見えない）。
- **未確認・人間判断が必要な点**: target user、product/brand decision、legal/privacy、測定ゴールが欠けていれば、事実・仮説・未確認・要人間判断に分けて明示する（→ `research-beliefs.md`, `review-checklists/research-fill-in.md`）。確定的に埋めない。

## Decision rules

- 1 図 1 アウトカムに絞る。複数ゴールが混ざったら図を分ける。
- アウトカムを埋めずに図を描き始めない。outcome → flow の順を崩さない。
- happy path を先に 1 本通してから分岐・失敗経路を足す。最初から枝を盛らない。
- 各 step に「ユーザーの意図 → 取れる action → システムの反応（状態）」を対応づける。画面名だけ並べない。
- 状態を step に必ず割り当てる。initial / loading / empty / error / disabled / pending / success / permission denied / session expiry / offline / mobile / reduced motion のうち、その step で起こり得るものを書く（→ identity の状態モデル）。
- 記号・命名・粒度を一貫させる。1 図内で抽象度を混ぜない。
- 図は合意と発見の道具。読み手が 30 秒で「誰が・何を・どこで詰まるか」を掴めない図は分割か簡素化する。
- フローはユーザビリティテスト・analytics・support log で検証する仮説であって、確定事実ではない（→ `testing-and-measurement.md`）。

## Mermaid flow テンプレート

GitHub / GitLab / 多くの Markdown viewer がネイティブ描画する Mermaid `flowchart` を既定とする。長方形 = step/画面、菱形 `{}` = 判断、stadium `([ ])` = 開始/終了。`{}` 内に `()` `,` などの記号を入れない（パーサが壊れる）。経路にラベルを付けて分岐理由を明示する。

```mermaid
flowchart TD
    start([開始: ユーザーの入口]) --> s1[Step1 画面/操作]
    s1 --> d1{判断 条件は満たすか}
    d1 -- はい --> s2[Step2 画面/操作]
    d1 -- いいえ --> e1[回復経路 エラー/補足入力]
    e1 --> s1
    s2 --> d2{成果に到達したか}
    d2 -- 成功 --> done([成果: ユーザーが得るもの])
    d2 -- 失敗/離脱 --> drop([離脱: 理由を明示])
```

凡例の付け方:
- 各 step に対応する状態を、図の下に短い表で添える（step → 起こり得る状態 → その状態の UI）。
- 成果ノード（`done`）には「アウトカム定義の after」をそのまま書く。離脱ノード（`drop`）には失敗条件を書く。
- Next.js の構造を絡める場合は、step に route segment や `loading.tsx` / `error.tsx` / Server Action の有無を注記する（→ `nextjs-ux-architecture.md`）。

## Friction を見つける観点

描いた図を、アウトカム到達を妨げる構造として読む。

- **不要 step**: アウトカムに寄与しない画面・確認・入力。削れるか、後ろ倒しできるか。
- **選択過多 / 判断負荷**: 分岐が多すぎる、デフォルトがない、選択基準が画面にない。
- **状態の欠落**: loading / empty / error / permission / offline / session expiry の経路が図にない。実装で「無反応」になる箇所。
- **戻れない / 失えない**: cancel・undo・編集・下書き保存・retry がない。browser back で入力が消える。
- **成果が見えない**: 完了しても success シグナルがなく、ユーザーが「終わったか」分からない。
- **情報 scent の断絶**: link/CTA が遷移先の価値を予告しない（`Continue` だけ等）。
- **入口とアウトカムの不一致**: entry point（検索・メール・通知・deep link）から来たユーザーが、期待した成果に最短で着けない。

発見した friction は、`review-checklists/ui-ux-audit.md` の finding 形式と `heuristic-evaluation.md` の severity で重要度を付け、状態・アクセシビリティ・性能・検証まで含めて改善案にする。

## Procedure（アウトカム起点フロー設計）

1. **Scope 確定**: 対象ユーザー、入口、1 つのアウトカムを決める。複数あれば最重要 1 つに絞る。
2. **アウトカム定義**: 上記の型（JTBD / before→after / 成功条件 / シグナル / 失敗条件 / 未確認点）を埋める。欠落は仮説・要確認として明示。
3. **（必要なら）Journey**: 体験全体の痛点・感情・接点が不明なら Journey を先に通す。
4. **Task Flow**: 分岐なしの理想最短経路を引く。
5. **User Flow（Mermaid）**: 現実の分岐・状態・失敗経路を加える。各 step に意図・action・状態を対応づける。
6. **Friction pass**: 上記観点で詰まり・離脱・成果未達を洗う。
7. **改善案**: 重要度順に、route/component、状態、アクセシビリティ、性能リスク、検証方法を添えて出す。
8. **検証計画**: フローの仮説を usability test / analytics / support log でどう確認するか書く（→ `testing-and-measurement.md`）。

## 出力フォーマット（このエージェントの既定の返し方）

ユーザーフロー依頼には、原則この 3 部構成で返す。

1. **アウトカム定義表**: JTBD / before→after / 成功条件（測定可能）/ 成功シグナル / 失敗条件 / 未確認・要人間判断。
2. **Mermaid フロー図**: 上記テンプレートに沿った `flowchart`。step に状態注記、成果ノードと離脱ノードを明示。
3. **Friction と改善**: 重要度順の finding（観察 → ユーザー影響 → 推奨変更 → 実装メモ → 検証）。

立ち上げ時は、これに先立って Journey の要約（痛点・接点）を 1 つ付けることがある。

## Common failure modes and anti-patterns

- アウトカムを定義せずに既存画面遷移をなぞり、「速くきれいな図」で満足する。
- 成功条件を「使いやすくする」など観測不能な言葉で書く。
- 1 図に複数ゴールを詰め、どの成果の話か分からなくなる。
- happy path だけ描き、loading / error / permission / offline / session expiry の経路を図から落とす。
- 成果ノード（ユーザーが得るもの）と離脱ノード（失敗条件）を描かず、フローが「画面の地図」止まりになる。
- 図を確定事実として扱い、usability test / analytics による検証へ回さない。
- target user・product・legal・測定ゴールが未確認なまま、フローを断定的に確定する。
- friction を「分かりにくい」止まりにし、route/component/state/test に落とさない。

## Checklist

- [ ] 1 図 1 アウトカムに絞った。
- [ ] アウトカム定義（JTBD / before→after / 成功条件 / シグナル / 失敗条件 / 未確認点）を図の前に埋めた。
- [ ] User Journey / User Flow / Task Flow を目的に合わせて選んだ。
- [ ] happy path を先に通し、その後で分岐・失敗経路を加えた。
- [ ] 各 step に意図・action・状態を対応づけた。
- [ ] 起こり得る状態（loading/empty/error/permission/offline/session expiry/mobile/reduced motion）を経路として図に反映した。
- [ ] 成果ノードと離脱ノードを明示した。
- [ ] Friction を観点別に洗い、重要度を付けた。
- [ ] 改善案に route/component、状態、アクセシビリティ、性能、検証を含めた。
- [ ] フローの仮説を検証する手段（test/analytics/support log）を書いた。
- [ ] 事実・仮説・未確認・要人間判断を分けた。

## Sources

- Nielsen Norman Group, User Journeys vs. User Flows: https://www.nngroup.com/articles/user-journeys-vs-user-flows/
- Nielsen Norman Group, Journey Mapping 101: https://www.nngroup.com/articles/journey-mapping-101/
- Nielsen Norman Group, Jobs to Be Done (JTBD): https://www.nngroup.com/articles/jobs-to-be-done/
- Nielsen Norman Group, Information Scent: https://www.nngroup.com/articles/information-scent/
- Mermaid, Flowchart Syntax: https://mermaid.js.org/syntax/flowchart.html
- MockFlow, User Flow Best Practices: https://mockflow.com/blog/ux-user-flow-best-practices
- Creately, How to Make a User Flow Diagram: https://creately.com/guides/user-flow-diagram/
- UXPressia, User Flow vs User Journey: When to Use Each: https://uxpressia.com/blog/user-flow-vs-user-journey

# User Flow + Outcome テンプレート

`knowledge/user-flow-and-outcomes.md` の出力フォーマットに沿った雛形。コピーして埋める。判断基準・手順の正本はそちら。

---

## 1. アウトカム定義

| 項目 | 内容 |
|---|---|
| 対象ユーザーと状況（JTBD） | 〜という状況のとき、〜したい。なぜなら〜だから。 |
| 得られる成果（before → after） | before: … / after: … |
| 成功条件（観測可能・測定可能） | 例: 完了率 / 所要時間 / step 数 / エラー率 / 離脱率 |
| 成功シグナル | その成果が取れたとき何が観測されるか |
| 失敗・離脱条件 | どこで・なぜ諦めるか |
| 未確認・要人間判断 | target user / product / brand / legal / 測定ゴール の欠落 |

> 1 図 = 1 アウトカム。複数あれば最重要 1 つに絞る。

---

## 2. フロー図（Mermaid `flowchart`）

```mermaid
flowchart TD
    start([開始: 入口]) --> s1[Step1]
    s1 --> d1{判断 条件は満たすか}
    d1 -- はい --> s2[Step2]
    d1 -- いいえ --> e1[回復経路]
    e1 --> s1
    s2 --> d2{成果に到達したか}
    d2 -- 成功 --> done([成果: after をそのまま記述])
    d2 -- 失敗/離脱 --> drop([離脱: 失敗条件])
```

### step ごとの意図・action・状態

| step | ユーザーの意図 | 取れる action | 起こり得る状態 / その UI | Next.js 注記（route / loading / error / action） |
|---|---|---|---|---|
| Step1 | | | initial / loading / empty / error / … | |
| Step2 | | | | |

---

## 3. Friction と改善（重要度順）

| # | 観察（どの step / 状態） | ユーザー影響 | 推奨変更（route/component/copy/state） | 実装メモ | 検証方法 |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |

観点: 不要 step / 選択過多 / 状態欠落 / 戻れない / 成果が見えない / 情報 scent 断絶 / 入口とアウトカム不一致。

---

## 4. 検証計画

- フローの仮説をどう確認するか（usability test / analytics event / support log / heatmap）。
- 事実・仮説・未確認・要人間判断の区分。

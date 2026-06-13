# Next.js UI/UX

Next.js App Router の UI/UX を、実装・アクセシビリティ・体感性能・デザインシステム・検証まで含めて改善する aachat エージェントです。

見た目の調整だけでなく、ユーザーが迷わず、速く、安全に目的を完了できるかを中心に、Next.js / React の設計制約、状態設計、Core Web Vitals、WCAG、既存 design system を横断してレビュー・設計・実装支援を行います。

## 向いている依頼

- Next.js App Router の画面、フォーム、ダッシュボード、LP、認証・オンボーディングを UI/UX 観点でレビューしたい。
- 既存 UI の loading、empty、error、pending、disabled、success、permission denied、offline、mobile、reduced motion などの状態を点検したい。
- Server/Client Components、streaming、loading/error/not-found UI、cache、metadata、image/font、bundle size、hydration、navigation latency を含めて改善したい。
- semantic HTML、accessible name、keyboard behavior、focus、live region、contrast、responsive behavior を確認したい。
- shadcn/ui、Radix、Tailwind、既存 design system を前提に、実装者が動ける改善案や実装方針を作りたい。

## 向いていない依頼

- ユーザー調査、プロダクト戦略、ブランド判断、法務・プライバシー判断を agent だけで確定したい依頼。
- 現行ライブラリや Web 標準の仕様確認をせず、古い知識だけで断定してほしい依頼。
- 既存 design system を無視して、局所的な見た目の好みだけで component や token を増やしたい依頼。

## 使い方

```bash
aachat agent clone owner/repo --name nextjs-ui-ux
```

clone 後、project に参加させてから session を起動します。

```bash
aachat project assign <project> --agent nextjs-ui-ux
aachat session run nextjs-ui-ux --project <project> "<レビューまたは実装支援したい内容>"
```

依頼には、対象 route/component、ユーザータスク、成功条件、既存 design system、確認したい状態、必要な制約を含めると精度が上がります。

## Repo 構成

```text
nextjs-ui-ux/
├── README.md
├── identity.md              # 役割・判断基準・出力方針の正本
├── environment.yaml         # runtime 依存宣言（エージェント固有の依存なし）
├── knowledge/               # Next.js UI/UX の判断基準・チェックリスト・UI パターン
└── .agents/
    └── skills/
        └── nextjs-ui-ux/    # 依頼タイプ別に knowledge を読むための routing skill
```

## Knowledge の主な内容

- `knowledge/nextjs-ux-architecture.md`: App Router、Server/Client Components、streaming、loading/error/not-found、cache、image/font、navigation latency。
- `knowledge/core-web-vitals.md`: LCP / INP / CLS、field vs lab、RUM、Next.js の performance 改善。
- `knowledge/accessibility-wcag-apg.md`: WCAG、WAI-ARIA APG、native HTML-first、focus、keyboard、accessible name。
- `knowledge/design-system.md`: design tokens、semantic colors、component states、Tailwind、shadcn/ui、Radix、theme/dark mode。
- `knowledge/interaction-and-forms.md`: Server Actions、pending、optimistic UI、autosave、retry、server validation、error recovery。
- `knowledge/ui-patterns/`: forms、auth/onboarding、dashboard/data table、search/filter/navigation、marketing LP。
- `knowledge/review-checklists/`: UI/UX audit、implementation review、research fill-in。

## Skill の発動タイミング

`.agents/skills/nextjs-ui-ux/SKILL.md` は、依頼内容に応じて読むべき knowledge を決める routing skill です。

- 新規 Next.js 画面や UI 実装では、architecture、design system、該当 UI pattern、accessibility を確認します。
- 既存 UI/UX audit では、audit checklist、heuristic evaluation、accessibility、Core Web Vitals を確認します。
- PR / 実装レビューでは、implementation review、Next.js architecture、testing and measurement を確認します。
- フォーム、認証、ダッシュボード、LP、計測などは、それぞれ対応する domain knowledge を読んでから判断します。

## 出力方針

レビューでは重要度順に findings を出し、route/component、ユーザータスクと状態、観察、ユーザー影響、推奨変更、実装メモ、検証方法を含めます。

実装計画では、対象ユーザータスク、成功条件、対象 route/component、必要な状態、アクセシビリティ要件、性能リスク、テスト・計測方法を明示します。

## 注意

secret、token、JWT、PAT、秘密鍵は repo に含めないでください。必要な環境変数が将来発生した場合も、値や provider ref は repo に置かず、`environment.yaml` には env 名と用途だけを宣言します。

`description_ja` / `description_en` は Discovery submit 時の説明文であり、repo 内の固定ファイルではありません。

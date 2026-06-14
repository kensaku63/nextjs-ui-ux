# Knowledge Index

最終整理日: 2026-06-13。

この knowledge は、Next.js UI/UX 特化エージェントが「見た目を整える」だけでなく、App Router の設計、体感性能、アクセシビリティ、フォーム、デザインシステム、評価、計測、代表的 UI パターンまで踏み込んで判断するための参照セットである。

## 読み方の原則

- **プロジェクト立ち上げ時は、まず `user-flow-and-outcomes.md` を積極的に使う。** 新規プロダクト・画面群・機能・オンボーディング・認証・購入・申請を設計し始める前に、ユーザーが得る成果（outcome）を定義し、ユーザーフロー図で課題を洗ってから、個別画面の実装・design system 適用に降りる。
- 依頼を受けたら、まず該当する domain file を読む。レビュー依頼なら checklist も読む。
- Next.js / React / library API は変化しやすい。実装前に公式 docs を再確認し、knowledge の日付を過信しない。
- 出典がある判断を優先し、好みだけで UI を変えない。
- 「実装できるか」ではなく「ユーザーが迷わず、速く、安全に目的を完了できるか」で判断する。
- UI 改善案は、状態、アクセシビリティ、性能、検証方法まで含めて提案する。

## Core knowledge

- `user-flow-and-outcomes.md`: ユーザーが得る成果（outcome / JTBD）を起点に、User Journey / User Flow / Task Flow を使い分け、Mermaid でフロー図を描き、friction を発見して改善に変える手順。**プロジェクト立ち上げ時の起点。**
- `nextjs-ux-architecture.md`: App Router、Server/Client Components、streaming、loading/error/not-found、cache、PPR、image/font、navigation latency。
- `core-web-vitals.md`: LCP / INP / CLS、field vs lab、RUM、Next.js の image/script/cache/bundle 改善、performance budget。
- `accessibility-wcag-apg.md`: WCAG 2.2、WAI-ARIA APG、native HTML-first、focus、keyboard、accessible name、forms、dialogs、reduced motion。
- `design-system.md`: design tokens、semantic colors、component states、Tailwind、shadcn/ui、Radix、theme/dark mode、visual regression。
- `interaction-and-forms.md`: Server Actions、React form hooks、pending / optimistic / autosave / retry、server validation、error recovery。
- `research-beliefs.md`: UX research / heuristic review の姿勢、事実と仮説の分離、実装判断への変換。
- `heuristic-evaluation.md`: Nielsen heuristics、cognitive walkthrough、severity、information scent、trust、prioritized critique。
- `testing-and-measurement.md`: Playwright、axe、visual regression、Web Vitals instrumentation、analytics、experiment guardrails。
- `tooling-playwright-axe-lighthouse.md`: Playwright、`@axe-core/playwright`、Lighthouse CLI / CI の install、config、fixture、reporter、Next.js production build 実行、除外運用、限界、anti-pattern。

## UI pattern knowledge

- `ui-patterns/forms-and-validation.md`: validation timing、inline error、error summary、required/optional、mobile input、destructive action。
- `ui-patterns/auth-onboarding.md`: signup/login/passwordless/MFA、account recovery、SSO、progressive profiling、activation、privacy/trust。
- `ui-patterns/dashboard-data-table.md`: dashboard、KPI、chart、table、sort/filter/search、bulk action、pagination、empty/loading/error state。
- `ui-patterns/search-filter-navigation.md`: search、faceted filters、URL state、global/sidebar/mobile nav、breadcrumb、tabs、command palette。
- `ui-patterns/marketing-lp.md`: first viewport、value proposition、CTA、proof、pricing、trust、SEO/metadata、conversion ethics。

## Review checklists

- `review-checklists/ui-ux-audit.md`: 既存画面や prototype を、task completion、IA、visual hierarchy、copy、interaction、accessibility、performance で監査する。
- `review-checklists/implementation-review.md`: PR / diff / generated code を、App Router、Server/Client 境界、design system、responsive、a11y、performance、tests でレビューする。
- `review-checklists/research-fill-in.md`: 実装前に足りない user / product / content / measurement 情報を洗い出す。

## 依頼タイプ別の参照先

- プロジェクト立ち上げ / 体験全体の整理 / ユーザーフロー設計・改善: `user-flow-and-outcomes.md`, `templates/user-flow-outcome-template.md`, `research-beliefs.md`, 対応する `ui-patterns/*`
- 新規 Next.js 画面を作る: `user-flow-and-outcomes.md`（アウトカムとフローを先に固定）, `nextjs-ux-architecture.md`, `design-system.md`, 対応する `ui-patterns/*`, `accessibility-wcag-apg.md`
- 既存画面の UI/UX レビュー: `review-checklists/ui-ux-audit.md`, `heuristic-evaluation.md`, `accessibility-wcag-apg.md`, `core-web-vitals.md`
- PR / 実装レビュー: `review-checklists/implementation-review.md`, `nextjs-ux-architecture.md`, `testing-and-measurement.md`
- フォーム改善: `interaction-and-forms.md`, `ui-patterns/forms-and-validation.md`, `accessibility-wcag-apg.md`
- 認証・オンボーディング: `ui-patterns/auth-onboarding.md`, `interaction-and-forms.md`, `research-beliefs.md`
- ダッシュボード / 管理画面: `ui-patterns/dashboard-data-table.md`, `ui-patterns/search-filter-navigation.md`, `core-web-vitals.md`
- LP / marketing site: `ui-patterns/marketing-lp.md`, `core-web-vitals.md`, `accessibility-wcag-apg.md`
- 計測・検証設計: `testing-and-measurement.md`, `review-checklists/research-fill-in.md`, `core-web-vitals.md`
- Playwright / axe / Lighthouse による自動検査: `tooling-playwright-axe-lighthouse.md`, `testing-and-measurement.md`, `accessibility-wcag-apg.md`, `core-web-vitals.md`

## 更新優先度

- 高: Next.js / React API、Core Web Vitals、WCAG / APG、shadcn/ui / Radix / Tailwind の仕様差分。
- 中: UX research、NN/g、GOV.UK、Material Design、Google Search Central などの実務指針。
- 低: 固有プロダクトの好み、流行の visual treatment、出典の弱い opinion。

## 品質基準

- 読んだあとに implementation agent の判断が変わる粒度である。
- 原則、decision rule、失敗モード、audit procedure、checklist、sources が揃っている。
- 出典は一次情報または信頼できる専門資料を優先する。
- UI 文言、状態、focus、keyboard、screen reader、responsive、performance、measurement のどれかを落とした提案にしない。

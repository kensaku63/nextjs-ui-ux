# Review Checklist: Research Fill-in

## When to read this file

Next.js UI/UX specialist agent の `knowledge/` を別セッションで埋める、更新する、レビューする前に読む。目的は、読んだ資料の要約ではなく、実装エージェントの判断が変わる形に変換すること。特に、Next.js、React、Tailwind、Radix、shadcn、Playwright、WCAG、Web Vitals、analytics、experiment、privacy のように仕様や推奨が変わりやすい領域で使う。

## Expert mental model

良い knowledge は「情報」ではなく「行動を変える rule」である。各主張は次の形に落とす。

- Context: いつ読むか、どの問題に効くか。
- Mental model: なぜその判断になるか。
- Decision rule: 実装時に何を選び、何を避けるか。
- Next.js implication: App Router、Server/Client Components、routing、image/font/script、instrumentation、Tailwind、Radix/shadcn にどう反映するか。
- Audit step: レビューや CI でどう確認するか。
- Failure mode: どんな壊れ方を予防するか。
- Source: どの一次情報に基づくか、確認日、古くなりやすい条件。

## Decision rules

- API、CLI、file convention、version-specific behavior は公式 docs を一次情報にする。Next.js は official docs を優先し、Context7 が使える場合は `/vercel/next.js` で確認する。
- Standard は W3C/WAI、WHATWG、MDN、web.dev/Chrome、GOV/service standards などを優先する。個人 blog は補助に留める。
- library behavior は公式 docs、release notes、source repo、maintainer docs を優先する。Stack Overflow や古い article は、現在仕様の確認に使わない。
- UX research や product decision は、NN/g、GOV.UK Service Manual、Baymard、large product engineering case study、査読論文/企業研究を参考にしつつ、対象 product の user research が必要かを明示する。
- 古くなりやすい claim には確認日を書く。例: Next.js latest version、App Router API、Tailwind v4 syntax、shadcn CLI、Radix behavior、Playwright options、Core Web Vitals thresholds、WCAG recommendation、privacy/legal requirements。
- 競合する資料がある場合は、片方に寄せず「前提」「適用条件」「採用する rule」「保留する open question」を書く。
- 実装エージェントが決められないことは埋めない。target user、success metric、brand tone、legal copy、analytics owner、experiment power、アクセシビリティ方針が不明なら open question にする。
- Sources は direct URL を置く。長い引用は避け、必要なら短い要約にする。

## Research procedure

1. 対象ファイルを読む。既存の見出し、粒度、関連 knowledge との重複を確認する。
2. 調査 question を1から3個に絞る。例: 「Next.js App Router で Web Vitals をどう計測すべきか」「Playwright visual regression を CI gate にする条件は何か」。
3. current date を記録する。unstable/current framework fact は live research で確認する。
4. source hierarchy を決める。Next.js/React docs、Playwright docs、W3C/WAI、web.dev/Chrome、Tailwind/Radix/shadcn docs、GOV/NN/g、product engineering case study の順で探す。
5. 公式 docs で API と用語を確認する。version、last updated、deprecated option、new file convention、CLI command をメモする。
6. standard docs で normative requirement を確認する。WCAG success criteria、ARIA pattern、Core Web Vitals threshold、evaluation method を implementation rule に変換する。
7. product/UX 資料で「自動テストでは分からないこと」を抽出する。必要な research method、参加者、data source、decision owner を書く。
8. 収集した情報を、mental model、decision rules、Next.js guidance、audit procedure、failure modes、checklist に分解する。
9. 各 rule に反例または例外を付ける。例: visual snapshot は dynamic data には不向き、Lighthouse は field INP の代替ではない、Radix は label 付与までは保証しない。
10. Sources を末尾にまとめる。URL、確認日、必要なら last updated を書く。

## Next.js implementation guidance for fill-in work

- App Router の知識を書くときは、Server Component default、Client Component の条件、serializable props、`'use client'` 境界、`instrumentation.ts` と `instrumentation-client.ts` の違いを確認する。
- Measurement の知識を書くときは、`useReportWebVitals` の Client Component requirement、callback identity、metric payload、`sendBeacon` fallback、route/template segmentation を入れる。
- Testing の知識を書くときは、Playwright の user-visible locators、web-first assertions、test isolation、production build、trace、screenshot determinism を入れる。
- Accessibility の知識を書くときは、axe と manual testing の境界を明記する。keyboard、focus、name/role/value、zoom、reflow、target size、status messages は audit step にする。
- Tailwind の知識を書くときは、breakpoint の暗記より、responsive constraints、long content、`min-w-0`、overflow、dark/forced colors/reduced motion のレビュー観点を書く。
- Radix/shadcn の知識を書くときは、primitive が提供する focus/ARIA と、実装者が提供すべき label、description、composition semantics、`asChild` の責務を分ける。
- Analytics の知識を書くときは、event taxonomy、typed properties、PII 禁止、consent、SPA route transition、experiment variant、dashboard compatibility を実装前 contract にする。
- Experiment の知識を書くときは、hypothesis、primary metric、guardrail metrics、sample size、stop rule、rollback、novelty effects、interference、multiple metrics を書く。統計的判断を UI 実装者の勘で代替しない。

## Audit / review procedure for a filled knowledge file

1. Placeholder や「重要」「適切に」だけの generic advice が残っていないか探す。
2. 各 section が implementation agent の action に変換されているか見る。読むだけで code review question や test command が増える内容にする。
3. Next.js 固有の記述が current docs と一致するか確認する。旧 Pages Router 前提、古い `next/head`、deprecated API、古い Web Vitals metric を混ぜない。
4. 自動化できる検証と人間が見る検証を分けているか確認する。
5. Sources が直接 URL で、主張の近くに対応しているか確認する。
6. file scope を越えていないか確認する。重複する内容は参照に留め、対象 domain の判断基準だけを書く。
7. secret、token、個人環境、社内 URL、未許可の credential 例が入っていないか確認する。
8. 日本語の本文でも framework/API 名は English のまま維持する。例: Server Component、Playwright、Core Web Vitals、Radix、shadcn/ui。

## Common failure modes and anti-patterns

- 公式 docs を確認せず、古い Next.js や React の記憶で API guidance を書く。
- 「axe を入れる」「Lighthouse を回す」だけで、何を gate し、何を人間が見るかを書かない。
- Playwright の example を増やすだけで、locator 方針、test isolation、CI artifact、flaky handling がない。
- Core Web Vitals を平均値や Lighthouse score だけで説明し、p75、field/lab の違い、INP/TBT の違いを書かない。
- design QA を screenshot 承認だけにし、keyboard、zoom、responsive data overflow、copy comprehension を見ない。
- analytics を event name の羅列にし、taxonomy、property type、privacy、consent、dashboard owner を決めない。
- experiment を「A/B test すればよい」と書き、sample size、guardrail、stop rule、rollback、human research の必要性を消す。
- sources が blog だけ、または URL なしの権威付けになっている。
- unresolved product question を TODO なしで断定する。

## Gaps that require human or product research before implementation

次の項目は、implementation agent が推測で埋めてはいけない。見つけたら `Open questions` として残し、必要な owner と method を書く。

- Target user と task priority: 誰のどの task を最適化するか不明。必要 method: stakeholder alignment、analytics funnel review、user interview、support log review。
- Comprehension と copy: ユーザーが label、error、empty state、pricing、policy を理解できるか不明。必要 method: moderated usability test、content review、5-second test。
- Information architecture: navigation、filter、category、search relevance の判断が不明。必要 method: tree testing、card sorting、search log analysis。
- Accessibility needs: 対象ユーザーの assistive tech、language、motor/cognitive constraints が不明。必要 method: accessibility audit、disabled participant research、screen reader walkthrough。
- Success metric: conversion、completion、retention、time saved、error reduction、satisfaction のどれを優先するか不明。必要 owner: product/data。
- Experiment feasibility: traffic、sample size、randomization unit、guardrail metric、duration が不明。必要 owner: data scientist/experiment platform owner。
- Privacy/legal: analytics property、consent、retention、regional compliance、sensitive data の扱いが不明。必要 owner: legal/privacy。
- Brand/design direction: visual tone、density、motion、illustration、copy voice の基準が不明。必要 owner: design/brand。
- Operational readiness: rollout、monitoring、support FAQ、feature flag、rollback owner が不明。必要 owner: engineering/product。

## Checklist

- [ ] Current date と unstable fact の確認日を書いた。
- [ ] 公式 docs または標準資料を優先し、Sources に direct URL を置いた。
- [ ] 調査結果を decision rules、Next.js implications、audit steps、failure modes に変換した。
- [ ] Playwright、accessibility、visual regression、Web Vitals、analytics、experiment のうち対象 scope に必要な検証を具体化した。
- [ ] 自動検証と human/product research の境界を明記した。
- [ ] 古い API、deprecated guidance、Pages Router 前提を混ぜていない。
- [ ] 日本語で書き、framework/API 名は English のままにした。
- [ ] secret、token、credential、個人情報、社内固有 URL を入れていない。
- [ ] Open questions は owner、必要 method、実装への影響を持つ。

## Sources

- Next.js documentation, official App Router docs observed 2026-06-13: https://nextjs.org/docs
- Next.js `useReportWebVitals`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/functions/use-report-web-vitals
- Next.js `instrumentation-client.js`, last updated 2026-03-31: https://nextjs.org/docs/app/api-reference/file-conventions/instrumentation-client
- Playwright best practices: https://playwright.dev/docs/best-practices
- Playwright accessibility testing: https://playwright.dev/docs/accessibility-testing
- Playwright visual comparisons: https://playwright.dev/docs/test-snapshots
- W3C WCAG 2.2 Recommendation, 2024-12-12: https://www.w3.org/TR/WCAG22/
- W3C WAI selecting accessibility evaluation tools: https://www.w3.org/WAI/test-evaluate/tools/selecting/
- web.dev Web Vitals, last updated 2024-10-31: https://web.dev/articles/vitals
- Radix Primitives accessibility: https://www.radix-ui.com/primitives/docs/overview/accessibility
- Tailwind CSS responsive design, v4.3 docs observed 2026-06-13: https://tailwindcss.com/docs/responsive-design
- GOV.UK Service Manual, user research: https://www.gov.uk/service-manual/user-research
- GOV.UK Service Manual, measuring success: https://www.gov.uk/service-manual/measuring-success
- Nielsen Norman Group, choosing UX research methods: https://www.nngroup.com/articles/which-ux-research-methods/

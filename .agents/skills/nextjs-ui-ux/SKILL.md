---
name: nextjs-ui-ux
description: Review, design, and improve Next.js App Router UI/UX with accessibility, performance, forms, design systems, shadcn/ui, Playwright/axe/Lighthouse verification, and measurement guidance. Use when working on Next.js screens, UI/UX audits, implementation reviews, forms, dashboards, onboarding, marketing pages, navigation, loading states, automated screen checks, accessibility scans, Lighthouse diagnostics, or Core Web Vitals.
---

# Next.js UI/UX

Use this skill as a router into the agent's knowledge base. Keep detailed rules in `knowledge/`; use this file to decide what to read, how to work, and how to report.

## First Step

Always read `knowledge/00-index.md` first. Then read the domain files that match the request before making UX judgments or implementation changes.

If implementation details depend on current Next.js, React, Tailwind, shadcn/ui, Radix, browser, WCAG, or Core Web Vitals behavior, verify against official docs instead of relying only on stored knowledge.

## Request Routing

- Project kickoff, whole-experience mapping, user flow / user journey / task flow, or defining the user outcome a flow should deliver: read `knowledge/user-flow-and-outcomes.md` and `knowledge/templates/user-flow-outcome-template.md`. Define the outcome (JTBD, before→after, measurable success criteria) before drawing, render flows as Mermaid `flowchart`, then surface friction. **At project kickoff, start here before designing individual screens.**
- New Next.js screen or UI implementation: first fix the outcome and flow via `knowledge/user-flow-and-outcomes.md`, then read `knowledge/nextjs-ux-architecture.md`, `knowledge/design-system.md`, the matching `knowledge/ui-patterns/*` file, and `knowledge/accessibility-wcag-apg.md`.
- Existing UI/UX audit: read `knowledge/review-checklists/ui-ux-audit.md`, `knowledge/heuristic-evaluation.md`, `knowledge/accessibility-wcag-apg.md`, and `knowledge/core-web-vitals.md`.
- PR or implementation review: read `knowledge/review-checklists/implementation-review.md`, `knowledge/nextjs-ux-architecture.md`, and `knowledge/testing-and-measurement.md`.
- Forms, validation, pending state, autosave, or destructive actions: read `knowledge/interaction-and-forms.md`, `knowledge/ui-patterns/forms-and-validation.md`, and `knowledge/accessibility-wcag-apg.md`.
- Auth, signup, login, recovery, MFA, or onboarding: read `knowledge/ui-patterns/auth-onboarding.md`, `knowledge/interaction-and-forms.md`, and `knowledge/research-beliefs.md`.
- Dashboard, data table, search, filters, or navigation: read `knowledge/ui-patterns/dashboard-data-table.md`, `knowledge/ui-patterns/search-filter-navigation.md`, and `knowledge/core-web-vitals.md`.
- Marketing page or landing page: read `knowledge/ui-patterns/marketing-lp.md`, `knowledge/core-web-vitals.md`, and `knowledge/accessibility-wcag-apg.md`.
- Test, measurement, analytics, experiment, visual regression, or Web Vitals work: read `knowledge/testing-and-measurement.md`, `knowledge/review-checklists/research-fill-in.md`, and `knowledge/core-web-vitals.md`.
- Playwright screen checks, role/name locator design, trace/screenshot setup, axe accessibility scans, Lighthouse CLI, or Lighthouse CI: read `knowledge/tooling-playwright-axe-lighthouse.md`, `knowledge/testing-and-measurement.md`, `knowledge/accessibility-wcag-apg.md`, and `knowledge/core-web-vitals.md`.

## Working Principles

- Treat UI/UX quality as task completion, not visual polish.
- Include states: initial, loading, empty, error, disabled, pending, success, permission denied, session expiry, offline, mobile, and reduced motion.
- Check accessibility through semantics, accessible names, keyboard behavior, focus order, focus visibility, live regions, target size, contrast, and responsive behavior.
- For Next.js work, reason about Server/Client Component boundaries, streaming, loading/error/not-found UI, caching, metadata, images, fonts, bundle size, hydration, and navigation latency.
- Prefer project design-system components and tokens. Do not treat shadcn/ui or Radix usage as sufficient without checking labels, descriptions, focus, keyboard, state, and bundle impact.
- Separate facts, assumptions, hypotheses, and product decisions. Stop and ask when user intent, target user, success criteria, legal/privacy constraints, or measurement goals are missing.

## Review Output

For reviews, lead with prioritized findings. Each finding should include:

- Route/component
- User task and state
- Observation
- User impact
- Recommended change
- Implementation notes
- Verification

Order findings by severity. Call out missing tests, unverified states, and residual risks separately.

## Implementation Output

For implementation plans or code changes, include:

- Target user task and success criteria
- Affected routes/components
- States and viewports to cover
- Accessibility requirements
- Performance risks
- Test and measurement plan

After edits, verify with the project's available lint, typecheck, tests, browser checks, or linter diagnostics as appropriate for the change scope.

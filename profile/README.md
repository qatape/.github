# QATape

[![QATape Release Verified](https://qatape.com/api/badge.svg?host=qatape.com&mode=verified)](https://qatape.com)

**Recorded pre-launch QA, security proof, and free developer release checks for web apps, Shopify stores, and mobile apps.**

Ship without guesswork. QATape pairs automated pre-launch security gates with human-verified desktop (`1440px`), mobile (`390px`), and iOS Simulator recorded walkthroughs — complete with synchronized console logs, network traces, and copy-paste fix prompts.

## Open-Source & CI Tools

| Project | Purpose | Quick Use |
| :--- | :--- | :--- |
| [**`qatape/pre-launch-check`**](https://github.com/qatape/pre-launch-check) | Zero-dependency GitHub Action & CLI scanning staging/production URLs for leaked API keys, missing CSP/HSTS headers, Supabase exposure, localhost leaks, mobile viewport, and SEO metadata | `uses: qatape/pre-launch-check@v1` |
| [**`qatape/qatape-mcp`**](https://github.com/qatape/qatape-mcp) | Zero-dependency MCP server for Cursor & Claude Code: live URL security scan, offline Supabase RLS SQL auditor, App Store rejection risk checker, and dynamic release badges | `npx -y github:qatape/qatape-mcp` |

## Free Zero-Login Browser Tools

- **[Pre-Launch Security & SEO Scanner](https://qatape.com/tools/pre-launch-scanner)** — Instant 8-point live URL audit + shareable badge
- **[Supabase RLS Policy Auditor](https://qatape.com/tools/supabase-rls-auditor)** — Paste SQL schema to catch `USING (true)` and missing Row-Level Security policies
- **[Stripe Webhook Tester](https://qatape.com/tools/stripe-webhook-tester)** — Validate idempotency, signature verification, and subscription lifecycle edge cases
- **[App Store Rejection Checker](https://qatape.com/tools/app-store-rejection-checker)** — Audit against Apple Guidelines 2.1, 4.2, and 5.1.1 before submission
- **[Pre-Launch QA Checklists](https://qatape.com/checklists)** — Stack-specific launch checklists for Next.js + Stripe, Lovable/Bolt + Supabase, Expo iOS, Flutter, and Shopify Hydrogen

## Links

- Website: [qatape.com](https://qatape.com)
- Sample Release Proof Tape: [qatape.com/sample-report](https://qatape.com/sample-report)
- Real Recorded Bug Teardowns: [qatape.com/teardowns](https://qatape.com/teardowns)
- Support: [support@qatape.com](mailto:support@qatape.com)

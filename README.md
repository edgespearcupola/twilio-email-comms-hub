# Omnichannel Customer Messaging with Twilio SMS, Transactional Email & Telegram

Omnichannel Customer Messaging with Twilio SMS, Transactional Email & Telegram — production Agent Skills (twilio, email, telegram, telegram-kit, webhooks) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `edgespearcupola/twilio-email-comms-hub`
- **Skills**: 10 domain-native Agent Skills
- **Stacks**: Markdown / Diataxis Architecture, Frontmatter Contracts & Docs-as-Code Gates (1), Node.js 22 LTS / node:http, AsyncLocalStorage, Timeout Tuning & SIGTERM Drain (1), Python / Telegram Bot API Webhooks, X-Telegram-Bot-Api-Secret-Token & Idempotent Update Dispatch (1), Python / Twilio REST & TwiML, X-Twilio-Signature HMAC-SHA1 & E.164 Opt-Out Compliance (1), Rust / Solana Program SDK, PDA Derivation, Compute Budgets & SPL Token-2022 (1), TypeScript / Raw-Body HMAC-SHA256 Signatures, Replay Windows & Idempotent Deduplication (1), TypeScript / Stripe SDK, Webhook HMAC Verification & Idempotent Ledger Sync (1), TypeScript / Telegram Webhook Verification, Mini App WebAppData HMAC & Update Dedup (1), TypeScript / Transactional Email, SPF/DKIM/DMARC Alignment & Bounce Suppression (1), TypeScript / unified, remark-gfm, rehype-sanitize & Deterministic AST Compilation (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add edgespearcupola/twilio-email-comms-hub
```

List available skills or install specific skills selectively:

```bash
npx skills add edgespearcupola/twilio-email-comms-hub --list
npx skills add edgespearcupola/twilio-email-comms-hub --skill twilio
npx skills add edgespearcupola/twilio-email-comms-hub --skill twilio --skill email
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`twilio`](./skills/twilio/SKILL.md) | Twilio | Customer Messaging And Comms | Python / Twilio REST & TwiML, X-Twilio-Signature HMAC-SHA1 & E.164 Opt-Out Compliance | [`check-twilio.mjs`](./skills/twilio/scripts/check-twilio.mjs) | `npx skills add edgespearcupola/twilio-email-comms-hub --skill twilio` |
| 2 | [`email`](./skills/email/SKILL.md) | Email | Customer Messaging And Comms | TypeScript / Transactional Email, SPF/DKIM/DMARC Alignment & Bounce Suppression | [`check-email.mjs`](./skills/email/scripts/check-email.mjs) | `npx skills add edgespearcupola/twilio-email-comms-hub --skill email` |
| 3 | [`telegram`](./skills/telegram/SKILL.md) | Telegram | Customer Messaging And Comms | Python / Telegram Bot API Webhooks, X-Telegram-Bot-Api-Secret-Token & Idempotent Update Dispatch | [`check-telegram.mjs`](./skills/telegram/scripts/check-telegram.mjs) | `npx skills add edgespearcupola/twilio-email-comms-hub --skill telegram` |
| 4 | [`telegram-kit`](./skills/telegram-kit/SKILL.md) | Telegram Kit | Messaging Bots & Mini Apps | TypeScript / Telegram Webhook Verification, Mini App WebAppData HMAC & Update Dedup | [`check-telegram-kit.mjs`](./skills/telegram-kit/scripts/check-telegram-kit.mjs) | `npx skills add edgespearcupola/twilio-email-comms-hub --skill telegram-kit` |
| 5 | [`webhooks`](./skills/webhooks/SKILL.md) | Webhooks | Event-Driven API Patterns | TypeScript / Raw-Body HMAC-SHA256 Signatures, Replay Windows & Idempotent Deduplication | [`check-webhooks.mjs`](./skills/webhooks/scripts/check-webhooks.mjs) | `npx skills add edgespearcupola/twilio-email-comms-hub --skill webhooks` |
| 6 | [`nodejs`](./skills/nodejs/SKILL.md) | Node.js | JavaScript & TypeScript Server Runtimes | Node.js 22 LTS / node:http, AsyncLocalStorage, Timeout Tuning & SIGTERM Drain | [`check-nodejs.mjs`](./skills/nodejs/scripts/check-nodejs.mjs) | `npx skills add edgespearcupola/twilio-email-comms-hub --skill nodejs` |
| 7 | [`markdown`](./skills/markdown/SKILL.md) | Markdown | Docs And Knowledge Workspaces | TypeScript / unified, remark-gfm, rehype-sanitize & Deterministic AST Compilation | [`check-markdown.mjs`](./skills/markdown/scripts/check-markdown.mjs) | `npx skills add edgespearcupola/twilio-email-comms-hub --skill markdown` |
| 8 | [`docs`](./skills/docs/SKILL.md) | Docs | Docs And Knowledge Workspaces | Markdown / Diataxis Architecture, Frontmatter Contracts & Docs-as-Code Gates | [`check-docs.mjs`](./skills/docs/scripts/check-docs.mjs) | `npx skills add edgespearcupola/twilio-email-comms-hub --skill docs` |
| 9 | [`stripe`](./skills/stripe/SKILL.md) | Stripe | Payments And Billing | TypeScript / Stripe SDK, Webhook HMAC Verification & Idempotent Ledger Sync | [`check-stripe.mjs`](./skills/stripe/scripts/check-stripe.mjs) | `npx skills add edgespearcupola/twilio-email-comms-hub --skill stripe` |
| 10 | [`solana`](./skills/solana/SKILL.md) | Solana | Web3 And Blockchain | Rust / Solana Program SDK, PDA Derivation, Compute Budgets & SPL Token-2022 | [`check-solana.mjs`](./skills/solana/scripts/check-solana.mjs) | `npx skills add edgespearcupola/twilio-email-comms-hub --skill solana` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`twilio`](./skills/twilio/SKILL.md) | Production Twilio messaging and voice engineering covering fail-closed X-Twilio-Signature HMAC-SHA1 validation, strict E.164 formatting, carrier STOP/HELP opt-out compliance, and XML-escaped TwiML responses. | [Architecture](./skills/twilio/references/architecture-rules.md) · [Checklist](./skills/twilio/references/verification-checklist.md) |
| [`email`](./skills/email/SKILL.md) | Production transactional email architecture enforcing strict SPF/DKIM/DMARC alignment, RFC 8058 one-click unsubscribe headers, hard-bounce suppression lists, and idempotent queue dispatch. | [Architecture](./skills/email/references/architecture-rules.md) · [Checklist](./skills/email/references/verification-checklist.md) |
| [`telegram`](./skills/telegram/SKILL.md) | Production Telegram Bot API architecture enforcing X-Telegram-Bot-Api-Secret-Token constant-time validation, monotonic update_id deduplication, safe HTML message chunking, and timely callback_query acknowledgements. | [Architecture](./skills/telegram/references/architecture-rules.md) · [Checklist](./skills/telegram/references/verification-checklist.md) |
| [`telegram-kit`](./skills/telegram-kit/SKILL.md) | Production Telegram Bot & Mini App kit enforcing constant-time `X-Telegram-Bot-Api-Secret-Token` validation, `WebAppData` HMAC-SHA256 `initData` authentication, `auth_date` expiry, and `update_id` dedup. | [Architecture](./skills/telegram-kit/references/architecture-rules.md) · [Checklist](./skills/telegram-kit/references/verification-checklist.md) |
| [`webhooks`](./skills/webhooks/SKILL.md) | Production webhook ingestion and delivery engineering covering raw-body HMAC-SHA256 verification, constant-time dual-secret rotation, replay-timestamp windows, and atomic idempotent queueing. | [Architecture](./skills/webhooks/references/architecture-rules.md) · [Checklist](./skills/webhooks/references/verification-checklist.md) |
| [`nodejs`](./skills/nodejs/SKILL.md) | Production Node.js 22 LTS backend runtime engineering covering HTTP keep-alive and header timeout tuning, AsyncLocalStorage correlation IDs, bounded body streaming, and zero-drop SIGTERM draining. | [Architecture](./skills/nodejs/references/architecture-rules.md) · [Checklist](./skills/nodejs/references/verification-checklist.md) |
| [`markdown`](./skills/markdown/SKILL.md) | Production Markdown parsing and rendering architecture enforcing CommonMark/GFM AST compilation, strict HTML sanitization with protocol allowlists, deterministic heading anchors, and bounded input caps. | [Architecture](./skills/markdown/references/architecture-rules.md) · [Checklist](./skills/markdown/references/verification-checklist.md) |
| [`docs`](./skills/docs/SKILL.md) | Production technical documentation engineering built on Diataxis separation (tutorials, how-to guides, reference, explanation), machine-validated frontmatter ownership, runnable code verification, and CI link integrity. | [Architecture](./skills/docs/references/architecture-rules.md) · [Checklist](./skills/docs/references/verification-checklist.md) |
| [`stripe`](./skills/stripe/SKILL.md) | Production Stripe integration patterns enforcing raw-body webhook signature verification, transactional event-ID deduplication, integer minor-unit accounting, and server-authoritative entitlement reconciliation. | [Architecture](./skills/stripe/references/architecture-rules.md) · [Checklist](./skills/stripe/references/verification-checklist.md) |
| [`solana`](./skills/solana/SKILL.md) | Production native Solana program engineering covering strict account-owner/signer validation, canonical PDA bump derivation, checked u64 lamport arithmetic, SPL Token2022 CPIs, and compute-unit discipline. | [Architecture](./skills/solana/references/architecture-rules.md) · [Checklist](./skills/solana/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
twilio-email-comms-hub/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── twilio/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-twilio.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/twilio/scripts/check-twilio.mjs
node skills/twilio/scripts/check-twilio.mjs --json --cwd .
node skills/twilio/scripts/check-twilio.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Edge Spear Cupola. See [LICENSE](./LICENSE).

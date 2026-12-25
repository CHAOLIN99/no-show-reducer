# AGENTS.md: no-show-reducer

Agent instructions (`CLAUDE.md` is a symlink to this file). Budget: 80 lines, checked in CI by `scripts/check-agent-docs.sh`. Only what the code does not tell you. Scope, data model, milestones and definition of done: [PLAN.md](PLAN.md). Read it before starting a feature; a changed decision updates `PLAN.md` in the same change.

**Optimize for: every customer gets the right text at the right time, exactly once, and never after they say STOP.**

## What is here

Web app that texts customers of small appointment businesses before their appointment, takes "1 = confirm, 2 = cancel" replies, and offers freed slots to a waitlist. Next.js (App Router) + TypeScript strict, Supabase (Postgres, Auth, RLS), Drizzle, Twilio SMS, Supabase Cron every 5 minutes, Resend for email, Stripe billing.

**Status:** planning; not scaffolded yet (Weekend 0 in `PLAN.md`). When it is, replace the planned commands with the real scripts and remove this line.

## Commands (planned)

```bash
pnpm install                 # pnpm, not npm or yarn
pnpm verify                  # typecheck + lint + format + Vitest + knip + jscpd + agent-docs budget. Before every commit.
pnpm dev                     # Next.js dev server
pnpm test:e2e                # Playwright with Twilio test credentials (no real texts)
pnpm db:migrate              # Drizzle migrations, including RLS policies
sh scripts/deep-clean-due.sh # merged PRs since the last deep clean
```

Layout: `app/` (`(marketing)`, `(app)`, `api/jobs/reminders`, `api/webhooks/{twilio,stripe}`), `src/db`, `src/messaging`, `src/reminders`, `src/waitlist`, `e2e/`.

## Domain rules

1. **One Twilio module.** Only `src/messaging/` calls Twilio. Everything else calls `sendSms()`.
2. **Never text twice.** Claim the `reminderSends` row as `pending` first; `UNIQUE (appointmentId, stepIndex)` is the guarantee, never drop or bypass it. Retries update that row. Inbound messages are unique by `MessageSid`.
3. **Opt-out is final.** `sendSms()` refuses any customer with `smsOptedOutAt` set or no `smsConsentAt`. Only a START reply clears it.
4. **Quiet hours** (default 9 p.m.–8 a.m., business time zone) are enforced inside `sendSms()`, not by callers.
5. **Times are exact moments.** `startsAt` is `timestamptz`; display in the business's time zone. Never build times from strings without a zone.
6. **First YES wins.** `acceptOffer()` decides inside one transaction with a row lock; never check-then-update outside it.
7. **Data isolation.** Every table has a `businessId` and RLS with `WITH CHECK`. Drizzle skips RLS, so user requests run in a transaction that sets `ROLE authenticated` and the JWT claims first; the privileged connection is only for the job route and webhooks.
8. Money: integer minor units, never floats.

## Gotchas

- Verify the `X-Twilio-Signature` header on every Twilio webhook, using the exact public URL Twilio called (proxies change it).
- Twilio handles STOP/START/HELP itself; mirror them into the database, don't reply to them.
- A reply goes to the customer's **next upcoming** appointment at that business; a customer with two businesses on one number must not cross over.
- Daylight-saving changes: "24 hours before" is computed on exact moments, so test a reminder across a DST switch.
- US texting needs A2P 10DLC or toll-free verification; unregistered traffic is blocked by carriers. Don't test with real numbers before it's approved.
- The job route must reject requests without the `CRON_SECRET` bearer token, and must not be cached (`dynamic = 'force-dynamic'`).
- Vercel's Hobby plan is non-commercial; paying customers need Pro. Supabase's built-in mailer is rate-limited, so sign-in emails go through Resend.

## Model routing

- **Sonnet at least:** `src/messaging/`, `src/reminders/`, `src/waitlist/`, webhooks, RLS policies, time-zone code. A bug there texts the wrong person, twice, or at 3 a.m.
- **Opus:** data model changes, a domain rule above, the shared engine's API, the compliance review before launch.
- **Haiku:** marketing pages, the calculator, CRUD screens that follow an existing pattern, message wording, docs.

## How to work

- Least code that does the task: no unrequested features, no abstractions for one-time code, no handling for cases that can't happen. Search for an existing helper first; match the surrounding style.
- Comments explain why; no history narration ("now", "fixed", "Step 1"). Delete dead code and docs that no longer match.
- Never weaken or delete a test, lint rule or check to make it pass; never `--no-verify`.
- Context: `.claude/settings.json` makes Claude Code compact at 40%. Finish or hand off the current step before then.
- `pnpm verify` includes dead-code and duplication checkers (knip + jscpd), so slop is caught by a machine, not by reading.
- One change per PR, with the template: verification receipts, what was NOT checked, AI assistance.

## Deep clean (every 3 merged PRs)

`.github/workflows/deep-clean.yml` opens a `deep-clean` issue after every 3rd merged PR; follow [docs/deep-clean.md](docs/deep-clean.md).

## Stop and ask first

- Data model, reminder timing defaults, quiet hours, the waitlist rules or the idempotency design.
- New dependencies or services, new countries, or storing more customer data.
- Texting a real phone number, live Twilio or Stripe keys, number purchases, registration fees or any other paid step.
- Features marked "Later" in `PLAN.md`.

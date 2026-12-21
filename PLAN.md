# No-show Reducer — Build Plan

*Project #3 in a portfolio series, after [subscription-tracker](https://github.com/CHAOLIN99/subscription-tracker) (#1) and [invoice-followup](https://github.com/CHAOLIN99/invoice-followup) (#2). Plan written 2026-12-21. Product name: TBD (see §12).*

## 1. Goal

A web app for **small appointment businesses** (salons, tutors, therapists, trainers, small clinics) that texts customers before their appointment, lets them confirm or cancel by replying **1** or **2**, and offers a freed-up slot to a waitlist.

**Why this one:** 92% of businesses report revenue lost to no-shows ([SimplyBook.me survey](https://simplybook.me/blog/cost-of-no-shows)), and research in healthcare found text reminders measurably improve attendance. A text costs a few cents; one saved appointment pays for a month.

**Success for the MVP:** the owner adds appointments in seconds, customers get a text 24 hours and 2 hours before, replies update the schedule automatically, and a cancelled slot is offered to the waitlist within minutes.

**Portfolio goal:** event-driven, two-way messaging with webhooks, a frequent scheduler, exact time-zone handling, a race-free waitlist, and a real local business using it.

---

## 2. Key decisions

| Decision | Choice | Why |
|---|---|---|
| Framework | **Next.js (App Router) + TypeScript strict** | Same as #2: dashboard, webhooks and job route in one app. |
| Database + login | **Supabase** (Postgres + Auth + Row Level Security) + Drizzle | Same as #2, including running user requests as `ROLE authenticated` so RLS applies, and Resend as Supabase's sign-in mailer. |
| SMS | **Twilio Programmable Messaging** | Two-way SMS, signed webhooks, built-in STOP/HELP handling. |
| Scheduler | **Supabase Cron**, every 5 minutes, calling a protected API route | "2 hours before" needs a job that runs often. Vercel's free plan only runs cron jobs once a day. |
| Email fallback | Resend | For customers without a mobile number, and alerts to the owner. |
| Billing | Stripe Checkout + Customer Portal | Same as #2. |
| Hosting | Vercel + Supabase | Free tiers cover development. Vercel's Hobby plan is non-commercial, so paying customers need Vercel Pro (about $20/month) or another host. |
| Tests | Vitest, Playwright, plus Twilio test credentials | Twilio's test credentials and magic numbers let tests "send" without real texts. |

**Not in the MVP:** Google/Outlook calendar sync, online booking (that's project #12), deposits or no-show fees, WhatsApp, multiple staff per business.

---

## 3. Reusing the reminder engine

#1's engine works with **dates**; #2 adds offsets in **days**. Appointments need offsets in **minutes** from an exact moment (24 h = 1440, 2 h = 120).

**Plan:** add `dueAtSteps(startsAt: Instant, offsetsMinutes: number[], now: Instant, alreadySent: number[])` to the published engine, with the same rules as the date version: skip steps already in the past at creation, send only the latest due step.

> ⚠️ Changing the engine's API needs the owner's OK (§12).

---

## 4. Data model (Postgres)

```ts
businesses   { id, ownerUserId, name, timezone, smsSenderId, replyPhone?, plan, stripeCustomerId? }
customers    { id, businessId, name, phoneE164?, email?, smsConsentAt?, smsOptedOutAt? }
appointments { id, businessId, customerId, startsAt: timestamptz, durationMinutes, service?,
               status: 'booked' | 'confirmed' | 'cancelled' | 'completed' | 'no_show', createdAt }
reminderSends{ id, businessId, appointmentId, stepIndex, channel: 'sms' | 'email',
               status: 'pending' | 'sent' | 'delivered' | 'failed', claimedAt, attempts, sentAt?, providerMessageId? }
               UNIQUE (appointmentId, stepIndex)
inboundMessages { id, businessId, twilioMessageSid UNIQUE, fromPhone, body, receivedAt, matchedAppointmentId?, action? }
waitlistEntries { id, businessId, customerId, earliest, latest, service?, active }
slotOffers   { id, businessId, appointmentId, waitlistEntryId, sentAt, expiresAt, status: 'open' | 'accepted' | 'expired' | 'lost' }
events       { id, businessId, appointmentId, type, at, detail }
```

**Rules:**
- Appointment times are **exact moments** (`timestamptz`), shown in the business's time zone. This is different from #1 and #2, which use date-only values.
- Phone numbers are stored in E.164 format (`+15551234567`).
- A customer with `smsOptedOutAt` set is never texted again until they reply START.
- Every table has a `businessId`; RLS (with `WITH CHECK`) limits each owner to their own business. Drizzle skips RLS unless the request's transaction sets `ROLE authenticated` and the JWT claims first; only the job route and webhooks use the privileged connection.

---

## 5. Message flows

**Reminders** (job every 5 minutes):
1. Find booked or confirmed appointments with a reminder step now due (engine `dueAtSteps`).
2. Claim the `reminderSends` row as `pending` first (the unique constraint blocks a second claim), then send through Twilio with a status callback and mark it `sent`. A row still `pending` 15 minutes after `claimedAt`, or `failed`, is retried by updating the same row, up to 3 attempts. Steps already in the past when an appointment is booked are skipped.
3. Text: "Hi Sam, reminder: haircut with Lee's Studio tomorrow at 3:00 PM. Reply 1 to confirm, 2 to cancel."
4. Don't text between 9 p.m. and 8 a.m. in the business's time zone; move the step to the next allowed time.

**Replies** (Twilio inbound webhook):
1. Verify the Twilio signature. Store the message by its `MessageSid` (unique), so a webhook Twilio delivers twice is handled once.
2. Match the sender to the customer's **next upcoming** appointment at that business.
3. `1` → confirmed. `2` → cancelled, owner alerted, waitlist started. Anything else → forwarded to the owner, no automatic reply loop.
4. STOP, START and HELP are handled by Twilio; the app mirrors opt-outs into `smsOptedOutAt`.

**Waitlist** (when a slot frees up):
1. Pick matching active waitlist entries in order of sign-up.
2. Text the first 3 at once: "A 3:00 PM slot opened tomorrow. Reply YES to take it."
3. **First YES wins**, decided inside a database transaction with a row lock, so two people can never get the same slot. Others get "Sorry, it's been taken."
4. Offers expire after 30 minutes; then the next 3 are tried.

---

## 6. Compliance (required, not optional)

- **US A2P 10DLC registration:** texting from a normal US number needs brand and campaign registration with carriers. It takes days to weeks and has small fees. A toll-free number with toll-free verification is the alternative. **Start this in weekend 0**, because it is the slowest step.
- **Consent:** businesses must confirm each customer agreed to texts (`smsConsentAt`). The first text says who it's from and how to opt out ("Reply STOP to opt out").
- Honour STOP immediately and permanently, and keep message content to appointment details only.
- The plan targets US and Canada first. Other countries have different sender rules.

---

## 7. Screens

1. **Today / week view:** appointments with a status badge (booked, confirmed, cancelled), a no-show rate for the last 30 days.
2. **Add appointment:** customer (pick or add, with a consent checkbox), service, start time, duration. Plus **CSV import** for an existing schedule.
3. **Appointment detail:** a timeline of every text sent and received.
4. **Waitlist:** add a customer with a time window; see open offers.
5. **Settings:** business name, time zone, reminder timing (default 24 h + 2 h), quiet hours, message wording with preview, billing.
6. **Public:** landing page with a no-show cost calculator, pricing, privacy policy, SMS terms.

---

## 8. Project structure and rules

```
no-show-reducer/
├── app/ (marketing), (app), api/jobs/reminders, api/webhooks/{twilio,stripe}
├── src/db/            schema, migrations, RLS
├── src/messaging/     sendSms(), parseReply(): the only Twilio code
├── src/reminders/     runReminderJob()
├── src/waitlist/      offerSlot(), acceptOffer() (transactional)
└── e2e/
```

**Rules for AGENTS.md:** one module talks to Twilio; the unique constraint prevents double texts; opted-out numbers are never texted; quiet hours are enforced in one place; "first YES wins" is decided in a transaction.

---

## 9. Milestones

### Weekend 0: setup (≈4 h)
- [ ] Next.js + Supabase + Drizzle + Vercel; agent setup (AGENTS.md, `pnpm verify` with knip and jscpd)
- [ ] Twilio account; **start A2P 10DLC or toll-free verification now**
- [ ] Engine `dueAtSteps()` (after §12 decision 1)

### Weekend 1: schedule (≈12 h)
- [ ] Sign-in, business setup, customers with consent, appointments, CSV import, RLS + cross-business test
- [ ] Week view and appointment detail

### Weekend 2: texts (≈12 h)
- [ ] Supabase Cron → `runReminderJob()`, idempotent sends, quiet hours
- [ ] Inbound webhook, reply parsing, STOP mirroring, owner alerts
- [ ] Playwright with Twilio test credentials: book → reminder → reply 2 → cancelled

### Weekend 3: waitlist + launch (≈12 h)
- [ ] Waitlist, offers, first-YES-wins transaction, expiry
- [ ] Stripe billing ($19/month), landing page with calculator, privacy and SMS terms
- [ ] Pilot with 1–2 real local businesses; README case study with their no-show rate before and after

### Later
Calendar sync, online booking page, deposits, WhatsApp, multiple staff, international numbers.

---

## 10. MVP is done when

- [ ] Reminders arrive at 24 h and 2 h before, **exactly once**, in the right time zone, never in quiet hours
- [ ] Replies 1 and 2 update the appointment within a minute; STOP stops all texts
- [ ] A cancelled slot goes to the waitlist and only one person can take it (tested with simultaneous replies)
- [ ] One business can never see another's data (tested)
- [ ] Texting registration approved; at least one real business piloting it

---

## 11. Portfolio payoff

- **Résumé line:** "Built a two-way SMS reminder service for appointment businesses (Next.js, Postgres, Twilio) with idempotent scheduled sends, webhook-driven confirmations and a race-free waitlist; cut a pilot business's no-show rate from X% to Y%." (Fill in real numbers only.)
- **Interview stories:** exactly-once sends, time zones and daylight-saving changes, the "first YES wins" race, carrier registration and consent, matching a reply to the right appointment.

---

## 12. Open questions

1. OK to add `dueAtSteps()` (minute offsets) to the shared engine?
2. 10DLC (local number, cheaper per text, slower approval) or toll-free (simpler, slightly more per text)?
3. Pricing: $19/month with a monthly text allowance, or pass text costs through?
4. Product name and domain.

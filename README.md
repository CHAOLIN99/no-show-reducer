# No-show Reducer

Text reminders for small appointment businesses (salons, tutors, therapists, trainers). Customers reply **1** to confirm or **2** to cancel, and a cancelled slot is offered to your waitlist automatically.

> **Status:** planning. See [PLAN.md](PLAN.md) for scope, design and milestones.

## Why

Every empty chair is lost money. In one vendor survey, **92%** of businesses said no-shows cost them revenue, and research in healthcare found text reminders measurably improve attendance. A text costs a few cents; one saved appointment pays for a month.

## What it will do (MVP)

- Add appointments by hand or import a CSV
- Text customers 24 hours and 2 hours before, never during quiet hours
- Replies update the schedule: **1** confirms, **2** cancels and alerts you
- A freed slot is texted to your waitlist; the first person to reply YES gets it
- STOP is honoured immediately and permanently

## Tech

Next.js + TypeScript · Supabase (Postgres, Auth, Row Level Security, Cron) · Drizzle · Twilio · Resend · Stripe · Vitest · Playwright

Reuses the reminder engine from [subscription-tracker](https://github.com/CHAOLIN99/subscription-tracker).

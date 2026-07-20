# Technical Design Document — Outreach App

## 1. Summary
A single-user web app that replaces the n8n-based lead outreach workflow
entirely. It handles CSV lead upload, AI-drafted outreach emails, a
human approval step, sending via Gmail, and a status dashboard — all
inside one Next.js codebase.

## 2. Why a custom app instead of n8n
- This is a daily-use tool for real client outreach, not a prototype.
  Reliability and the ability to debug quickly matter more than
  speed of first version.
- The stack (Next.js, React, Supabase) is already familiar, so
  building here means fewer surprises than learning n8n's node
  model, expression syntax, and credential handling at the same time.
- One codebase beats two systems kept in sync (an n8n workflow +
  a separate dashboard).
- A real app is a reusable, portfolio-worthy artifact; an n8n
  workflow is disposable by comparison.

## 3. Architecture

| Concern | Implementation |
|---|---|
| Data store | Supabase Postgres (free tier) — `leads` table |
| Scheduling | Vercel Cron → `GET /api/cron/daily-draft` (daily) |
| AI drafting | Gemini API called directly via `fetch` (`src/lib/gemini.ts`) |
| Sending | Gmail API via `googleapis`, OAuth2 refresh token (`src/lib/gmail.ts`) |
| Approval | In-app inbox page — no external messaging tool |
| Auth | Basic-auth password gate via middleware (single user, no accounts) |

## 4. Data model
See `supabase/schema.sql`. One `leads` table with a `status` state
machine:

```
new → draft_pending → sent → replied
              ↘ rejected
```

`approved` exists as a status value for future use if a
"queue, don't send yet" step is ever needed; the current flow sends
immediately on approve.

## 5. Pages
- `/dashboard` — pipeline-by-stage counts, reply rate, leads due today
- `/inbox` — today's AI drafts; edit inline, Approve & Send or Reject
- `/leads` — full searchable table; CSV upload; manual status override

## 6. API routes
- `POST /api/leads/upload` — parses CSV, inserts rows as `new`
- `GET /api/leads/list?status=` — list leads, optional status filter
- `PATCH /api/leads/[id]` / `DELETE /api/leads/[id]` — manual edits
- `POST /api/drafts/generate` — drafts all `new` leads via Gemini,
  flips them to `draft_pending` (used by both the manual button and cron)
- `POST /api/drafts/[id]/approve` — sends via Gmail, marks `sent`
- `POST /api/drafts/[id]/reject` — marks `rejected`
- `GET /api/cron/daily-draft` — Vercel Cron entry point, auth'd with `CRON_SECRET`
- `GET /api/stats` — dashboard numbers

## 7. Environment variables
See `.env.example`. Supabase service-role key, Gemini API key, Google
OAuth client + refresh token, `CRON_SECRET`, `APP_PASSWORD`.

## 8. Out of scope for v1
- Reply detection (would need Gmail push notifications or polling —
  next iteration)
- Multi-user accounts
- Rich-text email composer (plain text only for now)

## 9. Deployment
Vercel, free tier. `vercel.json` defines the daily cron schedule.
Env vars set in Vercel project settings; `supabase/schema.sql` run
once against the Supabase project to create the table.

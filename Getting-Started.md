# Getting Started

This page is for running [guguluP/tripweave](https://github.com/guguluP/tripweave) on your machine. The live product is deployed on Vercel; see [[Deployment]].

## Requirements

- **Node.js 24.** The repo does not declare an `engines` field. Unit tests are TypeScript files run with `node --test`, which relies on Node’s native type stripping (Node 22 and later). Development and tests described here were checked against Node 24.
- npm (bundled with Node)
- `curl` and `tar`, used by `npm run materialize:stays` if photos need to be unpacked or downloaded
- A Razorpay **test** key pair if you want to complete checkout
- A Supabase project if you want bookings to survive a process restart (the live project is documented in `supabase/README.md`)

## First run

```bash
git clone https://github.com/guguluP/tripweave.git
cd tripweave
npm install
cp .env.example .env
# Edit .env. Do not commit it. Never prefix a secret with VITE_.
npm run dev
```

`npm run dev` listens on `0.0.0.0:8080` (set in `package.json` and `vite.config.ts`). `predev` and `prebuild` both run `npm run materialize:stays`, which leaves existing JPEGs alone when the photo catalog is already complete.

On a fresh clone, **604** stay JPEGs are already in git under `public/stays/`, so materialize is typically a no-op. The same photos are also stored as base64 tarballs in `data/vendored-stays-chunks/` in case a clone is missing files. Details: [[Stay Photos]].

## What works without every key

| You set | What you can do |
| --- | --- |
| Nothing beyond a copied `.env.example` | Browse the catalog, plan, matches, stay pages, and static photos |
| Razorpay test keys (`RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `VITE_RAZORPAY_KEY_ID`) | Open checkout against Razorpay’s test suite |
| Supabase URL plus a **legacy service-role JWT** (`SUPABASE_SERVICE_ROLE_KEY` or `SUPABASE_SECRET_KEY`, a value starting with `eyJ`) and the SQL files in `supabase/` applied | Bookings, holds, and refunds persist in Postgres |
| Google OAuth client plus `BETTER_AUTH_URL` and `BETTER_AUTH_SECRET` | Google sign-in. The production redirect is `https://tripweave-web.vercel.app/api/auth/callback/google` |
| SMTP (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`) or Amazon SES (`AWS_REGION` or `AWS_DEFAULT_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `SES_FROM`) | Booking mail, desk notify, password reset, and group join codes. SMTP is preferred; SES is used when SMTP is unset |

Without a usable Supabase service-role client, checkout **stops** and the room is not reserved. There is no in-process hold fallback.

Better Auth on Vercel stores users in the Supabase `ba_*` tables (`supabase/auth_identity.sql`), not in `DATABASE_URL`. Apply that SQL file before relying on password-reset links. A leftover pooler URL whose user is `postgres` is **skipped** by `scripts/migrate.mjs` on Vercel; it does not apply `supabase/*.sql`. Apply those files in the Supabase SQL editor.

## Environment variables

Set these on the server or in a local `.env`. This table lists **names only**. Do not put real values, tokens, or keys in this wiki, in the README, or in a commit.

`VITE_*` names are baked in at **build** time and are visible to the browser. Never put a secret on a `VITE_` name. After changing a variable on Vercel, redeploy: a saved variable is not visible to a deployment that is already running.

### Payments

| Variable | Role |
| --- | --- |
| `RAZORPAY_KEY_ID`, `VITE_RAZORPAY_KEY_ID` | Public Razorpay key id. Use a test key (`rzp_test_…`) unless you intend live charges. |
| `RAZORPAY_KEY_SECRET` | Server only. Signs orders. |
| `RAZORPAY_WEBHOOK_SECRET` | HMAC secret for `POST /api/verify-payment`. Required. The key secret is not accepted in its place. |
| `ALLOW_SANDBOX_PAY` | Set to `true` only for local sandbox card charges. Sandbox charges stay off when `VERCEL` is set or `NODE_ENV` is `production`, unless this is explicitly `true`. |
| `ALLOW_PAY_TEST` | Enables the `/pay-test` page, and only when `VERCEL` is not set. |

Razorpay test cards and UPI ids are documented by Razorpay, not in this repo.

### Auth and app URL

| Variable | Role |
| --- | --- |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google web client for Better Auth. |
| `BETTER_AUTH_URL` | Public origin Better Auth uses (production: `https://tripweave-web.vercel.app`). |
| `BETTER_AUTH_SECRET` | Signing secret for sessions. |

Email-and-password sign-in is compiled in (`src/lib/auth/email-password.ts`) and used alongside Google when that client is configured.

### Supabase

| Variable | Role |
| --- | --- |
| `SUPABASE_URL`, `VITE_SUPABASE_URL` | Project URL. |
| `SUPABASE_ANON_KEY` or `SUPABASE_PUBLISHABLE_KEY` | Public key. Also as `VITE_SUPABASE_ANON_KEY` or `VITE_SUPABASE_PUBLISHABLE_KEY`. |
| `SUPABASE_SERVICE_ROLE_KEY` or `SUPABASE_SECRET_KEY` | Legacy service-role JWT. Server only. The newer `sb_secret_` form is rejected by PostgREST. `getSupabaseAdmin` does not fall back to the anon key. |
| `SUPABASE_WRITE_GATE` | Optional. Must match `public.tw_apply` if you use that gate. |
| `DATABASE_URL` | Optional Postgres URL for `npm run db:migrate` and some tools. Not used by Better Auth on Vercel. The transaction pooler port is `:6543`. |

Public URL and anon key for the live project are also baked into `src/lib/supabase/project.ts` so the production site can talk to that project without extra Vercel setup. Rotating those keys still requires a new deploy.

### Mail and alerts

| Variable | Role |
| --- | --- |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | Preferred path for booking mail, desk notify, group join codes, and password reset. |
| `AWS_REGION` (or `AWS_DEFAULT_REGION`), `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `SES_FROM` | Amazon SES, used when SMTP is unset. `SES_FROM` must be a verified SES identity. |
| `OPS_ALERT_EMAIL` | Ops alerts (captured-but-unbooked payments, unconfirmed paid stays). Falls back to `SES_FROM`, then a hard-coded ops address in `src/lib/server/cron-auth.ts`. |

`.env.example` still mentions Resend variable names. Those names are **not** read by the application code; SMTP or SES is what the mailer uses.

### Group trips and WhatsApp

| Variable | Role |
| --- | --- |
| `TW_GROUP_OTP_CHANNEL` | How group join codes are sent. Default is `email`. Set to `whatsapp` to use the WhatsApp Cloud API path. |
| `TW_WHATSAPP_TOKEN`, `TW_WHATSAPP_PHONE_ID` | Meta Cloud API. Without both, `sendWhatsApp` returns false and the caller uses email (or, for desk notify, logs a stub). |
| `TW_GROUP_MAX_ROOMS` | Maximum rooms a group may lock. Default `8`. |
| `TW_GROUP_DESK_HOURS` | Hours the desk is given after the required amount is in. Default `24`. |

### Desk, cron, GST, maps, Wallet

| Variable | Role |
| --- | --- |
| `TW_DESK_TOKENS` | Per-property desk portal secrets, `packageId:secret,other-id:other-secret`. Preferred desk access. |
| `TW_DESK_SECRET` | Signs accept/decline links in desk email. Falls back to `BETTER_AUTH_SECRET` or `CRON_SECRET`. |
| `TW_DESK_CONFIRM_MINUTES` | Minutes after paid before ops auto-flag. Clamped 15–30, default 20. |
| `PARTNER_EMAILS` | Extra desk emails as `email:packageId`. The wildcard `email:*` is refused. Catalog desk contacts also live in code as `HOTEL_DESKS` (`src/lib/hotel-desk.ts`) — that is not an environment variable. |
| `CRON_SECRET` | Bearer token Vercel sends to `/api/cron/*`. **Required** on production (`VERCEL` or `NODE_ENV=production`). Locally, an unset secret is allowed so you can call the routes yourself. |
| `TW_LEGAL_NAME`, `TW_GSTIN`, `TW_SELLER_ADDRESS`, `TW_GST_RATE` | Seller lines on the GST tax invoice PDF. Leave `TW_GSTIN` empty until you have a real GSTIN — do not invent one. |
| `VITE_MAPPLS_KEY` | Publishable Mappls key for stay maps. It does not move hotel coordinates. |
| `APPLE_PASS_TYPE_ID`, `APPLE_TEAM_ID`, `APPLE_PASS_SIGNER_CERT_PEM`, `APPLE_PASS_SIGNER_KEY_PEM`, `APPLE_WWDR_CERT_PEM` | Optional Apple Wallet certificates. The HTML pass and calendar file work without them. |
| `DIGILOCKER_CLIENT_ID`, `DIGILOCKER_CLIENT_SECRET`, `DIGILOCKER_REDIRECT_URI` | Optional. Without live credentials, the DigiLocker control on the traveller page is a labelled sample and is not an identity. |

## Apply the live schema

If you point at Supabase, apply the SQL files in the dashboard SQL editor, in the order `supabase/README.md` describes. The important ones for a full product path are:

1. `supabase/schema.sql` — core tables and `tw_*` functions
2. `supabase/ops_durability.sql` — holds, reconcile jobs, refund intents
3. `supabase/partner_desk_ops.sql` — allotment, stop-sell, desk transitions
4. `supabase/foreign_guests.sql`, `saved_travellers.sql`, `guest_arrivals.sql`, `ask_turns.sql`
5. `supabase/auth_identity.sql` — Better Auth `ba_*` tables
6. `supabase/account_subject.sql` — `tw_claim_subject`
7. `supabase/group_trips.sql` then `supabase/group_otp_email.sql` — group pilgrimage trips and email-keyed join codes
8. Other files in `supabase/` (`stay_ops.sql`, `funnel_events.sql`, `guest_plan.sql`, `occupancy.sql`, `account_profile.sql`, and the pending-refund helper) as needed

These files are **not** applied by `npm run db:migrate` on Vercel. That migrator only runs `migrations/*.sql` (the Neon / PGlite mirror) and skips a broken `DATABASE_URL`. See [[Data Model]] and [[Deployment]].

## Useful scripts

From `package.json`:

| Script | What it does |
| --- | --- |
| `npm run dev` | Vite dev server on port 8080, after materialize |
| `npm run build` | Materialize, production build, then `db:migrate` |
| `npm run preview` | Preview the production build (`vite preview`; preview port in `vite.config.ts` is 8081) |
| `npm run preview:restart` / `preview:stop` | Helpers in `scripts/preview.mjs` |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | `node --test` on the listed unit files — see [[Testing]] |
| `npm run lint` / `npm run format` | ESLint and Prettier |
| `npm run check:auth` | `VITE_AUTH_ENABLED` invariant check |
| `npm run materialize:stays` | Ensure `public/stays` JPEGs exist |
| `npm run db:migrate` | Apply pending `migrations/*.sql` to `DATABASE_URL` |

## Next

- [[Architecture]] for how the pieces fit
- [[Testing]] before you change behaviour
- [[Contributing]] for pull requests
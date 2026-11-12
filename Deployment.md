# Deployment

## Production

| | |
| --- | --- |
| Hosting | [Vercel](https://vercel.com) |
| Project name | `tripweave-web` |
| Live URL | [https://tripweave-web.vercel.app](https://tripweave-web.vercel.app) |
| Repository | [guguluP/tripweave](https://github.com/guguluP/tripweave), branch `main` |
| Supabase project | `csegihiepvxezuypsvop`, region `ap-south-1`, API `https://csegihiepvxezuypsvop.supabase.co` (from `supabase/README.md`) |

The public host is still `tripweave-web.vercel.app`. A custom domain needs a name you control, then Vercel plus the Google OAuth redirect URI.

`vite.config.ts` uses the Nitro **Vercel** preset unless `NITRO_PRESET` or `NETLIFY` says otherwise. `npm run build` is `materialize:stays`, `vite build`, then `db:migrate`. On Vercel, `scripts/migrate.mjs` **skips** a `DATABASE_URL` whose user is `postgres` (leftover pooler login) and does **not** apply `supabase/*.sql`. Apply those files in the Supabase SQL editor. See [[Getting Started]] and [[Data Model]].

After changing environment variables on Vercel, **redeploy**. A saved variable is not visible to a deployment that is already running. `VITE_*` values are baked in at build time.

Google OAuth redirect for production must be exactly:

```
https://tripweave-web.vercel.app/api/auth/callback/google
```

## Cron

`vercel.json` registers four crons. Vercel Cron runs on **UTC**. Production requires `CRON_SECRET`; the handler compares `Authorization: Bearer <CRON_SECRET>`.

| Path | UTC | Asia/Calcutta | Purpose |
| --- | --- | --- | --- |
| `/api/cron/refund-retry` | 02:00 | 07:30 | Pending refund intents |
| `/api/cron/group-sweep` | 04:30 | 10:00 | Group trip deadlines and refunds |
| `/api/cron/reconcile-unbooked` | 06:15 | 11:45 | Captured payments with no booking |
| `/api/cron/flag-unconfirmed` | 08:00 | 13:30 | Paid stays awaiting the desk |

The Razorpay webhook is **not** created by this repo. In the Razorpay dashboard, point `payment.captured` (and any group payment-link events you rely on) at `https://tripweave-web.vercel.app/api/verify-payment` with `RAZORPAY_WEBHOOK_SECRET`.

## Environment on Vercel

Set the names listed in [[Getting Started]]. In particular:

- Razorpay key id, key secret, and a dedicated webhook secret
- Google client, `BETTER_AUTH_URL`, `BETTER_AUTH_SECRET`
- Supabase URL, public key, and the **legacy service-role JWT**
- `CRON_SECRET`
- SMTP or SES for mail (group join codes default to email)
- Optional: Mappls, desk tokens, WhatsApp, GST, Apple Wallet, ops alert email, group caps

Never put a service-role key, webhook secret, or mailbox password on a `VITE_` name. Do not commit `.env`.

## Netlify (optional)

`netlify.toml` builds with `NITRO_PRESET=netlify` and publishes `dist/`. Off Netlify, the Vite config keeps the Vercel preset so the Vercel project is unchanged. A Vercel-preset build does not create `dist/`; do not point Netlify’s publish directory at a Vercel output.

## Operational checks

From `supabase/README.md` and the payment path:

1. Sign in on the live site and complete a test payment (test keys only, unless you intend a live charge).
2. The `bookings` table should show a row; `payment_events` should show `captured`.
3. Closing the tab after pay should still settle once the webhook is configured.
4. Desk confirm and decline, including a full refund on decline, should be tried against a test stay.
5. Group trips need `group_trips.sql` and `group_otp_email.sql` applied, and mail configured for join codes.

Speed Insights is mounted in the root layout so production collects Core Web Vitals. The content policy allows the Vercel vitals script and endpoint (`src/lib/csp.ts`).
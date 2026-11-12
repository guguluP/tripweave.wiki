# Architecture

TripWeave is one [TanStack Start](https://tanstack.com/start) application. Pages and server functions ship together. The browser never holds a service credential. Postgres is reached only from the server, through security-definer functions that accept the Supabase service role.

## Stack (as declared in the repo)

| Piece | Where it shows up |
| --- | --- |
| TanStack Start, TanStack Router, TanStack Query | `package.json` (`@tanstack/react-start` 1.169, Router 1.170), `src/routes/` |
| React 19, Vite 8, Nitro, Tailwind 4 | `package.json`, `vite.config.ts` |
| TypeScript 5.7, strict | `tsconfig.json` |
| Better Auth (~1.6.30) | `src/lib/auth/` — Google and email-and-password |
| Supabase Postgres (`@supabase/supabase-js`) | `src/lib/supabase/`, SQL in `supabase/` |
| PGlite | Local / preview fallback when `DATABASE_URL` is unset (`scripts/migrate.mjs`, `src/lib/db.ts`) |
| Razorpay | Orders, payment links for group shares, refunds, webhook at `/api/verify-payment` |
| SMTP, Amazon SES (`@aws-sdk/client-sesv2`) | `src/lib/mail/` — SMTP preferred, SES when SMTP is unset |
| WhatsApp Cloud API | `src/lib/server/notify/whatsapp.ts` — `https://graph.facebook.com/v21.0/{phoneId}/messages`, optional |
| Mappls | Stay and trip maps (`src/lib/mappls.ts`, `VITE_MAPPLS_KEY`) |
| Vercel Speed Insights | Mounted in `src/routes/__root.tsx` |
| zod, react-hook-form, Kysely | Validation, forms, Better Auth SQL |

Production deploys use the Vite Nitro **Vercel** preset. On Netlify, `NETLIFY=true` and `NITRO_PRESET=netlify` produce `dist/` and Netlify functions (`netlify.toml`). See [[Deployment]].

## Request path

```
Browser
  routes (plan, matches, stay, travellers, checkout,
          trips, voucher, account, group, desk, ask)
  public photos and cover video
        │
        ▼
TanStack Start server functions and /api/* routes
  session (Better Auth)
  computePayable  ·  Razorpay order and signature
  group engine (tw_group)  ·  desk ops  ·  mail
        │
        ├── service role ──► Supabase Postgres
        │                      tw_* functions (security definer)
        │                      bookings, travellers, profiles,
        │                      holds, refunds, group_* tables
        │
        └── if that client is missing or rejected
              checkout stops — the room is not reserved
```

A typical single-room booking:

1. **Plan** (`src/routes/plan.tsx`) stores a brief in the browser. “Coming from” searches a short arrival list, then `src/lib/world-cities.ts`, then any typed city. The first plan with no saved brief starts from the home city on the account page. Festival or deep-link dates in the URL (`checkIn`, `nights`) stay on the form; `nights` is a plain number. “Today” is the calendar day in India (`Asia/Kolkata`).
2. **Match** ranks all sixty-two stays (`src/lib/packages-data-a.ts`, `packages-data-b.ts`, `packages-data-c.ts`, assembled in `packages-data.ts` and `packages.ts`) and returns three. Trust Scores are computed in `src/lib/trust-score.ts`. A score below `WEAK_MATCH_BELOW` (4) is still returned, labelled weak.
3. **Stay** (`src/routes/trip.$id.tsx`) shows the property gallery, official room types, leftover keys, a travel quote, and reviewer notes. Photos come from `src/lib/stay-media.json` and `public/stays/`.
4. **Travellers** collects the party, phone, email, a masked identity (last four characters), and an emergency contact. Non-Indian nationality always requires a passport and date of birth (`src/lib/guest-policy.ts`).
5. **Checkout** creates a Razorpay order for an amount computed on the server (`computePayable` in `src/lib/server/payable.ts`). The amount is the room for those nights, including each selected add-on once. Guest count does not multiply it, and it cannot exceed the number of people the room sleeps (also capped at 12). Hotel airport cars add **₹0** to the TripWeave bill (`priceFromQuote` always returns `pickupInr: 0`). Before the window opens, a hold is reserved in Postgres. A sold-out room, or a missing or rejected service client, stops checkout. The public `POST /api/create-order` route is closed (HTTP 410); authenticated stay quotes create orders.
6. **Verify.** The browser returns the Razorpay signature. The server checks it, reads the payment from Razorpay, then writes the booking. A confirmation code is `TW-` plus ten characters from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (no `I`, `O`, `0`, or `1`). If the guest closes the tab first, settlement depends on Razorpay calling `POST /api/verify-payment`.
7. **After pay.** The guest gets a voucher, an HTML pass, and a calendar file. Apple Wallet is added only when pass certificates are configured. A GST tax invoice PDF is available at `/api/invoice/$code` for a paid stay the signed-in guest owns. Cancellation is described in [[Payments and Refunds]].

Cookie sessions can mint a new Better Auth user id on each login. `tw_claim_subject` maps the verified sign-in email to the account that already owns that guest’s bookings, saved stays, and travellers (`supabase/account_subject.sql`).

Group trips follow a different state machine and payment path (Razorpay Payment Links per share). See [[Group Trips]].

## Two database paths

| Path | When it runs | What it is |
| --- | --- | --- |
| `supabase/*.sql` | Pasted in the Supabase SQL editor | The live schema: tables, RLS, and `tw_*` functions |
| `migrations/*.sql` | `npm run db:migrate` on `DATABASE_URL`, or PGlite at startup when that URL is missing | A Neon / PGlite mirror used locally and at build. The migrator is **non-recursive**, so `migrations/auth/` is opt-in. On Vercel, a `DATABASE_URL` whose user is `postgres` is skipped so a leftover pooler password cannot break the build. |

Do not assume a Vercel deploy has applied `supabase/*.sql`. That is a manual (or otherwise out-of-band) step.

## Auth

Better Auth is configured in `src/lib/auth/server.ts`.

- **Google**, when `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are both set. Production callback: `https://tripweave-web.vercel.app/api/auth/callback/google`.
- **Email and password**, including reset mail when SMTP or SES is configured. Reset mail stays off until one of those is configured.
- On Vercel, identity rows live in `ba_user`, `ba_session`, `ba_account`, and `ba_verification`.
- Route guards and session helpers live under `src/lib/auth/`. Listing bookings, creating a booking, cancelling, and saving travellers or a profile go through `authMiddleware`.

## Mail and WhatsApp

`src/lib/mail/send.ts` (and SMTP / SES helpers) send booking mail, stay reminders, desk notify, password resets, and — by default — group join codes.

WhatsApp is optional. `sendWhatsApp` posts a text body to the Meta Cloud API only when both `TW_WHATSAPP_TOKEN` and `TW_WHATSAPP_PHONE_ID` are set. Business-initiated messages need an approved template on Meta’s side; the function as written sends `type: "text"`. Group join codes use WhatsApp only when `TW_GROUP_OTP_CHANNEL=whatsapp`. Otherwise they go by email.

## Public HTTP routes

Pages are file routes under `src/routes/`. The HTTP API routes that exist today:

| Route | Role |
| --- | --- |
| `/api/auth/$` | Better Auth handler |
| `/api/verify-payment` | Razorpay webhook (`payment.captured`) |
| `/api/create-order` | Closed; returns 410 |
| `/api/invoice/$code` | GST invoice PDF, signed-in owner only |
| `/api/wallet-pass` | Apple Wallet pass; 503 without certificates |
| `/api/ask` | Ask TripWeave |
| `/api/funnel` | Funnel events |
| `/api/group/$token/state` | Public group state for a share token |
| `/api/cron/refund-retry` | Retry queued refunds |
| `/api/cron/reconcile-unbooked` | List captured payments with no booking |
| `/api/cron/flag-unconfirmed` | Flag paid stays the desk has not confirmed |
| `/api/cron/group-sweep` | Advance group deadlines and refunds |

Cron routes share `unauthorizedCron` in `src/lib/server/cron-auth.ts`. See [[Deployment]] for the Vercel schedules.

## Front-end shell

`src/components/shell.tsx` is the header, footer, and the mobile tab bar (`Discover`, `Plan`, `Trips`, `Account`). The tab bar is `position: fixed`. The brand lockup is a circle mark (`src/components/brand-assets.ts`) plus live wordmark (`src/components/logo.tsx`): `Trip` in navy, `W` in teal, `eave` in saffron — not a single cropped JPEG. Content-Security-Policy and extra headers are applied in `server/middleware/csp.ts`.
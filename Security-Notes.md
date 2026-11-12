# Security Notes

This is the posture of `main` as read from the code. It is **not** a procedure for calling endpoints, and it does not describe open issues in exploitable detail. Do not treat `docs/group-breach-playbook.md` in the repository as wiki material.

## Session and account

Listing bookings, creating a booking, cancelling, saving travellers, and saving a profile go through `authMiddleware`. The handler uses the stable account id for that sign-in email (`tw_claim_subject`), not a fresh cookie id. A voucher URL and a GST invoice only open a booking already returned for that user.

Better Auth holds Google and email-and-password sessions. Reset mail is sent only when SMTP or SES is configured.

## Payment

`verifyRazorpayPayment` checks the Razorpay signature, then reads the payment from Razorpay, before a paid booking is stored. The payable amount is recomputed on the server (`computePayable`). The webhook at `POST /api/verify-payment` rejects a body whose `x-razorpay-signature` does not match HMAC-SHA256 of the raw body with `RAZORPAY_WEBHOOK_SECRET`, compared in fixed time. The Razorpay key secret is not accepted as the webhook secret. A matching event is ignored unless it is a captured payment whose order notes the server recognises.

Group share tokens are stored as SHA-256 hashes. Join codes are hashed with the trip id. Member cookies are signed. Public group views mask phone and email.

## Database

Direct table policies deny `anon` and `authenticated`. The `tw_*` functions require `service_role`. Execute is revoked from `public`, `anon`, and `authenticated`. A call with the publishable key returns permission denied. `getSupabaseAdmin` does not fall back to the anon key, and it rejects a `sb_secret_` key.

Do not commit a service-role key, a webhook secret, a mailbox password, or a `.env`. An old shared function password may still appear in git history; it does not work against the live functions, and you should not commit a replacement.

## Identity

Aadhaar, passport, and licence numbers are reduced to the last four characters before they are kept. The traveller row stores those four characters and expires. Full ID numbers, passport numbers, and visa numbers are not meant to be stored (Ask and Form III comments repeat this). The DigiLocker control is a labelled sample without live credentials; that payload is not an identity.

## Desk

Anyone whose sign-in email matches the desk list, or who holds that property’s `TW_DESK_TOKENS` secret, can change that hotel’s rate, photos, and nightly unit count, and can confirm or decline stays. A unit save is one room on one night and cannot go under stays already booked. Protect those inboxes and tokens. `email:*` is refused. A desk grant needs `email:packageId`.

## HTTP headers and public reads

`server/middleware/csp.ts` sets:

- **Content-Security-Policy** — `src/lib/csp.ts`. Razorpay, Google, and Vercel Speed Insights are explicit script / connect hosts. `unsafe-eval` is allowed only when `NODE_ENV` is not `production`.
- **X-Content-Type-Options: nosniff**
- **Referrer-Policy: strict-origin-when-cross-origin** — group share links carry their token in the path; the path must not be sent to other sites as a referrer.

`loadOccupancy` and `quoteCab` are public and rate-limited in process (`src/lib/rate-limit.ts`). Occupancy is which rooms are taken. Hold ids in that response are a hash, not confirmation codes. The cab figure is a distance times a fixed rate, not a live operator price. Process-local limits are not a substitute for an edge WAF.

Cron routes require `CRON_SECRET` in production.

Ask TripWeave is capped at 10 questions per hour per user and is told not to accept pasted passport or visa numbers.

## Operational gaps (not a how-to)

These are already visible from the code and README, stated here only at a high level:

- This repo does not create the Razorpay dashboard webhook. Until that webhook is configured, a guest who closes the tab after paying can have a captured payment with no booking. `/api/cron/reconcile-unbooked` lists those payments.
- Checkout refuses to open Razorpay when the shared room hold is missing. There is no in-process hold fallback.
- Password reset and group join codes need SMTP or SES; they stay undelivered until one is configured.
- The public host is still `tripweave-web.vercel.app`. Adding a custom domain also means updating the Google OAuth redirect.

If you find a new vulnerability, report it privately to the maintainers. Do not open a public issue that includes a working exploit.
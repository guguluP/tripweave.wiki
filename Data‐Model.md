# Data Model

TripWeave keeps the hotel catalog in the repository and guest rows in Postgres (or a local PGlite mirror). The browser never talks to those tables with a key that can read or write them directly.

## Where data lives

| Store | What it holds | Who can reach it |
| --- | --- | --- |
| Catalog in the repo | Sixty-two stays, room types, prices, photo index (`src/lib/packages*.ts`, `src/lib/stay-media.json`, `public/stays/`) | Anyone with the repository. No guest rows. |
| Browser storage | Brief, saved stays, account home city (and related keys in `packages.ts`) | That browser only. |
| Better Auth | Sign-in session, Google and email | Server. On Vercel: Supabase `ba_*` tables, not `DATABASE_URL`. |
| Supabase `tw_*` functions | Bookings, travellers, profiles, room holds, refunds, desk overrides, review cache, group trips, Ask threads | Service role only. `anon` and `authenticated` cannot execute the functions. |
| Razorpay | Orders, payment links, captures, refunds | Server secret. The browser receives the public key id. |

`getSupabaseAdmin` (`src/lib/supabase/server.ts`) builds a client only when `SUPABASE_SERVICE_ROLE_KEY` or `SUPABASE_SECRET_KEY` is set. It does not fall back to the anon key. The value must be the legacy service-role JWT (it starts with `eyJ`).

Row-level security on the tables denies `anon` and `authenticated`. The functions are the write path. Each function refuses a caller whose `auth.role()` is not `service_role` (the database owner can still run them for maintenance). `user_id` inside a payload is whatever the server put there; the session check happens before that call.

## Two schema trees

Live SQL is under `supabase/`. A parallel tree under `migrations/` is applied to `DATABASE_URL` or to PGlite for local runs. Keep them in mind as mirrors, not as two different products. The Vercel build migrator does **not** apply `supabase/*.sql`.

## Core tables (Supabase)

From `supabase/schema.sql` and follow-on files. Retention, as stated in `schema.sql`: bookings and payment events are long-lived; travellers hold stay-only guest data (last four of the ID, `expires_at`). Full ID numbers and DigiLocker documents are never stored.

| Table | Purpose |
| --- | --- |
| `bookings` | Paid (and later) stays, scoped by Better Auth `user_id`. Confirmation code, amount, status, swaps (metadata), payment refs. |
| `travellers` | Stay-only guests (last four of ID, auto-expire). Guest roles and age bands were added in later migrations (`is_lead`, `age_band`). |
| `payment_events` | Razorpay order and payment ids after capture. |
| `reviewer_consensus` | YouTube stay-review cache. Server write, public read. |
| `saved_stays` | Stays the guest saved. |
| `profiles` | Account profile, including `home_city` and `whatsapp_opt_in` (`account_profile.sql` / migration 0016). |
| `account_subjects` | Maps a verified sign-in email to a stable account id (`tw_claim_subject`). |
| `ba_user`, `ba_session`, `ba_account`, `ba_verification` | Better Auth identity (`auth_identity.sql`). Local PGlite uses `"user"`, `"session"`, `"account"`, `"verification"` in `migrations/0001_auth.sql`. |
| `room_holds` | Soft / checkout holds (`ops_durability.sql`). |
| `payment_reconcile_jobs` | Captured payments that still need a booking. |
| `refund_intents` | Refund amounts already decided, retried until applied. |
| `property_overrides` | Desk catalog overrides (rates, photos, and similar). |
| `stay_reviews` | Guest reviews from finished stays. |
| `room_allotment`, `stop_sell` | Per-night unit counts and stop-sell (`partner_desk_ops.sql`). |
| `saved_travellers` | Named co-travellers: no full ID, no date of birth. |
| `guest_arrivals` | Optional arrival details for the Form III worksheet. No passport or visa numbers stored here. |
| `trip_briefs` | Guest plan briefs (`guest_plan.sql`). |
| `ask_turns`, `ask_hits` | Ask TripWeave threads and the hourly cap. No passport numbers. |
| `funnel_events` | Funnel analytics. |

## Group tables

From `supabase/group_trips.sql` and `group_otp_email.sql`:

| Table | Purpose |
| --- | --- |
| `group_trips` | The trip row, including status and version (for optimistic lock). |
| `group_members` | Members; email / email_hash added in `group_otp_email.sql`. |
| `group_votes` | Votes for a shortlisted package. |
| `group_shares` | Split shares and Razorpay Payment Link ids. |
| `group_payments` | Captured share payments. |
| `group_refunds` | Planned or applied share refunds. |
| `group_events` | Audit / event log. |
| `group_otp` | Hashed join codes; `email_hash` optional, `phone_hash` nullable after the email migration. |

## Booking status

`src/lib/booking-status.ts`. Partner-desk machine:

```
held → paid → desk_confirmed → checked_in
```

Legacy status `confirmed` is treated as desk-confirmed for desk transitions (`isDeskConfirmed`), but **guest cancel** treats legacy `confirmed` as a **refund** cancel: those rows predate the desk flow and have an empty `desk_confirmed_at` (`guestCancelMode` in `src/lib/refund-policy.ts`).

Other statuses: `completed`, `cancelled`, `refunded`, `refund_pending`, `pending`, `failed`.

Inventory is consumed by `held`, `paid`, `desk_confirmed` / legacy `confirmed`, and `checked_in`.

Guest-facing labels (`stayStatusLabel`): “Awaiting hotel confirmation” (`paid`), “Hotel confirmed” (`desk_confirmed` or `confirmed`), “Checked in”, “Completed”, “Cancelled”, “Refunded”, “Refund pending”, “Held”.

## Group status

Nine values: `draft`, `voting`, `locked`, `collecting`, `fully_paid_awaiting_hotel`, `hotel_confirmed`, `completed`, `expired`, `cancelled`. Edges are listed on [[Group Trips]].

## Security-definer functions

Live functions in `supabase/*.sql` (names only):

`tw_apply`, `tw_ask`, `tw_booking_account_email`, `tw_booking_owned_by_email`, `tw_claim_subject`, `tw_desk_bookings`, `tw_desk_foreign_register`, `tw_desk_transition`, `tw_except_ids`, `tw_flag_unconfirmed`, `tw_group`, `tw_guest_arrivals`, `tw_guest_plan`, `tw_is_stop_sell`, `tw_keys_taken`, `tw_list_allotment`, `tw_list_pending_refund_intents`, `tw_list_reconcile_jobs`, `tw_list_refund_intents`, `tw_list_stop_sell`, `tw_night_units`, `tw_occupancy`, `tw_release_hold`, `tw_reserve_hold`, `tw_reserve_insert`, `tw_save_reconcile_job`, `tw_save_refund_intent`, `tw_saved_travellers`, `tw_set_allotment`, `tw_set_stop_sell`.

Execute is granted to `service_role` and revoked from `public`, `anon`, and `authenticated`. A call with the publishable key returns permission denied.

## Occupancy and holds

`loadOccupancy` reports which rooms are taken. Hold ids in that public response are a **hash**, not confirmation codes (`src/lib/hold-id.ts`). Checkout requires a shared room hold in Postgres. A missing hold refuses to open Razorpay; there is no in-process fallback.

## Applying schema

See [[Getting Started]] for the paste order in the Supabase SQL editor, and `supabase/README.md` in the repository. Re-run is safe for the follow-on files that say so.
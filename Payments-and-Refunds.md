# Payments and Refunds

All money amounts on this page are Indian rupees. Razorpay is used in **test mode** until live keys are configured. The payable total is always computed on the server. The browser’s figure is not trusted.

## What the guest pays

`computePayable` (`src/lib/server/payable.ts`) is the source of truth.

- The stay must exist in the catalog. Check-in must pass `checkInRefusal` (no past dates; “today” is IST).
- Nights are clamped to what the package allows.
- Guest count is an integer from 1 to 12 and must fit the room’s occupancy. The count does **not** multiply the room price.
- Inventory is refreshed from Postgres. If that load fails, checkout stops. If the hotel has not released the nights, or they are sold out, checkout stops.
- The amount is the room for those nights, including each selected add-on once (`quote.perPerson`, then `priceFromQuote`).
- **Airport cars are not billed by TripWeave.** `priceFromQuote` always returns `pickupInr: 0`. The hotel bills its own shuttle when that switch is used.

The public `/api/create-order` route is gone (HTTP 410). Authenticated stay quotes create Razorpay orders on the server.

## Capture and confirmation

1. The server creates a Razorpay order for the computed amount. Order notes include the user and stay (`src/lib/server/order-notes.ts`).
2. The browser opens Razorpay Checkout with the public key id (`VITE_RAZORPAY_KEY_ID`).
3. On return, the server verifies the Razorpay signature, **then** reads the payment from Razorpay, **then** writes the booking (`verifyRazorpayPayment` and related helpers under `src/lib/server/`).
4. The confirmation code is `TW-` plus ten characters from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`.

If the guest closes the tab after paying, settlement depends on Razorpay calling `POST https://tripweave-web.vercel.app/api/verify-payment`. That route accepts a body whose `x-razorpay-signature` matches **HMAC-SHA256** of the raw body with `RAZORPAY_WEBHOOK_SECRET`, compared in fixed time. The key secret is not accepted. A matching event is ignored unless it is `payment.captured` and the order notes contain a user and a stay. Group share payments are recognised from their notes (`isGroupShareNotes`) and go through `applyGroupWebhook`.

This repository does not create the Razorpay dashboard webhook. Until that webhook is configured to the URL above, a captured payment can have no booking. Captured orders with no booking are listed by `GET /api/cron/reconcile-unbooked` (and ops can be mailed at `OPS_ALERT_EMAIL`).

Checkout refuses to open Razorpay when the shared room hold is missing.

Sandbox card charges stay off when `VERCEL` is set or `NODE_ENV` is `production`, unless `ALLOW_SANDBOX_PAY=true`. The `/pay-test` page requires `ALLOW_PAY_TEST=true` and is disabled on Vercel.

## Guest cancellation (single-room stays)

`guestCancelMode` and the time-based policy live in `src/lib/refund-policy.ts`. The My trips UI and `cancelBooking` (`src/lib/server/bookings.ts`) enforce them.

| Booking status | From My trips |
| --- | --- |
| `paid`, `held`, legacy `confirmed`, `refund_pending` | Cancel **with a refund**, using the time window below. |
| `desk_confirmed` | Cancel is allowed, **with no refund**, only after the guest confirms a warning. The request must send `acceptNoRefund: true`. The write matches only a `desk_confirmed` row and never calls the refund gateway. |
| `checked_in`, `completed`, `cancelled`, `refunded`, `failed`, and anything else | No cancel action. |

Time window, measured to **noon IST** on the check-in date (`hoursUntilCheckIn`):

| When the guest cancels (unconfirmed / refund mode) | Refund |
| --- | --- |
| At least 48 hours before noon IST | Full (`fraction: 1`) |
| Inside those 48 hours, still before noon IST | 50% |
| After noon IST | None |

A refund that was saved but not finished is tried again when that guest opens My trips, and on the daily refund cron (`GET /api/cron/refund-retry`). It uses the amount already decided (`refund_intents`) and does not send the money twice.

### Desk decline

When the desk declines a **paid** stay, the booking is closed first, then Razorpay is refunded in full. A failed refund is queued as `refund_pending` so cron or My trips can finish it.

### Voucher after cancel

`voucherClosedState` puts a notice at the top of the voucher and hides the pass. For a no-refund cancel it says the guest cancelled after the hotel confirmed, so no refund was issued, and not to use the voucher at the hotel.

## Group trips

Each member pays their share through a Razorpay Payment Link. The hotel is asked only after the required amount is in.

- Before hotel confirmation, a failure (deadline, desk decline, unavailability, organiser cancel, and the other reasons in `GroupRefundReason`) refunds each **captured** share in full.
- After hotel confirmation, a dropout gets no refund — the same product rule as `guestCancelMode('desk_confirmed')`.

See [[Group Trips]].

## Invoices, passes, and receipts

- **GST tax invoice** at `/api/invoice/$code` for a paid stay the signed-in guest owns (`src/lib/server/gst-invoice.ts`). Seller lines come from `TW_LEGAL_NAME`, `TW_GSTIN`, `TW_SELLER_ADDRESS`, and optional `TW_GST_RATE`. Leave `TW_GSTIN` empty until you have a real GSTIN.
- **HTML pass** and **calendar file** after pay. **Apple Wallet** only when the `APPLE_PASS_*` certificates are configured; otherwise `/api/wallet-pass` returns 503 and the client keeps the HTML / `.ics` fallback.

## Cron jobs that touch money

Schedules are in `vercel.json`. Vercel Cron uses **UTC**.

| Path | Schedule (UTC) | Same instant in Asia/Calcutta | Job |
| --- | --- | --- | --- |
| `/api/cron/refund-retry` | `0 2 * * *` | 07:30 | Retry pending refund intents |
| `/api/cron/reconcile-unbooked` | `15 6 * * *` | 11:45 | Captured payments with no booking |
| `/api/cron/flag-unconfirmed` | `0 8 * * *` | 13:30 | Paid stays the desk has not confirmed |
| `/api/cron/group-sweep` | `30 4 * * *` | 10:00 | Group deadlines, completions, refunds |

Production calls must present `Authorization: Bearer` plus `CRON_SECRET`.
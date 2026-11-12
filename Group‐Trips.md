# Group Trips

A group pilgrimage trip is a server-owned document with nine statuses, split payments, and one hotel confirmation for every room. The product comment at the top of `src/lib/group/types.ts` is “Group pilgrimage trip. Nine states, server-owned.”

Apply `supabase/group_trips.sql` and then `supabase/group_otp_email.sql` on the live database before this path is used. `group_otp_email.sql` allows join codes to be keyed on email as well as phone.

## Routes

| Path | Who |
| --- | --- |
| `/group/new` | Signed-in organiser creates a trip (`createGroupTrip`) |
| `/group/$id` | Organiser’s trip page (their own account only) |
| `/g/$token` | Share link. The raw token is at least 16 characters. Only a SHA-256 hash is stored. |
| `/api/group/$token/state` | Public state projection |

The language field is set to `"en"` when the trip is created. The site is English-only.

## Life cycle

Statuses in `GROUP_STATUSES` (`src/lib/group/types.ts`) and edges in `src/lib/group/state.ts`:

```
draft
  └─ publish ─────────────► voting
                              └─ lock ──► locked
                              │            ├─ unlock ──► voting
                              │            └─ shares_sent ──► collecting
                              │                                 ├─ required_paid ──► fully_paid_awaiting_hotel
                              │                                 │                      ├─ desk_confirm ──► hotel_confirmed
                              │                                 │                      │                      ├─ checkout_passed ──► completed
                              │                                 │                      │                      └─ organiser_cancel ──► cancelled
                              │                                 │                      ├─ desk_decline ──► cancelled
                              │                                 │                      └─ deadline_lapsed ──► cancelled
                              │                                 ├─ deadline_lapsed ──► expired
                              │                                 └─ organiser_cancel ──► cancelled
                              └─ organiser_cancel ──► cancelled
```

`organiser_cancel` is also allowed from `draft`, `voting`, `locked`, and `hotel_confirmed`. `completed`, `expired`, and `cancelled` have no outgoing edges.

Guards (who may act, money, dates) live in the group store **under a row lock**. State changes go through `tw_group`, which locks the trip row and refuses a stale version (`src/lib/server/group-store.ts`, `mutateGroup`).

Daily `GET /api/cron/group-sweep` (Vercel: 04:30 UTC) runs `runGroupSweep` / `touchGroup` to apply deadline and checkout events.

## Creating a trip

The organiser, signed in, posts `createGroupTrip`:

- Title (default “Puri darshan” if left empty), organiser name
- Dates: chosen check-in and nights, or `dateMode: "rath_yatra"` which uses `nextRathStay()`
- Check-in must be today (IST) or later; voting must close before check-in noon IST
- Adults, children, elderly (elderly counts as part of the adult total)
- Optional budget per head, needs (`wheelchair`, `ground_floor`, `lift`), interests (`darshan`, `gundicha`, `konark`, `beach`)
- A shortlist is built (`src/lib/group/shortlist.ts`). If no Puri stay fits, creation fails.

The share token is created with `newShareToken()` and returned once. The trip is published in the same handler when the vote deadline is still ahead.

Caps: **30** active members (`MEMBER_CAP`), default **8** rooms (`TW_GROUP_MAX_ROOMS`).

## Joining

Relatives open `/g/{token}` and request a join code (`requestMemberOtp`).

- Default channel is **email** (`groupOtpChannel`: `TW_GROUP_OTP_CHANNEL` equals `whatsapp` only when that exact value is set, otherwise email).
- Email is normalised and validated (`normalizeGroupEmail`).
- If the WhatsApp channel is on, the code is sent to an **Indian** mobile number (`+91`, `isAcceptablePhone`).
- The code is six digits, hashed with the trip id (`sha256(tripId:code)`), and the mail copy says it **expires in 10 minutes** (`src/lib/group/otp.ts`, `groupOtpMail`).
- Phone and email are stored as hashes on the OTP row; email (and phone when provided) are also stored on the member after verify. Phone retention is **14 days** (`PHONE_RETENTION_DAYS`).
- Rate limits exist for requesting codes and for mismatches (`otp_limited`, `otp_expired`, `otp_mismatch`). After a successful verify, a member cookie is signed (`signMemberCookie`).

Mail must be configured (`bookingMailConfigured`) for a code to be delivered by email. WhatsApp delivery needs both WhatsApp environment variables and a successful Meta API call. Members may set `whatsappOptIn`.

The join form also collects a display name, optional elderly flag, needs, and a family label (used by per-family splits).

## Voting, lock, and payment links

Members vote for a shortlisted stay (`castGroupVote`). The organiser locks a stay and room plan (`lockGroupStay`), which snapshots nightly rates. Rooms can be unlocked back to voting while still in `locked`.

`sendGroupShares` moves the trip to `collecting` and creates a **Razorpay Payment Link** for each share (`createShareLinks` in `src/lib/server/group-razorpay.ts`). Split modes are `equal`, `custom`, `per_family`, and `organiser` (`src/lib/group/split.ts`).

A payment deadline must sit at least **72 hours before check-in noon IST** (`paymentDeadlineOk`). After the required amount is in, the hotel is asked and the status becomes `fully_paid_awaiting_hotel`. `TW_GROUP_DESK_HOURS` (default 24) is the desk window used in that payment path.

The hotel is asked only after the required amount is in. **One desk action** confirms or declines every room (`settleGroupDesk`). On confirm, the engine inserts one paid booking per room unit in the **organiser’s** name, each with its own `TW-` confirmation code (`planRoomBookings` / `insertGroupBookings`).

Open payment links can be rechecked (`recheckOpenLinks`, `fetchShareLink`). Group payment events can also arrive through the Razorpay webhook (`applyGroupWebhook`, `isGroupShareNotes`).

## Refunds

`groupRefundPlan` in `src/lib/group/refunds.ts`:

- **Before** the hotel confirms (`collecting`, `locked`, `voting`, `fully_paid_awaiting_hotel`, `expired`, and failure reasons such as expire, decline, unavailable, late, or duplicate), every captured share is refunded **in full**.
- **After** `hotel_confirmed` (or `completed`), `guestCancelMode('desk_confirmed')` is `no_refund`, so a dropout is refunded **nothing**. The code comments this as the current product rule, not a hotel deposit term.

Pending group refunds are listed by `listPendingGroupRefunds` and marked applied or failed by `markGroupRefund`. The daily group sweep and the refund-retry machinery can finish a queued refund.

Organiser cancel (`cancelGroupTrip`) and member removal (`removeGroupMember`) go through the same engine under the row lock. Reason codes include `organiser_cancel` and `member_drop`.

## Day plan

Once a stay is locked, `groupDayPlan` uses the catalog day skeleton, shortens outing days when elderly guests are travelling, and notes when the dates fall in Rath Yatra (festival multiplier). `indianPassportChecklist` is the standard arrival checklist for Indian nationality — it is not a passport-autofill form for group members.

## Privacy in the public view

`projectGroup` (`src/lib/group/view.ts`) is the projection a visitor, member, or organiser sees. Phones and emails are masked in helpers (`maskPhone`, `maskEmail`). Share tokens never sit in the database in clear text. Responses set `Referrer-Policy: strict-origin-when-cross-origin` so the token in the `/g/{token}` path is not sent to other sites as a referrer (`server/middleware/csp.ts`).
# Features

Everything on this page is implemented in the current `main` branch. Group pilgrimage trips have their own page: [[Group Trips]]. Payments and cancellation rules are spelled out in [[Payments and Refunds]].

The product is **English-only**.

## Catalog: sixty-two stays

`PACKAGES` in `src/lib/packages.ts` has **62** stays, assembled from `src/lib/packages-data-a.ts`, `packages-data-b.ts`, and `packages-data-c.ts`.

Twelve of those are the original properties with official room lists under `src/lib/official-rooms/` and photo-source JSON under `data/stay-photo-sources/`:

Taj Puri Resort & Spa, Mayfair Heritage, Swosti Premium Beach Resort, Regenta Central Puri, Hans Coco Palms, Hotel Empires Puri, Mayfair Waves, Toshali Sands, The Chariot Resort & Spa, Chanakya BNR Hotel, Mahodadhi Palace, and Holiday Resort.

The other **fifty** were added from OpenStreetMap hotel nodes (comment in `packages-data-c.ts`, 12 November 2026). Their map pins are those node centres. Nightly figures are TripWeave starting rates by class, before the seasonal multiplier, not a live hotel tariff. Many of those fifty now have hotel- or chain-sourced galleries in `public/stays/` (see [[Stay Photos]]); **seventeen** still have no photo directory. A comment in `packages-data-c.ts` that still says “no gallery is attached” is out of date relative to `stay-media.json`.

### Areas

`StayArea` in `packages.ts` (corrected in PR #63):

| Area | Stays on `main` at 9ccbca5 |
| --- | ---: |
| `marine` | 34 |
| `konark` | 11 |
| `grand-road` | 5 |
| `chakratirtha` | 3 |
| `marine-drive` | 3 |
| `swargadwar` | 2 |
| `sipasurubali` | 2 |
| `chilika` | 2 |

`BEACH_AREAS` is `marine`, `chakratirtha`, `swargadwar`, `marine-drive`, and `sipasurubali`. `grand-road` is the temple-area tag. Chilika includes Satapada.

### Matching and Trust Score

`matchPackages` returns three stays. Below a score of 4 they are still shown and labelled weak.

The Trust Score (0–100) is a disclosed composite in `src/lib/trust-score.ts`: YouTube consensus (50), review depth and honesty (25), property completeness (20), and TripWeave guest notes (5, weight 0 until a guest rating exists). It is not a star average and not a booking-site review count.

Seasonal pricing lives in `src/lib/inventory.ts`. Festival windows include Rath Yatra 2026 (`2026-06-26`–`2026-07-06`), a Diwali week, a year-end window, and Rath Yatra 2027 (`2027-06-15`–`2027-06-25`), at a 1.45 multiplier. High-season weekend rules also apply (October–February).

### Reviewer notes

Reviewer notes are static, curated notes from a fixed set of YouTube stay videos (`src/lib/youtube/videos.ts`). A page load reads the saved `reviewer_consensus` row for that stay, or the curated seed in `src/lib/youtube/seed.ts`. Nothing calls YouTube or a model at request time, and there is no rebuild button. To change the notes, edit the seed. YouTube thumbs are **not** used as hotel photos.

## Plan, stay, and checkout

- **Home** (`/`) plays a beach still, then crossfades between cover clips under `public/cover/`. Screens that report high dynamic range and can play HEVC get the 10-bit HLG files; others get tonemapped H.264.
- **Plan** (`/plan`) — dates, arrival mode (fly, train, bus, road), party, vibe, budget. Deep-link `checkIn` and `nights` stay on the form.
- **Matches** (`/matches`) — three ranked stays.
- **Stay** (`/trip/$id`) — gallery, rooms, travel quote, leftover keys, Ask, maps. The cover is a property frame (`images[0]` is `property-1.jpg`, not a room). A room strip shows only that room’s own photos. The full-screen viewer is swipeable.
- **Travellers** (`/travelers`) — guest forms, saved co-travellers, optional passport MRZ scan (`src/components/passport-scan.tsx`, Tesseract, English data), arrival checklist for foreign nationals.
- **Checkout** (`/checkout`) — server-priced Razorpay checkout, requires a shared room hold.
- **My trips** (`/trips`) and **voucher** (`/voucher/$code`) — confirmation, pass, invoice, cancel. A closed voucher (cancelled, refunded, or refund pending) shows a notice at the top and hides the pass so it cannot be presented at the desk as if paid (`voucherClosedState`).
- **Account** (`/account`) — profile, home city, WhatsApp opt-in (`profiles.home_city`, `profiles.whatsapp_opt_in`).
- **Login** (`/login`), **privacy** (`/privacy`).
- **Rath Yatra** (`/rath-yatra`) — carousel in `src/components/rath-carousel.tsx`. Stills hold 7 seconds; films play through muted, then the next frame starts.
- **`/pay-test`** — only when `ALLOW_PAY_TEST=true` and not on Vercel.

## Travellers and foreign guests

`src/lib/guest-policy.ts`: a non-Indian nationality always needs a passport and date of birth, whatever the hotel’s own policy. A foreign lead still gives phone and email so the desk can reach them. Indian leads give the full lead field set (name, phone, email, date of birth, nationality, id type, id number). Companion fields depend on the hotel’s `GuestDetailsPolicy`.

Identity numbers are reduced to the **last four characters** before they are kept. Full ID numbers and DigiLocker documents are not stored. Guest details expire 14 days after checkout (labelled in `src/lib/guest-labels.ts`; `travellers.expires_at` in the schema).

**Arrival checklist** (`src/components/arrival-checklist.tsx`, rules in `src/lib/arrival-rules.ts`): visa and e-Visa guidance, e-Arrival card, Form III (formerly Form C). The rules were retrieved on **19 October 2026** and carry a review-by date 90 days later. The file tells you not to hard-code visa fees or yellow-fever country lists; it points at official URLs instead.

**Desk Form III worksheet** (`src/components/foreign-guest-register.tsx`, `src/lib/form-iii-csv.ts`, `tw_desk_foreign_register`): the hotel files Form III. TripWeave does not. The worksheet is not the statutory record. Street address is left blank; passport and visa numbers are copied at check-in, not stored in advance.

**Saved co-travellers** (`supabase/saved_travellers.sql`): name, nationality, phone, email, ID type, last four. No date of birth and no full ID.

**DigiLocker** on the traveller page is a labelled sample when live credentials are unset. A sample payload is not an identity (`src/lib/digilocker.ts`).

**Passport scan** reads the MRZ on the device (`src/lib/mrz.ts`). That is for filling the guest form, not for storing a passport number in full.

## Hotel desk

The desk is the same account system, at `/desk` and `/desk/action`.

Access:

- Per-property secrets in `TW_DESK_TOKENS` (preferred).
- Signed-in email matching catalog `HOTEL_DESKS` (`src/lib/hotel-desk.ts`) or `PARTNER_EMAILS` (`email:packageId` only). `email:*` is refused.

There is no separate desk role. The desk sign-in page asks for that property’s desk key in hotel language.

The desk can:

- List paid stays and confirm or decline them. Confirm, decline, and complete update the booking row even when `tw_desk_transition` is missing. Declining a paid stay closes the booking first, then refunds in full (or queues `refund_pending`).
- Check a confirmed guest in (`paid → desk_confirmed → checked_in`).
- Set nightly units and stop-sell through `tw_set_allotment` / `tw_set_stop_sell`. Each allotment save is one room on one night in India time. Past nights are refused. The published count cannot drop below stays and live holds already on that room for that night.
- Download the foreign-guest Form III worksheet described above.
- See group trips that have reached the hotel (`listDeskGroups`). One desk action confirms or declines every room in the group.

Paid stays that the desk has not confirmed are auto-flagged after `TW_DESK_CONFIRM_MINUTES` (default 20, clamped 15–30), and the daily `flag-unconfirmed` cron.

## Travel, maps, and pickup

Arrival mode picks the gateway: Bhubaneswar airport, Puri railway station, or the bus stand. Cab buttons for Ola, Uber, and Odisha Yatri carry pickup and drop names and coordinates. The guest can edit those names. Train stays on IRCTC. Bus stays on OSRTC and Ama Bus. Odisha Yatri’s public site does not document reading those query parameters, so the guest may still need to confirm the drop.

Hotel pickup is separate. Only hotels that publish their own airport car — **Taj, Mayfair Heritage, and Hans** — offer an airport pickup-and-drop switch, and only when the guest flies. Turning it on records a request for that included car and adds **₹0** to the TripWeave bill; the hotel bills the shuttle. Other hotels keep the cab links and do not show a paid TripWeave pickup estimate. TripWeave does not book that car with the hotel, Ola, or Uber.

Stay and trip maps open on Mappls (Survey of India boundary) for the hotel pin and the airport-to-hotel frame (`src/lib/mappls.ts`). The rupee cab **estimate** under the map is ₹50 plus ₹25 per kilometre of driving distance (`src/lib/server/cab.ts`). That figure is not a live operator price and is not charged by TripWeave. `quoteCab` and `loadOccupancy` are public and rate-limited.

## Ask TripWeave

`src/lib/ask-model.ts` answers from **owned facts**: stay and booking lines, arrival rules, distances, and — when the question is about weather or a warning — a bulletin fetched from the IMD Puri city page (`https://city.imd.gov.in/...`, no IMD JSON API key). Money, papers, the room, and the desk do not trigger the weather path (`needsLocalConditions`).

It does not call a language model. Threads and a **10-questions-per-hour** cap are stored in `ask_turns` and `ask_hits` (`supabase/ask_turns.sql`). Guests are told not to paste passport or visa numbers (`guest-labels.ts`).

## Motion and media

`src/components/crossfade.tsx` is the dissolve used by Rath Yatra and Konark carousels, the stay photo, the full-screen viewer, and room thumbnails. Route changes fade the page body (`page-fade` in `src/styles.css`); the header stays put. Reduced-motion settings collapse those transitions. Chandrabhaga sand stills in the Konark set are stored right-side up.

On mobile, the booking bar keeps the price and “Book this stay” on one line. Long stay names and Razorpay lines must not widen the page, or the fixed tab bar slides sideways.
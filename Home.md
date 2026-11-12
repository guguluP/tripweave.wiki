Welcome to the tripweave wiki!
# TripWeave wiki

TripWeave is a hotel booking site for stays in and around Puri, Odisha. A guest answers a short brief — dates, how they are arriving, and what the trip is for — and the catalog returns **three** stays out of **sixty-two**. The guest books one room, pays in Indian rupees through Razorpay, and leaves with a confirmation code (`TW-` plus ten characters), a desk voucher, and an offline pass.

The site is **English-only**. Guest-facing copy lives in `src/lib/guest-labels.ts` and is not localised.

- Live site: [https://tripweave-web.vercel.app](https://tripweave-web.vercel.app)
- Repository: [guguluP/tripweave](https://github.com/guguluP/tripweave)

This wiki describes the code on `main` as of 12 November 2026 (Asia/Calcutta), commit `9ccbca5bced9ec397fc9a7b808115eebf05fef9d` (PR #63, “Correct Puri stay areas and restore Taj gallery frames”). If the repository has moved on, trust the code.

## What you can do on the site

- **Plan and match.** `/plan` stores a brief. `/matches` ranks the catalog by vibe, budget, nights, and arrival, and shows a Trust Score.
- **Book a stay.** `/trip/$id` is the stay page. After travellers and checkout, `/trips` and `/voucher/$code` hold the booking.
- **Group pilgrimage trip.** A signed-in organiser opens `/group/new`, shares `/g/{token}`, collects votes and split payments, then the hotel desk confirms every room in one action.
- **Hotel desk.** Property staff confirm or decline paid stays, check guests in, set nightly allotment, and (for foreign guests) download a Form III worksheet. TripWeave does not file Form III with the FRRO.
- **Ask TripWeave.** A fact sheet about the stay, distances, arrival papers, the refund, and today’s Puri weather from the India Meteorological Department. It does not call a language model.

## Cancellation in brief

- Before the hotel desk confirms the room, a guest may cancel from My trips. The refund follows a time window: **full** at least 48 hours before noon IST on check-in, **half** inside that window, **none** after noon IST.
- After the desk has confirmed the stay (`desk_confirmed`), the guest may still cancel, **with no refund**, after an explicit confirmation step. The button is labelled “Cancel (no refund)”.
- A **checked-in** stay cannot be cancelled from My trips.
- If the **desk declines** a paid stay, the booking is closed and the payment is refunded in full (or queued if the gateway call fails).

Group trips use the same idea: every captured share is refunded in full if the trip fails **before** hotel confirmation; after confirmation, a dropout is not refunded.

## Documentation

| Page | Contents |
| --- | --- |
| [[Getting Started]] | Local setup, Node 24, environment variable **names**, first run |
| [[Architecture]] | TanStack Start, Supabase, Better Auth, Razorpay, mail, WhatsApp |
| [[Features]] | Catalog, booking, desk, Ask, maps, arrival papers, English-only |
| [[Group Trips]] | Share links, join codes, voting, split payment links, desk, refunds |
| [[Data Model]] | Catalog, Postgres tables, `tw_*` functions, booking and group states |
| [[Payments and Refunds]] | Payable amount, Razorpay, webhooks, invoices, refund crons |
| [[Stay Photos]] | `public/stays` layout, vendored chunks, `materialize:stays` |
| [[Deployment]] | Vercel project `tripweave-web`, crons, SQL apply, Netlify option |
| [[Testing]] | `npm test`, typecheck, lint, Playwright smoke |
| [[Security Notes]] | Session, payments, RLS, headers — high-level, no attack steps |
| [[Roadmap]] | What is already built, and what is still a product decision |
| [[Contributing]] | How to run checks and open a pull request |

The [README](https://github.com/guguluP/tripweave/blob/main/README.md) is the short version of the same material.
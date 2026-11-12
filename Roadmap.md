# Roadmap

This page only records what the code already does, and gaps that the code or comments themselves show. It is not a promise of delivery dates.

## Foreign guests — already in the product

The four phases that were planned for foreign-guest support are, in the current code:

1. **Foreign-guest form — done.** Non-Indian nationality always requires a passport and date of birth (`src/lib/guest-policy.ts`). Guest forms, labels, and validation live under `src/components/guest-forms.tsx`, `src/lib/travelers.ts`, and `src/lib/traveller-schema.ts`. A device-side passport MRZ scan can fill the form (`passport-scan.tsx`, `mrz.ts`). Only the last four characters of the ID are stored.
2. **Visa / Form III checklist — done.** `src/lib/arrival-rules.ts` (rules retrieved 19 October 2026) and `src/components/arrival-checklist.tsx` cover e-Visa eligibility, visa on arrival caveats (including that Bhubaneswar has no visa on arrival), visa-free cases, the e-Arrival card, and Form III (formerly Form C). Official URLs are cited; visa fees and yellow-fever lists are not hard-coded.
3. **Group fill with passport autofill — not found in the current group path.** Group join collects a display name, contact, needs, and a family label. `indianPassportChecklist` in `src/lib/group/day-plan.ts` is only the standard Indian-nationality arrival checklist. Saved co-travellers exist for ordinary bookings, not as a verified passport-autofill step on the group trip.
4. **Desk register — done.** `ForeignGuestRegister`, `formIiiCsv`, `tw_desk_foreign_register`, and `guest_arrivals`. The hotel files Form III; TripWeave does not. The worksheet is not the statutory record.

## Ask TripWeave and a language model

Ask TripWeave answers from owned facts and, when relevant, the IMD Puri bulletin. It does **not** call a language model (`src/lib/ask-model.ts`, `src/lib/server/ask-reply.ts`). Wiring a new AI provider would be a product change: it needs a provider choice, a prompt and safety policy (especially around passport and visa numbers), and a decision about grounding versus free-form answers. It is not started in this repo.

## WhatsApp

The Meta Cloud API client is implemented (`sendWhatsApp`). Group join codes still default to **email**. Switching the channel to WhatsApp is an environment change (`TW_GROUP_OTP_CHANNEL=whatsapp`) and depends on Meta account setup (access token, phone id, and, for business-initiated messages, an approved template). Desk notify is a no-op stub without the WhatsApp variables.

## Operations still outside the repo

- Creating the Razorpay dashboard webhook for `/api/verify-payment`.
- A custom domain, plus the Google OAuth redirect.
- Applying `supabase/*.sql` in the Supabase SQL editor (the Vercel migrator does not do this).
- Live (non-test) Razorpay keys, a real GSTIN, and Apple Wallet certificates, when those are wanted.
- Putting a few Puri desks on a real key count, and letting Trust Scores separate, before adding more hotels — this last point is existing product advice in the README, not a coded gate.

## Source comments that lagged the photos

`packages-data-c.ts` still says the fifty OpenStreetMap-pinned stays have no gallery. That is no longer true for most of them: 45 stays are wired in `stay-media.json`. Seventeen catalog stays still have no photos. See [[Stay Photos]].
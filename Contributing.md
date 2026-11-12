# Contributing

The project is listed as private / project use unless otherwise stated (README license line). If you have access to [guguluP/tripweave](https://github.com/guguluP/tripweave), this is how to propose a change.

## Branch and pull request

1. Branch from current `main`. A conventional prefix for automated fixes has been `tw-autofix/…`; any clear name is fine.
2. Do not force-push to `main` or to a branch others are using.
3. Open a pull request against `main`. Describe what you verified (`npm test`, `npm run typecheck`, and any manual checkout or desk path).
4. Keep product decisions (new refund rules, new AI provider, new hotels in volume, live schema changes) unmerged until a maintainer agrees.

Do not change live Supabase schema or data from a casual PR. Do not change Vercel project settings or secrets from a PR. SQL changes belong in `supabase/*.sql` and `migrations/*.sql`, with a note that the live database still needs a deliberate apply.

## Local checks

On Node 24:

```bash
npm install
cp .env.example .env   # then fill names you need; never commit this file
npm run materialize:stays
npm run typecheck
npm test
npm run lint
```

See [[Getting Started]] and [[Testing]]. If you add a new `*.test.ts` file, append it to the `test` script in `package.json` or it will not run in `npm test`.

## Product rules to respect

- **English-only** guest-facing copy.
- **Cancellation:** hotel-confirmed stays (`desk_confirmed`) may be cancelled by the guest with **no refund**, and only after explicit consent. Checked-in stays are not cancelled from My trips. Do not reintroduce a refund quote on a confirmed stay (Ask facts and `cancel-no-refund.test.ts` guard this).
- **Money:** recompute amounts on the server. Never trust a client total. Do not bill airport cars on the TripWeave total (`pickupInr` is always 0).
- **Photos:** add JPEGs under `public/stays/` and wire them in `src/lib/stay-media.json`. Prefer official hotel frames. Do not use YouTube thumbs or Unsplash for named hotels. Update vendored chunks if you need the tarball fallback. Run `npm run materialize:stays`.
- **Secrets:** never commit `.env`, service-role keys, webhook secrets, or mailbox passwords. Never prefix a secret with `VITE_`. This wiki and the README should list **names only**.
- **Identity:** store at most the last four characters of an ID. Do not persist full passport or visa numbers.
- **Desk:** no `email:*` wildcards.

## Code layout (short)

```
src/routes/                 pages and API routes
src/components/             UI, including shell, desk, group, Ask
src/lib/packages*.ts        the sixty-two-stay catalog
src/lib/stay-media.json     photo index
src/lib/server/             bookings, holds, Razorpay, desk, mail, group
src/lib/group/              group engine (pure) and helpers
src/lib/supabase/           service client and RPC adapters
src/lib/auth/               Better Auth session and route guards
src/lib/refund-policy.ts    IST refund windows and guest cancel mode
supabase/                   live SQL (apply in the SQL editor)
migrations/                 PGlite / Neon mirror
scripts/                    materialize, migrate, preview, smoke
public/stays/               hotel JPEGs
data/vendored-stays-chunks/ base64 tarballs of those JPEGs
data/stay-photo-sources/    official CDN URLs for materialize
```

A fuller tour is on [[Architecture]] and [[Data Model]].
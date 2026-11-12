# Testing

There is no GitHub Actions workflow in the repository (no `.github/` directory on `main`). Checks are run locally and as you see fit in CI you add yourself.

## Unit tests

```bash
npm test
```

This is `node --test` on **57** TypeScript files listed explicitly in `package.json`. Run it on **Node 24** (or at least Node 22, which is when native TypeScript type stripping landed). The repo does not declare `engines`.

The list covers catalog and Trust Score, inventory and occupancy, bookings and cancel (including the no-refund path), payable amounts, holds, desk ops, CSP, mail SMTP, rate limits, guest and arrival policy, Ask, MRZ, saved travellers, Form III CSV, group trips and group hole cases, auth identity and trusted origins, and more under `src/lib/**/*.test.ts`.

### Test files not in `npm test`

These ten files exist and can be run with `node --test <file>`, but they are **not** in the `npm test` script:

- `src/lib/search-codec.test.ts`
- `scripts/brand-check.test.mjs`
- `scripts/browser-smoke-verdict.test.mjs`
- `scripts/check-auth-invariant.test.mjs`
- `scripts/grok-pwa-plugin.test.mjs`
- `scripts/migration-plan.test.mjs`
- `scripts/preview.test.mjs`
- `scripts/sign-out-plan.test.mjs`
- `scripts/with-app-env.test.mjs`
- `scripts/write-atomic.test.mjs`

Many of the script tests use PGlite or read source as text (for example `cancel-no-refund.test.ts` asserts that the no-refund branch never reaches Razorpay).

## Typecheck, lint, format, auth invariant

```bash
npm run typecheck    # tsc --noEmit
npm run lint         # eslint .
npm run format       # prettier --write .
npm run check:auth   # VITE_AUTH_ENABLED invariant (scripts/check-auth-invariant.mjs)
```

## Photos and materialize

`src/lib/packages.test.ts` imports `STAY_MEDIA` and expects the listed JPEGs to exist under `public/stays/`. On current `main` those JPEGs are committed (604 files). If a checkout is missing them, run `npm run materialize:stays` before `npm test`. `predev` and `prebuild` already do that.

## Browser smoke

`scripts/browser-smoke.mjs` is a Playwright (Chromium) smoke: it loads a URL, writes screenshots, and produces a verdict, including a brand check (`scripts/brand-check.mjs`) and the auth invariant. It is **not** an npm script. Playwright is a devDependency. The script is written around the App Builder preview contract (output under `/workspace`, URL guards in `scripts/browser-guard.mjs`).

## What a behaviour change should include

- A unit test next to the module you changed, and a line in the `npm test` script if you add a new file.
- For cancel, refund, group state, and desk transitions: tests that the write matches the expected status and that money paths either run or are skipped as designed.
- For guest-facing copy: English only, and no refund language on a `desk_confirmed` stay (see `cancel-no-refund.test.ts` and Ask facts).

Do not run tests against the live Supabase project in a way that writes production rows. PGlite is what several tests already use.
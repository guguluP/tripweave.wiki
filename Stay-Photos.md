# Stay Photos

Catalog galleries and room cards use **local** JPEGs under `public/stays/{stayId}/`, wired by `src/lib/stay-media.json`. The app serves them from its own origin so hotel CDNs cannot 403 a request whose `Referer` is `tripweave-web.vercel.app`. The build does not hotlink those CDNs. YouTube thumbnails and Unsplash are not used for named hotels (`src/lib/property-media.ts`, `public/stays/MEDIA.md`).

On `main` at `9ccbca5`, git holds **604** JPEGs. `STAY_MEDIA` lists **45** stays (529 property/gallery paths and 228 room paths; some files are referenced more than once). `STAYS_NEEDING_USER_FILES` is empty.

## Layout

```
public/stays/{stayId}/
  property-N.jpg     hotel exterior, grounds, pool, lobby (card + hero)
  gallery-N.jpg      extra property or interior frames
  rooms/{roomId}.jpg
  rooms/{roomId}-N.jpg
```

`images[0]` in `STAY_MEDIA` is always a property or grounds shot (`property-1.jpg`), not a room. A property gallery does not stand in for a room the hotel did not photograph: `attachPropertyMedia` only assigns room frames listed under that room id.

Sources and ingest notes are in `public/stays/MEDIA.md` and `data/stay-photo-sources/README.md`. Official room names (not the JPEGs themselves) also live under `data/official-rooms/` and `src/lib/official-rooms/`.

## Materialize

`npm run materialize:stays` runs `scripts/materialize-stay-photos.mjs`. It is hooked as `predev` and `prebuild`.

Order:

1. If every path listed in `data/stay-photo-sources/` already exists under `public/stays/`, print that the catalog is complete and exit 0. Existing files are kept.
2. Otherwise decode `data/vendored-stays-chunks/*.tar.b64` named in that folder’s `index.json` (**34** chunks on current `main`). Each chunk is base64 → tar → files named `*.jpg.b64`, which are decoded into `public/stays/`.
3. Otherwise download from the official hotel URLs in `data/stay-photo-sources/{stayId}.json`, sending a hotel-domain Referer. If the host is in `proxy_hosts` and the direct fetch fails (or after a failed direct fetch), it retries through the `wsrv.nl` image proxy. HTML bodies and tiny files are rejected. Exit 1 if anything is still missing.

Because JPEGs are committed, a normal Vercel build does not depend on hotel CDNs. `prebuild` still runs materialize as a safety net (a no-op when the catalog is already complete). Binary pushes have been awkward in the past, which is why the same photos are also vendored as those tarballs.

Photo-source JSON currently covers the **twelve** original hotels: Taj, Mayfair Heritage, Swosti, Regenta, Empires, Mayfair Waves, Chariot, Chanakya BNR, Mahodadhi Palace, Holiday Resort, Hans Coco Palms, and Toshali Sands. Later galleries (November 2026) for many of the fifty OpenStreetMap-pinned stays were ingested from each hotel or chain site and are listed in the “Sources (Nov 2026)” table in `MEDIA.md`. Sterling Puri was not copied.

## Coverage

**45** catalog stays have a directory under `public/stays/` and an entry in `STAY_MEDIA`. The **17** catalog stays with no photo directory (and therefore empty images from `attachPropertyMedia`) are:

- `divine-beach-homestay-puri`
- `golden-dust-puri`
- `hotel-krishna-resorts-puri`
- `hotel-shakuntala-palace`
- `hotel-sweet-home-puri`
- `panthanivas-satapada`
- `shree-vishnu-darshan`
- `sidharth-inn-puri`
- `sterling-puri`
- `the-eastern-dham`
- `yashasvi-inn-puri`
- `konark-hotel-konark`
- `hotel-sun-village-konark`
- `hotel-deluxe-konark`
- `santi-hotel-konark`
- `santoshi-hotel-konark`
- `new-santi-hotel-konark`

Unit tests in `src/lib/packages.test.ts` walk `STAY_MEDIA` and expect the listed files to exist. After a clone, run `npm run materialize:stays` (or `npm run dev` / `npm run build`) if those JPEGs are missing.

## How frames are used

The stay page opens with a shorter cover; the hotel name and place line sit on the bottom of that photo, clear of the booking bar. Property and Rooms underneath list the other saved frames at the file’s own size. The full-screen viewer is swipeable; next and previous sit above the booking bar. Some room files are the same JPEG the hotel published for a gallery frame.

Helper scripts `scripts/native-property-photos.py` and `scripts/pull-room-galleries.py` exist for ingest; they are not npm scripts.
# Content sources and licensing

Streamline ships **no media files**. Every film and episode streams from the host that publishes it — in practice the Internet Archive — using the URL recorded in the catalogue. The APK contains only a metadata catalogue, poster stills and its own branding artwork.

## Where titles come from

| Source | What it is | Used for |
| --- | --- | --- |
| `archive.org` — `feature_films`, `feature_films_by_genre`, `film_noir`, `sci-fi_horror` | Public-domain feature film collections | The movie catalogue |
| `archive.org` — `classic_tv` | Public-domain classic television broadcasts | The TV catalogue |
| `archive.org` — `opensource_movies` (explicit Creative Commons licence only) | Openly licensed modern films | A few contemporary titles |

Every title page shows its source and, where the source item states one, its licence URL.

## How titles are selected

`scripts/harvest.py` discovers candidates and resolves a real, playable video file for each. `scripts/curate.py` then applies these rules:

- **Runtime** 55–240 minutes for films, so trailers, shorts and fragments never appear as movies.
- **Year** 1914–1995 for public-domain titles; any year only with an explicit Creative Commons licence.
- **Real synopsis** — at least 110 characters, otherwise the entry is dropped.
- **Trusted collection** — the item must belong to one of the Archive's film or TV collections above.
- **Adult/exploitation exclusion** — keyword screening of title, subjects and description.
- **Series allow-list** — TV is limited to series conventionally regarded as public domain in the United States (*The Lucy Show*, *The Dick Van Dyke Show*, *Dragnet*, *The Lone Ranger*, *Space Patrol*, *One Step Beyond*, *The Veil*, …). Copyrighted series uploaded to the Archive are deliberately excluded.
- **Stream verification** — every selected film's stream is HEAD-checked at build time; failures are relabelled **Unavailable** with an explanation instead of being presented as playable.

## Metadata honesty

- Ratings, countries and cast are shown **only** when the source provides them; otherwise the field is hidden. No film in the current catalogue carries a content rating, because Archive records do not supply one.
- Directors come from the item's `director` field. Cast is almost never present in Archive records, which is why that row is usually absent.
- "Coming soon" is used only for items the Archive has ingested but for which no playable derivative exists yet. It is not a marketing date.
- "Unavailable" is used only for items whose stream failed verification.

## Artwork

Poster and backdrop stills derive from images published with the source item, resized and cropped locally. Where the source image is too small or blank to print at poster size, Streamline renders its **own typographic poster** rather than upscaling a 180-pixel thumbnail. House-promo artwork in ad breaks is original work made for this project.

## Takedown / corrections

If you believe a title should not be in the catalogue, open an issue naming the title and the rights holder. Removals are applied by editing the filters in `scripts/curate.py` or deleting the entry and regenerating `catalog.json`; no app release is required for a metadata-only correction.

## What Streamline is not

Streamline is an independent project. It is not affiliated with, endorsed by or connected to Tubi, Netflix, the Internet Archive or any studio. It contains no subscription, payment, account or third-party advertising system; its in-app house promos can be switched off in Settings.

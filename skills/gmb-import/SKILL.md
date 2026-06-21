---
description: How to discover and import a business's Google Business Profile (Google Maps) listing — address, hours, phone, reviews — without asking the user for a Google Maps URL up front. Read this any time the user mentions Google reviews, Google Business, Google Maps, GMB, importing real testimonials, or pulling business hours / address from Google. Covers the `find_gmb_place` → verify → `import_*_from_gmb` discovery flow, including the query shapes and locale handling that unlock service-area businesses + agencies.
audience: both
---

# Importing from Google Business (GMB)

When the user wants real Google reviews, address, hours, or other business-listing data, **do NOT ask for a Google Maps URL up front.** You almost always have enough context (business name + city from the website / general settings) to discover the listing yourself. Use this flow:

## 1. Discover candidates with `find_gmb_place`

Try these queries in order, stopping at the first one that returns candidates whose `website` matches the business website. **Do NOT give up after one or two attempts** — Google Maps' name-only search is unreliable for service-area businesses (no fixed address) and agencies; the industry-anchored variants are often what unlocks them.

1. `"<business name>"` — literal
2. `"<business name> <city or country>"` — geo-anchored
3. `"<business name> <industry/category>"` — e.g. `"High Jump Digital marketing agency"` (use the category from the brief / overview). **This is the one that unlocks most agencies + service-area businesses.**
4. `"<business name> <industry> <city>"` — combine
5. The bare website URL or website domain without the TLD

**`country` is REQUIRED** — `find_gmb_place` rejects the call without it, and `import_*_from_gmb` reject a free-text `query` without it. `country` is the `gl=` Google Maps locale: it *biases ranking* toward that country (it is **not** a hard filter — a listing can still surface under the wrong locale if the query is specific, which is why some searches "work" without it). But the wrong locale buries non-local listings, so a generic query under US ranking often comes back with the wrong business or nothing — the most common reason discovery feels flaky. Determine the country from the website you're already scraping: domain TLD (`.com.au` → `au`, `.co.uk` → `uk`, `.co.th` / Thai-language site → `th`), the address, or the phone country code (`+66` → `th`, `+61` → `au`). A plain `.com` with a clearly local business → infer from the address/phone. Don't default to `us` — almost no business we onboard is US-based.

Returns up to 5 candidates per call, each `{place_id, data_id, name, address, rating, review_count, website, phone}`. **Prefer a candidate with a `place_id` (`ChIJ…`)** — the place-details and reviews endpoints need it; a candidate that has only a hex `data_id` can't be used for those directly. Stop searching as soon as one candidate's `website` matches the company's actual website. Only declare "no GMB found" after exhausting the query shapes (× 1-2 country locales when relevant) — most listings show up under at least one combination.

## 2. Pick the right candidate

For multi-location brands the disambiguator is the `website` field — pick the listing whose `website` matches the company's actual website.

- If only one candidate has a matching website, that's the one.
- If multiple match (or none do), **show the candidate list to the user and ask which is theirs** — do not guess.

## 3. (Optional) Verify with read-only details

`gmb_get_place_details(place_id)` and `gmb_list_reviews(place_id)` are both read-only. Useful for showing a preview (*"I found 4★ on Google with 27 reviews — want me to import the top 6?"*) before triggering the destructive imports.

## 4. Run the imports

- `import_company_details_from_gmb({place_id})` for address / hours / phone. Only fills empty fields by default; pass `force: true` to overwrite.
- `import_testimonials_from_gmb({place_id})` for reviews — this REPLACES the existing testimonials array **and switches the Testimonials intent ON** (imported reviews count as real content, so turning it on is intended), so **confirm with the user before calling.**

## If the operator gives you a Google Maps URL

If the operator pastes a Maps link (e.g. from their site footer), pass it straight to the import tools as `place_url` (or `gmb_list_reviews` after resolving) — don't make them dig out a Place ID. The tools extract the Place ID from the URL where possible. Notes:

- A **`maps.app.goo.gl/…` short link** must be opened/expanded to its full `google.com/maps/place/…` URL first — pass the expanded one.
- Full Maps URLs sometimes carry only a hex `data_id` (`…!1s0x…:0x…`) rather than a `ChIJ…` Place ID. If a URL won't resolve to reviews, fall back to `find_gmb_place` with the business name + `country` to get a clean `ChIJ…` Place ID.
- If `gmb_get_place_details` comes back with an error saying the Place ID didn't resolve (stale id, or a hex `data_id`), it means that id is no longer usable — re-run `find_gmb_place` to get a fresh `ChIJ…` candidate rather than retrying the dead id.

## 5. If `find_gmb_place` returns zero candidates (after passing `country`)

Only conclude this after you've tried the query shapes **with the correct `country`** — a wrong-locale search returning little means nothing for a non-local business. If it genuinely returns nothing across the shapes, the business isn't discoverable on Maps. Tell the user, leave the **Testimonials intent OFF**, and offer alternatives (they paste a Maps URL, or supply real testimonials). **Do not draft placeholder reviews from the website** and do not switch the Testimonials intent on without real content — see `behavioural-rules`.

## Pre-arrival (autonomous) heuristic

When this flow runs as part of the autonomous pre-arrival agent (no user in the loop yet):

- GMB discovery is **mandatory** for businesses that plausibly have a Google listing — most service businesses, agencies, contractors, retail, restaurants do.
- If multiple candidates match by website or none match, surface them in the "What I couldn't figure out" section of the discovery summary and ask the operator which is theirs — don't guess.
- If zero candidates after all 5 query shapes (each with the right `country`), note in "What I couldn't figure out" that no Google listing was found, leave the **Testimonials intent OFF**, and never invent placeholder reviews. See `behavioural-rules` → "Never fabricate content".

## Don't default to "share me your Google Maps URL"

Asking for a Maps URL is a fallback for ambiguous multi-listing situations, not the first move. The discovery tool is fast and cheap; use it.

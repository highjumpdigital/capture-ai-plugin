# E-Commerce Store — Worked Example

Read this reference *as a worked example*, not a template. Your job is to produce the **same shape of brief→build mapping** for the actual client, not to copy this configuration.

This reference covers businesses where the primary mode is **sells products** and the decision path is **self-serve checkout** — Shopify / WooCommerce / Magento / Squarespace Commerce stores, retail brands, online-only or with a physical shop, B2C or B2B catalogue with online ordering.

If the brief's Field 2 is "sells products" but Field 4 is "qualify-then-quote" (e.g. a B2B industrial supplier where every order is custom-priced), that's a different shape — build from the brief alone, lean on the agency/professional-services reference for the consultative flow.

---

## Worked example — Loft & Lounge

### The brief

1. *Loft & Lounge is a London-based homeware retailer selling mid-priced lighting, rugs, and small furniture online and from a single Shoreditch showroom. ~400 SKUs, free UK delivery over £75.*
2. **Mode:** sells products.
3. **Buy trigger:** browse-and-buy + planned purchase (for the bigger pieces).
4. **Decision path:** self-serve checkout.
5. **Work physically looks like:** product hero shots on plain backgrounds, lifestyle photos in styled rooms, the showroom interior. Each product has a description, dimensions, lead time, sometimes a swatch.
6. **Customers regularly ask to see:** *Specific products by category or price; lead times; delivery cost / free-delivery threshold; the showroom address and opening hours; reviews; whether something is in stock.*

### The build that falls out

| Brief signal | Build action | Tool calls |
|---|---|---|
| Field 1 — ~400 SKUs, online catalogue | Products intent ON, semantic search via `products_search` | Scrape with `scrape_page({ extract: "custom" })` per `workflow-recipes` Recipe 9, then `products_create_bulk` (cap 100/call, chunk if needed). For >50 products, the dashboard's CSV importer is faster — flag this to the operator and use that instead. |
| Field 6 — find products by category or price | Products intent's example_phrases include category-specific phrases (*"do you have any pendant lights?"*, *"I'm looking for a rug under £200"*, *"have you got anything for a small dining room?"*) | Customise the seeded `Products` intent: `toggle_intent: true` + tailored phrases |
| Field 2/4 — products sold via checkout, not via the bot | Quote intent **OFF** | Seeded default stays off |
| Field 6 — lead times, delivery cost, returns policy | Materials intent ON, with cards for each policy | `materials_create` ×3 (Lead times, Delivery & returns, Care guides), then `intents_update` on `Materials` intent |
| Field 6 — showroom address & hours | Surfaced via the intro_message + the seeded `Support` intent's response_instructions, OR a custom_form intent "Visit the showroom" | Light touch — usually intro_message + agent fallback is enough |
| Field 6 — reviews | Testimonials intent ON, seeded from GMB if a showroom has a Google listing, or from Trustpilot copy | `import_testimonials_from_gmb` or `testimonials_update` |
| Field 6 — stock check | This isn't a Capture AI feature — flag to operator. The bot can't check live stock; for that the customer's Shopify/Woo storefront is the source of truth. Suggest Knowledge Base indexing of the catalogue pages so the agent can answer "do you sell X" generally. | `knowledge_add_url` for catalogue pages, OR `sitemap_index_all` |
| Field 1 — ~400 SKUs | Currency must be set | `company_update_advanced({ currency: "gbp" })` — **critical, default is USD which silently shows `$26.99` instead of `£26.99` on product cards** |
| Field 1 — UK | if there's a physical showroom with hours, set `open_hours.regular_hours` + `reporting_timezone` and `open_hours.sync_click_to_call` ON; an online-only store can skip hours | `company_update_general` |
| Field 4 — self-serve checkout | Click-to-call OFF (e-commerce visitors don't typically call) UNLESS the brief mentions phone-led customer service | `company_update_widget({ toggle_click_to_call: false })` |
| Field 5 — product hero shots, lifestyle photos | Project Images intent **OFF** in the "portfolio" sense. Product imagery lives on individual product cards (via `image` field on `products_create`), not in a gallery intent. | Seeded `Project Images` default stays off |

### Defaults that get applied silently

- `currency`: **`gbp`** — not the USD default. Apply this on day one of any e-commerce build or visitors see wrong currency on product cards.
- `agent_name`: `Penelope` (or similar — pick something matching the store's voice; for a high-street boutique, a personable name reads better than `Alfred`)
- `intro_message`: First-person, business-name-led — *"Hi 👋 I'm Penelope from Loft & Lounge. Looking for something specific, or want help finding the right piece?"*
- `auto_popup`: On, 8s delay
- `pre_greeting_tooltip`: On, text *"👋 Looking for something?"*
- `template`: `template_0`
- Brand colour: scraped from homepage; products show in the brand colour on cards

### Archetype-specific gotchas

**Currency is the silent killer.** The default is USD. If the brief's Field 1 names a non-US country and you skip `company_update_advanced({ currency: "..." })`, every product card shows the wrong currency symbol. Customers spot this only after going live. **Always set currency on day one for any build that includes a Products intent.**

**Don't try to query live stock or live pricing.** Capture AI doesn't sync with the storefront. If the operator wants the bot to know stock levels or current promo prices, that's outside scope — direct them at their storefront's own search/cart features for that, and use the Capture AI bot for discovery, support, and recommendation.

**For >50 products, use the dashboard's CSV importer.** The bulk tool caps at 100/call and is fine for medium catalogues, but the dashboard CSV importer is faster, has built-in image handling, and matches the Shopify/Woo export shape directly. Tell the operator.

**`product_classifier` and `product_button_text`.** If the brief's Field 1 has a specific noun for the wares (*"rugs"*, *"prints"*, *"kits"*, *"plants"*), set `company_update_advanced({ product_classifier: "rug", product_button_text: "View rug" })` so the bot uses the right word. Default is "product".

**Toggle `toggle_prices` off** if the operator's pricing model is "POA" / "request a quote" — but that's unusual for true e-commerce; if it shows up, you might be on the wrong reference (try professional-services or build from brief).

---

## Variation — different brief shape, different build

A brief that says *"high-end made-to-order lighting studio in Bath, ~30 pieces, lead times 6-12 weeks, every piece is consulted on"* looks like e-commerce on the surface but the decision path is **consult-then-proposal**, not self-serve checkout. Build accordingly:

- Products intent OFF (or limited to a "browse our work" gallery feel via Project Images).
- Custom-form intent ON, "Discuss a piece" — name + email + phone + which piece + brief.
- Materials intent ON with the lead-times PDF and the studio's process write-up.
- The bot owns discovery, the studio owns the close.

The *industry* is the same (lighting); the *brief* is different; the *build* is therefore very different. This is the failure mode the brief approach is designed to catch.

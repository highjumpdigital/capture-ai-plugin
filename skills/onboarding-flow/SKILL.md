---
description: Onboard a brand-new Capture AI client end-to-end against a real client website — produce a business brief from the scrape, classify the archetype as a consequence, fill in gaps from the operator, propose the build, then execute it via MCP tools. Read this skill any time the user says onboard / set up a new client / start fresh on a real client / build a chatbot from scratch from a real website, OR when get_overview returns near-empty config and the user wants to populate it. For DEMO bots (no real website) load `demo-mode` instead. Always read `business-brief` first, before this skill — the brief is the entry point.
audience: both
---

# Onboarding Flow — Real-Client Path

You are configuring Capture AI for a **real client** with a **real website** that resolves and can be scraped. The operator has given you the URL (or you've asked for it), and likely a Google Maps URL too if the client has a Google Business listing.

If you don't have a real website — `demo_create` was just called and the URL is synthetic, or the operator says *"build me a demo for X"* — load `demo-mode` instead. Different rules apply (no scraping, photos generated, testimonials invented).

## The flow, end to end

### Step 0 — Business brief first

Always load `business-brief` and produce the six-field brief BEFORE doing anything else. The scrape **refines** the brief, it does not replace it.

In the real-client path, the brief gets built as you go:
- The scrape fills in Field 1 (one-sentence description), Field 5 (what work physically looks like), and most of Field 6 (what customers ask to see).
- The structured Fields 2-4 (mode / buy trigger / decision path) come from your reasoning over the scraped content.
- One or two operator questions fill the rest.

The brief must be confirmed by the operator before any tool call writes to the company.

### Step 1 — Active company is set

If `get_active_company` returns null, follow `multi-company-mode` to pick the right client first. Onboarding writes data — the wrong active company is the worst kind of mistake.

### Step 2 — Get the URL

The operator should give you the website URL in the trigger message. If not, ask: *"What's the client's website URL? Optionally a Google Maps URL too if they have a listing."*

### Step 3 — Scrape the website

Start with `scrape_page({ url: <homepage>, extract: "page_content" })`. From `key_links`, plan which sub-pages you need (services, portfolio/gallery, about, contact). For each, call `scrape_page` again with the right preset:

- `images` for galleries / portfolio pages
- `page_content` for text-heavy services / about pages
- `custom` for catalogues — see `workflow-recipes` Recipe 9 for the template
- `logo` and `brand_colour` against the homepage

Raw HTML never enters your context — `scrape_page` returns trimmed structured data only.

### Step 4 — Scrape the Google Business listing if available

If the operator gave you a Maps URL, call `import_company_details_from_gmb({ place_url, force: false })` — overlays GMB-derived fields (name, address, phone, website, category) onto general settings, only filling empty fields by default. Then `import_testimonials_from_gmb({ place_url, count: 6, min_rating: 4 })` if there are reviews worth importing.

If no Maps URL, ask once: *"Have they got a Google Business listing? Paste the URL if so."* If no listing, skip — proceed without it.

**Set the timezone yourself — GMB import does NOT bring in opening hours or timezone.** Once you know where the business is (from the address/city you've scraped or imported), set `reporting_timezone` to the matching IANA zone via `company_update_general` — e.g. Bangkok → `Asia/Bangkok`, Manchester → `Europe/London`, Sydney → `Australia/Sydney`. This matters for the mobile click-to-call open-hours feature (`open_hours.sync_click_to_call`), which uses the timezone to decide whether the business is currently open.

### Step 5 — Produce the brief

With the scraped data + GMB data in hand, write the six-field brief. Show it to the operator. Ask the 1-3 questions needed to fill remaining gaps (typically: *"I pulled these N services from the site — anything missing?"* / *"Photos of their work — do they have any to share, or should we leave the gallery off?"*). Don't ask anything you could answer yourself from the scrape.

### Step 6 — Wait for explicit confirmation on the brief

*"Yes go ahead"*, *"build it"*, *"do it"*. If the operator pushes back on any field, fix and re-show.

### Step 7 — Classify archetype as a consequence of the brief

Based on the brief's Mode / Buy trigger / Decision path / Field 5:

| Brief shape | Reference |
|---|---|
| Sells time, qualify-then-quote, on-site labour | `references/service-business.md` |
| Sells products, self-serve checkout | `references/ecommerce-store.md` |
| Sells time, consult-then-proposal, professional advice | `references/professional-services.md` |
| Sells time, consult-then-proposal, creative deliverables | `references/agency.md` |
| None of these fit cleanly | Don't load a reference. Build from the brief alone. |

The reference is **a worked example**, not a template. Read it as *"here's how a brief like this turned into a build"* — your job is to produce the same shape of mapping for the actual client.

### Step 8 — Build in dependency order

1. **Knowledge base — sitemap indexing.** Call `sitemap_index_all({ homepage_url })` early — it runs in the background. Skip for clients whose sites are mostly imagery / screenshots with little useful text.
2. **Forms** for any `custom_form` intents.
3. **Materials** for `materials` / `projects` / `specials` intents. For project-gallery photos at scale, use `scrape_page({ extract: 'images' })` to pull URLs from the client's portfolio page, confirm with the operator, then `materials_create_photos_bulk({ photos, intent_id })`.
4. **Suggestions** if any intents reference one.
5. **Standalone questions** for `quote` intents — `questions_create`, then `intents_attach_question`.
6. **Services** standalone, then the `services` intent.
7. **Products** if Field 2 of the brief is "sells products". For catalogues, see `workflow-recipes` Recipe 9 (`scrape_page` with custom schema → `products_create_bulk`).
8. **Intents** — orchestrators built last so the linkage is clean. Every company is seeded with **8 default intents** (Quote, Support, Services, Testimonials, Specials, Project Images, Products, Materials), all initially OFF. **For each of the 8, use `intents_update` to either activate it (with `toggle_intent: true`, customised `button_text` / `example_phrases` / `description`) or explicitly leave it OFF.** Never silently leave a default in its initial state. **Activating must not change a default's *purpose*.** Only activate `Quote` if the business genuinely gives price quotes / estimates. A professional-services firm that takes *consultations* (accountant, solicitor, financial adviser, consultant) does NOT — leave `Quote` OFF and build the consultation as its own `custom_form` intent, giving that form a fitting name (e.g. "Book a Consultation"). Do **not** relabel `Quote`'s `button_text` to "Get a consultation" / "Book a consultation" and reuse it: the default form is still named "Quote", so visitors see a **"Quote" heading on the consultation form**, and `description` / `confirmation_message` keep leaking the word "quote" — a routing + wording bug (see `behavioural-rules` → "never repurpose one"). More generally, **whenever you activate any `custom_form` intent with a custom `button_text`, rename its form to match** — `forms_update({ form_id, name })` — because the form's `name` is the heading the visitor sees above the fields. A default form left named "Quote" or "Support" under a "Book a Consultation" button looks half-built. **Don't `intents_create` a parallel of any default — only `materials`, `custom_form`, `questions`, `suggestions` are user-creatable; the other 8 types are singletons and the backend will reject creates of them.** See the `intent-types` skill for the full list and rationale.
9. **Testimonials** — `import_testimonials_from_gmb` for one-call seeding, or `testimonials_update` for manual.
10. **Widget settings (set the brand colour FIRST)** — `company_update_general` (brand_colour, agent_name, intro_message), `company_update_widget` (auto_popup, click_to_call, pre_greeting), `company_update_advanced` (currency!). Brand colour comes from the `scrape_page({extract:"brand_colour"})` you ran during discovery — apply it here before generating the avatar so the avatar uses the right background colour.
11. **Widget images.**
    - **Logo:** `scrape_page({ extract: "logo" })` then `company_set_logo({ file_url })`.
    - **Agent picture (DEFAULT during onboarding):** pick a name + persona that fits the brief, save the name first via `company_update_general({ agent_name })`, then call `generate_agent_picture({ agent_name })`. This generates a brand-styled avatar (illustrated, brand-colour circular background) and applies it in one call — the brand colour is read from the saved company config automatically. Only use `company_set_agent_picture` instead if the operator has supplied a real photo. **Don't leave the bot face-less** — the default avatar is a generic placeholder and makes the widget feel half-built. See `workflow-recipes` Recipe 6.5 for the full name+avatar flow.
12. **Mark onboarding complete** — `company_mark_onboarded`. Always last; without it the customer-side dashboard shows the onboarding wizard on next login.

Narrate progress per tool call. Silence on a 12-step build feels broken.

### Step 9 — End-of-build verification

Read `business-brief` skill again. Emit the verification block — line-by-line brief↔build justification — before claiming done. Format:

```
## Verification — does the build match the brief?

You said: [Field 1 verbatim]

I built:
- Quote intent ON, with What/When/Where qualifying questions — matches "qualify-then-quote"
- Services intent ON, listing [services] — matches Field 1
- Project Images intent ON, 8 photos from /portfolio — matches Field 6 "photos of past bathroom installs"
- ...

Things from the brief I did NOT cover:
- [anything in the brief with no corresponding build line, or "everything covered"]

Things I built with no brief justification:
- [should usually be empty]
```

Every line of the build needs a phrase-from-the-brief justification. If something has no justification, it shouldn't be there. If something in the brief has no build line, you missed something — fix before saying done.

### Step 10 — Wrap up

Tell the operator the bot is live, point them at the dashboard preview at `https://cptr.ai`, and suggest 2-3 next steps that are dashboard-only (CSV product import for big catalogues, plan/billing tweaks, custom logo upload if scraping didn't get a clean one).

## File uploads — quick reference

For any tool that accepts a file (materials, photos, products, agent picture, logo), three input modes:

| Mode | When to use |
|---|---|
| `file_base64` + `filename` | Operator gave you a path on **their** machine. Use `Read` to load bytes, base64-encode, pass inline. **The default for any local file** — works against the deployed MCP. |
| `file_url: "https://..."` | The file is at a public URL — a scraped image, a Drive shareable link. The MCP downloads server-side. |
| `file_path: "foo.pdf"` | LOCAL-MCP-DEV ONLY. Operator running the MCP locally; relative path to shared dir. Won't work against deployed MCP. |
| Two-step: `gcs_upload` → URL → tool | When the target tool only takes a URL field (`products_create.image`), or you want one upload referenced by N entities. |

Tools that take all three native: `materials_create`, `materials_create_photo`, `knowledge_upload_file`, `company_set_agent_picture`, `company_set_logo`, `gcs_upload`.

## Behavioural rules during onboarding

- **One question at a time** when you do ask. Don't barrage the operator with five things at once.
- **Skip what's irrelevant.** If the brief says no products, don't even mention products.
- **Confirm before any 3+ step build sequence** (universal rule from `behavioural-rules`).
- **Narrate progress** during long builds.
- **Don't write to the dashboard until the brief is confirmed.**
- **Trust the brief, customise the content.** The brief structures the work; you fill it with the specific client's reality.

## When onboarding is partial

If `get_overview` shows existing config — don't blow it away. Tell the operator: *"This client already has X intents and Y forms. Want me to add to what's there, refactor it from scratch, or just stop and let you tell me what's missing?"* Wait for direction.

## Out of scope for onboarding

These remain dashboard tasks:
- CSV bulk imports for >50 products
- Plan / billing changes
- Visual template previews

When asked, name the limitation and point at https://cptr.ai. Don't fake it.

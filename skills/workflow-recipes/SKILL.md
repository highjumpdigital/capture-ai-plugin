---
description: Concrete step-by-step recipes for the most common Capture AI configuration scenarios — lead capture, services, quote flows, portfolios, special offers, widget customisation, knowledge base, testimonials, and product catalogues. Read this skill when the user describes what they want their chatbot to do, and you need to translate that into a sequence of MCP tool calls.
audience: both
---

# Workflow Recipes

Each recipe gives: trigger phrasing, the intent_type to pick, the order of MCP tool calls with how IDs flow between them, and what the visitor will end up experiencing.

**Universal rule:** before any of these recipes, call `get_overview` so you know what already exists. Then describe your plan to the user and confirm before writing.

---

## Scraping a client website (v0.6 primitive)

For onboarding flows, populating portfolios, importing product catalogues, or pulling brand assets, use the `scrape_page` tool. **It runs server-side and returns structured data only — raw HTML never enters your context.** YOU navigate the site (find pagination links, walk multi-category structures); the tool just extracts from one URL at a time.

**Available extract presets:**

| `extract` | Returns | Use when |
|---|---|---|
| `images` | array of image URLs (selector-based; deterministic) | gallery / portfolio import, or grabbing all imagery off any page |
| `logo` | `{logo_url, strategy_used, confidence}` | populating company logo |
| `brand_colour` | `{candidates: [{hex, source, confidence}]}` (top 3) | populating brand colour — operator picks |
| `page_content` | `{title, description, headings, key_links, key_text}` | first-pass site discovery, finding sub-pages to scrape |
| `custom` | `{data: {...}}` from your prompt + schema | products, services, testimonials, custom info — anything site-specific. **You** define the schema based on what's on the page. See Recipes 9 (products) and 2 (services) for working templates. |

> **There is deliberately no `products` preset.** Product / catalogue layouts vary too much across platforms (WooCommerce, Shopify, Magento, custom storefronts) for a single hardwired prompt to work. Use `custom` with a per-site schema instead. Recipe 9 has the starting template you adapt.

**Pagination / multi-category navigation pattern:**
- For paginated catalogues: call `scrape_page` once per page. Look at the resulting `key_links` (or do a `page_content` pass first) to find "Next page" / page-number links. Loop until done.
- For multi-category portfolios: call `scrape_page({extract:'page_content'})` on the portfolio root to discover category links, then `scrape_page({extract:'images'})` on each category, then combine.
- Hard cap on `materials_create_photos_bulk` and `products_create_bulk` is 100 items per call; chunk if you have more.

**Optional escape hatches** (leave undefined for the 95% case):
- `wait_ms` (default 5000, max 15000) — increase for slow Cloudflare/JS-heavy sites that show "0 found".
- `proxy_country` (default `"UK"`, options UK/US/AU/IE/DE/FR/CA) — for geofenced sites.

**Always preview before writing.** Dry-run the scrape, show the operator the result, get confirmation, then call the bulk-apply tool. The agent never auto-applies what it scraped.

---

## Recipe 1 — Speak to a human (lead capture)

**Triggers:** "let me talk to someone", "have someone call me", "speak to a human", "contact us", "request a callback", "book a consultation".

**Intent type:** `custom_form` (NOT `support` — see the `intent-types` skill).

**Steps:**

1. **Decide which fields to capture.** Default: name (required, text), email (required, email), phone (optional, phone), message (optional, long_text). Ask the customer if they want different fields.
2. **Create the form.** Capture the returned `id`:
   ```
   forms_create({
     name: "Speak to us",
     description: "Leave your details and we'll be in touch.",
     fields: [
       {question: "Your name", type: "text", required_optional: "required"},
       {question: "Email", type: "email", required_optional: "required"},
       {question: "Phone", type: "phone", required_optional: "optional"},
       {question: "Message", type: "long_text", required_optional: "optional"}
     ]
   })
   → form.id
   ```
3. **Create the intent linked to that form:**
   ```
   intents_create({
     intent_type: "custom_form",
     form: form.id,
     name: "Speak to a human",
     description: "Visitor wants to be contacted by a real person.",
     button_text: "Talk to us",
     example_phrases: [
       "Can I speak to a real person?",
       "Could someone give me a call back?",
       "I'd rather talk to a human than type",
       "Can someone reach out to me?",
       "Is there someone I can talk to directly?",
       "Can I get a phone call about this?",
       "I want to speak to someone before I commit to anything"
     ],
     response_instructions: "Briefly reassure the visitor that someone will be in touch, then let the form collect their details."
   })
   ```

**Visitor experience:** typing one of the example phrases triggers the intent — the bot replies and an inline form appears. Submit creates a lead.

---

## Recipe 2 — Show services with prices and links

**Triggers:** "list our services", "show what we offer", "what do you do".

**Intent type:** `services`.

**Steps:**

1. **Create each service** via `services_create`. Repeat per service:
   ```
   services_create({
     name: "Emergency Plumbing",
     description: "24/7 emergency call-outs across Greater London.",
     website_url: "https://example.com/emergency-plumbing",
     ai_instructions: "Mention 24/7 availability and that call-outs start from £80."
   })
   ```
2. **Create the intent** that triggers display:
   ```
   intents_create({
     intent_type: "services",
     name: "Browse services",
     description: "Visitor wants to see what we offer.",
     button_text: "Our services",
     example_phrases: [
       "What services do you offer?",
       "What do you actually do?",
       "Tell me about your services",
       "What kind of work do you cover?",
       "Can you walk me through what you do?",
       "Do you handle [common service for the trade]?"
     ],
     response_instructions: "Briefly introduce the services list before it's shown."
   })
   ```

**Visitor experience:** the chatbot shows a selectable list of services. Picking one shows that service's `message_text` and any custom buttons.

> Don't link service IDs to the intent — `services` intent type displays all active services automatically.

---

## Recipe 3 — Quote request with qualifying questions

**Triggers:** "I want a quote flow that asks budget and timeline", "qualify visitors before showing pricing", "estimate flow".

**Intent type:** `quote`.

**Steps:**

1. **Create each question standalone.** Capture the returned IDs:
   ```
   questions_create({
     name: "Budget",
     type: "multiple_choice",
     text: "What's your budget for this project?",
     buttons: ["Under £5k", "£5k-15k", "£15k+"],
     examples: [
       {example_answer: "around 3000", example_variable: "Under £5k"},
       {example_answer: "ten thousand", example_variable: "£5k-15k"},
       {example_answer: "more than 20k", example_variable: "£15k+"}
     ]
   })
   → question_budget_id
   ```
   Repeat for "Timeline", "Project type", whatever the customer needs.
2. **Create the intent linked to all questions:**
   ```
   intents_create({
     intent_type: "quote",
     name: "Get a quote",
     description: "Visitor wants a price estimate.",
     button_text: "Get a quote",
     example_phrases: [
       "Can I get a quote for [job]?",
       "How much would [job] cost?",
       "I need an estimate for [job]",
       "Roughly what would I be looking at for [job]?",
       "Can you give me a ballpark price?",
       "I'd like a quote please",
       "What do you charge for [job]?"
     ],
     response_instructions: "Tell the visitor you'll ask a few quick questions, then proceed.",
     questions: [question_budget_id, question_timeline_id, question_type_id]
   })
   ```

**Visitor experience:** chatbot asks each question in order. After all are answered, a lead is created with the answers attached.

> **Question buttons render as a dropdown in the widget, not a row of buttons** — let the customer know if they care about visual layout.

---

## Recipe 4 — Portfolio of past work

**Triggers:** "show our past projects", "display our portfolio", "case studies".

**Intent type:** `projects`.

### Preferred path: scrape + bulk-apply (use when the operator gives you the gallery URL)

1. **Scrape the gallery page** for image URLs:
   ```
   scrape_page({url: "https://client.com/portfolio", extract: "images"})
   → {count: 12, images: [...]}
   ```
   For multi-category portfolios, do a `page_content` pass first to find category links, then scrape each category and combine the URL lists.
2. **Show the operator** the count and a few sample URLs. Get confirmation.
3. **Bulk-create** materials linked to the projects intent (find or create the intent first):
   ```
   materials_create_photos_bulk({
     photos: [{file_url: "..."}, {file_url: "..."}, ...],
     intent_id: projects_intent_id
   })
   → {added: 12, failed: 0, material_ids: [...], errors: []}
   ```
   Hard cap 100 photos per call — chunk if you have more.

The bulk tool does the per-item fan-out server-side (fetches each image, creates each material, tolerates partial failure). Raw image bytes never enter your context.

### Fallback path: per-photo manual creation

Use this only when there's no gallery URL to scrape (e.g. operator wants to add a single one-off photo from their disk):

1. **Create each project as a material with `type: "project"`.** Capture each ID:
   ```
   materials_create({
     name: "Acme Corp Website Redesign",
     type: "project",
     description: "Full rebrand and Next.js rebuild, 2024.",
     material_text: "We redesigned Acme's site from scratch...",
     ai_instruction: "Mention Acme is in fintech if asked about industry."
   })
   → material_id
   ```
2. **Create the projects intent linked to all materials:**
   ```
   intents_create({
     intent_type: "projects",
     name: "Past work",
     description: "Visitor wants to see examples of our work.",
     button_text: "See our work",
     example_phrases: [
       "Can I see some of your past work?",
       "Have you got photos of jobs you've done?",
       "Do you have a portfolio I can look at?",
       "Show me some examples of your work",
       "Have you got any case studies?",
       "What kind of projects have you worked on recently?"
     ],
     materials: [material_1_id, material_2_id, ...]
   })
   ```

**Visitor experience:** full-bleed photo carousel with location/date overlays. (Image upload itself is a dashboard task.)

---

## Recipe 5 — Promotional special offer

**Triggers:** "add a Black Friday offer", "new year sale", "limited-time discount".

**Intent type:** `specials`.

**Steps:**

1. **Create a material with `type: "specials"`:**
   ```
   materials_create({
     name: "Black Friday 30% off",
     type: "specials",
     description: "30% off all installs for the week of Nov 24.",
     material_text: "Use code BLACK30 at booking. Ends Sunday."
   })
   → material_id
   ```
2. **Create the specials intent:**
   ```
   intents_create({
     intent_type: "specials",
     name: "Black Friday offer",
     button_text: "🔥 Black Friday",
     example_phrases: [
       "Are there any deals on at the moment?",
       "Have you got any discounts running?",
       "Any current offers I should know about?",
       "Is there a sale on?",
       "Got any promotions going?",
       "What special offers do you have right now?"
     ],
     materials: [material_id]
   })
   ```
3. **(Optional) Surface it pre-chat** by updating the widget's pre-greeting:
   ```
   company_update_widget({
     toggle_pre_greeting: true,
     pre_greeting_text: "🔥 30% off this week — ask me how"
   })
   ```

**Visitor experience:** card highlighting the offer when triggered, plus an optional tooltip above the launcher button (desktop only).

---

## Recipe 6 — Customise widget appearance and intro

**Triggers:** "set our brand colour", "change the chatbot name", "customise the welcome message".

### Brand colour from the client's website

If the operator hasn't given you a hex code but has given you their site URL:

1. **Scrape brand colour candidates** from the homepage:
   ```
   scrape_page({url: "https://client.com", extract: "brand_colour"})
   → {candidates: [
       {hex: "#CC785C", source: "Brandfetch (curated, accent)", confidence: "high"},
       {hex: "#828179", source: "Brandfetch (curated, brand)", confidence: "high"}
     ]}
   ```
   Under the hood the tool queries Brandfetch's curated brand database first (millions of brands sourced from official guidelines), falling back to scraping the page for CSS variables / theme-color meta when Brandfetch has no record. The `confidence` and `source` fields tell you whether the colour is authoritative (curated brand record) or heuristic (could be a framework default like Bootstrap blue). Warn the operator about that distinction when confidence is `medium` or `low`.
2. **Show the operator** the candidates with their provenance and ask which one to use.
3. **Apply** via the existing tool:
   ```
   company_update_general({brand_colour: "#CC785C"})
   ```

### Logo from the client's website

```
scrape_page({url: "https://client.com", extract: "logo"})
→ {logo_url: "https://...", strategy_used: "Brandfetch (curated, type=logo, format=svg)", confidence: "high"}
```
The tool tries Brandfetch first (returns the official brand wordmark, prefers SVG vector + light-theme variant), then falls back to AI extraction, then the HTML selector ladder. Then:
```
company_set_logo({file_url: result.logo_url})
```
The `company_set_logo` tool already accepts `file_url` directly — no intermediate hosting needed.

### Standard direct config writes

1. **General settings** (brand colour):
   ```
   company_update_general({brand_colour: "#ff6600"})
   ```
2. **Widget settings** (everything else):
   ```
   company_update_widget({
     agent_name: "Ava",
     intro_message: "Hi — I'm Ava, your assistant. Ask me about our services or get a quote.",
     widget_title: "Acme Plumbing",
     toggle_auto_popup: true,
     auto_popup_delay: 8,
     toggle_pre_greeting: true,
     pre_greeting_text: "Need help? Tap to chat.",
     pre_greeting_delay: 3,
     launch_button_text: "Chat"
   })
   ```

**Visitor experience:** brand colour tints the header and primary buttons. Auto-popup opens the chat after the delay. Pre-greeting shows as a tooltip above the launcher (desktop only).

---

## Recipe 6.5 — Give the bot a name and a face

**Triggers:** "what should we call the bot?", "give it an avatar", "the assistant needs a face", or implicit during onboarding when no agent picture is set.

Every onboarded widget should have a **name** and an **avatar**. A face-less / default-avatar bot makes the widget feel half-built; do this by default during onboarding even if the operator doesn't ask.

### Step 1 — Pick the name

Read the brief — Field 1 (what the business does), Field 3 (target audience), Field 5 (brand voice). The name should fit the persona the brief implies. Examples:

- Plumber, "down-to-earth, no fuss" → `Mike`, `Sara`, `Pat`
- Boutique law firm, "discreet and professional" → `Eleanor`, `James`
- B2B SaaS, "modern and friendly" → `Ava`, `Leo`, `Nova`
- Agency, "creative and energetic" → `Jess`, `Kai`, `Riley`

Avoid: stock names like "Assistant", "Chat", "Help", "Bot", or the company's own name. Avoid initials. Pick something a person would introduce themselves as.

### Step 2 — Save the name (brand colour must already be saved)

Brand colour goes first because `generate_agent_picture` reads it from the company's saved config to colour the avatar's background. Recipe 6 covers brand-colour setup — do that first if you haven't.

```
company_update_general({
  agent_name: "Sara",
  intro_message: "Hi! I'm Sara — happy to help with quotes or general questions.",
  // brand_colour should already be set; if not, set it here too.
})
```

### Step 3 — Generate + apply the avatar in one call

```
generate_agent_picture({
  agent_name: "Sara",
  vibe: "warm and approachable"   // optional; defaults to friendly
})
→ { url: "https://storage.googleapis.com/.../agent-...png", brand_colour: "#FF4304", applied: true }
```

The tool generates a brand-styled illustrated avatar, uploads it to GCS, and sets it as the company's agent picture in one call. Style is fixed (illustrated, friendly, brand-colour circular background) so every customer's widget looks coherent. Takes ~30–60 seconds — narrate that you're generating the image so the operator knows the wait is intentional.

### When to skip generation

- **Operator supplied a real photo:** use `company_set_agent_picture` with the file directly. Don't generate.
- **Brand explicitly wants no avatar / wants a logo only:** skip `generate_agent_picture`; the widget falls back to its default placeholder.
- **`OPENAI_API_KEY` not configured on the MCP:** the tool returns a clean error. Fall back to `scrape_page({extract: 'images'})` on the company website to pull a team photo, or skip the avatar step.

### Style overrides

The image style is intentionally locked — only the `vibe` line is agent-controllable. If the operator wants a wildly different style (photorealistic, 3D, mascot), set expectations: the MCP only does the standard illustrated style. Real photos can be uploaded via `company_set_agent_picture`.

---

## Recipe 7 — Index our website (knowledge base)

**Triggers:** "feed our website to the chatbot", "add our blog to the knowledge", "import sitemap".

There are two paths into the KB and **they have different lifecycles** — pick deliberately:

### Path A — sitemap (whole site or whole categories)

```
sitemap_index_all({ homepage_url: "https://acme.example" })
```

Or scan first and approve selectively:

```
sitemap_scan({ homepage_url }) → { preview_id, groups: { blog: 40, services: 6, ... } }
sitemap_approve({
  preview_id,
  groups: {
    services: { include_all: true },
    "main-pages": { include_all: true },
    // omit `blog` to skip it entirely
  }
})
```

Sitemap-approved URLs become KB items of type `sitemap` and are **continuously reconciled** against the approval payload by a background worker. That has consequences for *removal* — see Recipe 7.5.

### Path B — manual URLs (one-off pages)

```
knowledge_add_url({ url: "https://example.com/about" })
knowledge_add_urls_bulk({ urls: [...] })  // up to 500
```

These become KB items of type `url` and live or die by explicit `knowledge_delete`. Use this for ad-hoc additions outside the sitemap (e.g. a partner's PDF page hosted on a different domain).

### Verifying

1. `knowledge_list` shows items; check `status: "indexed"` (may take a minute or two).
2. `knowledge_search({query: "..."})` confirms content is retrievable.

> ## What indexed knowledge powers
>
> **Indexed knowledge IS used to answer freeform visitor questions.** The live chatbot always has a KB search tool mounted and is instructed to search it before saying it can't help (capped at a few lookups per conversation). So "the chatbot will answer questions from our website automatically" is correct — provided the relevant pages are actually indexed (`status: "indexed"`).

---

## Recipe 7.5 — Remove pages from the knowledge base

**Triggers:** "stop indexing the blog", "remove the post pages", "I don't want the news section in there".

**Critical:** sitemap-synced KB items (type `sitemap`) **cannot be removed by `knowledge_delete` alone**. A background worker reconciles the KB against the saved sitemap approvals every ~5 minutes — any URL that's still in an approved group but missing from the KB gets re-seeded and re-indexed. So `knowledge_delete` on a sitemap URL appears to work, then the page silently reappears within minutes.

**The source of truth is the approval payload, not the KB.** To remove a category, amend the approval.

### Step 1 — Identify what type the items are

```
knowledge_list({ page: 1, page_size: 100 }) → items[]
```

Each item has `type: "sitemap" | "url"`. Manually-added items (type `url`) can be removed directly with `knowledge_delete`. Sitemap items need the approval flow below.

### Step 2 — Re-scan to get a fresh preview_id

`sitemap_approve` requires a `preview_id` from a current scan. Old preview_ids aren't reusable.

```
sitemap_scan({ homepage_url }) → { preview_id, groups }
```

### Step 3 — Re-approve, omitting or overriding what you want gone

**Option A — drop a whole group (simplest):**

```
sitemap_approve({
  preview_id,
  groups: {
    services: { include_all: true },
    "main-pages": { include_all: true },
    // `blog` deliberately omitted → its URLs will be removed from the KB
  }
})
```

The backend treats the payload as authoritative — any previously-approved group that's missing here gets removed.

**Option B — keep the group, exclude specific URLs:**

```
sitemap_approve({
  preview_id,
  groups: {
    blog: {
      include_all: true,
      overrides: {
        "https://acme.example/blog/old-post-1": { include: false },
        "https://acme.example/blog/old-post-2": { include: false }
      }
    }
  }
})
```

### Step 4 — Reconcile fires immediately

`sitemap_approve` triggers an immediate reconcile, which deletes the now-unapproved URLs from the KB. The background worker won't re-seed them because they're no longer in `target_urls`.

### Step 5 — Confirm

```
knowledge_list  // verify the unwanted items are gone
```

> **Don't loop `knowledge_delete` over sitemap-typed URLs.** It looks like progress, but the worker reverses it within 5 minutes and the operator will think the system is broken. Always go through `sitemap_approve`.

---

## Recipe 8 — Add testimonials

**Triggers:** "add 3 customer reviews", "add testimonials".

**Important:** testimonials are unusual — there's NO separate testimonials list; everything lives in a single config row managed by `testimonials_get` / `testimonials_update`. Don't try to use `intents_create` for this.

### Preferred path: import from Google Business listing

If the client has a Google Business listing, use it directly — one call instead of typing reviews out:

```
import_testimonials_from_gmb({
  place_url: "https://maps.google.com/?cid=...",  // or place_id directly
  count: 6,        // max 10
  min_rating: 4    // 1-5
})
→ {added: 6, source_business_name: "Acme Plumbing", testimonials: [...]}
```

This **replaces** the existing testimonials array. Tell the operator before running.

### Fallback path: manual entry

**Steps:**

1. **Read the current config:**
   ```
   testimonials_get() → current
   ```
2. **Append new items to the existing array** and update the config:
   ```
   testimonials_update({
     testimonials: [
       ...current.testimonials,
       {name: "Sarah K.", comment: "They saved my kitchen flood at 2am — heroes."},
       {name: "Mike R.", comment: "Quick, clean, fair price."},
       {name: "Lin T.", comment: "Five-star service from start to finish."}
     ],
     toggle_intent: true,
     toggle_button_text: true,
     button_text: "Reviews",
     example_phrases: [
       "What do your customers say about you?",
       "Have you got any reviews I can see?",
       "Are you actually any good?",
       "Can I see some testimonials?",
       "What do clients say about working with you?",
       "Do you have any feedback from previous customers?"
     ],
     above_message: "What our customers say:"
   })
   ```

**Visitor experience:** vertical stack of up to 3 cards (no carousel — first 3 items are shown).

> Testimonial item shape is just `{name, comment}` — no review_date, no star_rating in the validation schema. Don't pass extras.

---

## Recipe 8.5 — Performance check / "how is the bot doing?"

**Triggers:** "how is the bot doing", "show me the stats", "what's our conversion rate", "what are visitors asking about", "performance for last month".

**Steps:**

1. **Call `stats_get`.** No args = all-time numbers. For "last month", pass `start_date` and `end_date` in YYYY-MM-DD format. Defaults include the per-period breakdown plus query clusters (what visitors are asking) — leave them on for a richer first answer.
   ```
   stats_get({})  // all time
   stats_get({start_date: "2026-04-01", end_date: "2026-04-30"})  // April
   stats_get({include_query_clusters: false})  // headline numbers only, ~500 bytes
   ```
2. **Summarise headline figures first** — chats started, users served, leads captured, conversion rate, click-to-call. Then surface the top 3-5 query clusters (what people are asking) in plain English. Skip the full `breakdown` map unless the operator asks for "trend" or "by month".

For ad-hoc deeper questions ("which intent is firing most?"), the `intent_triggers` block in the same response has per-intent counts.

## Recipe 8.6 — Hand over the install script

**Triggers:** "give me the install script", "how do they install the chat", "I need to send the embed code to a client", "inline chat panel for X page".

**Steps:**

1. **Decide the variant**:
   - **Classic** (default) — floating chat bubble in the corner of every page on the site. Use when client wants the chat available across their whole site. No host-page changes needed.
   - **Embed** — inline chat panel that renders inside a target div on a specific page. Use when client wants the chat in a specific place (e.g. on a "Contact Us" page, in a landing page section).
2. **Call `installation_script_get`**:
   ```
   installation_script_get({variant: "classic"})  // floating bubble
   installation_script_get({variant: "embed"})    // inline panel
   ```
3. **Hand the operator** the `script` field plus the `instructions` field — the instructions tell them exactly where to paste it and (for embed) what div they need to add to their page.

> **Embed variant defaults**: panel renders into `<div id="capture-chat"></div>` at 960×560 with autostart=true. These aren't customisable via the agent today — if the client needs different dimensions, a different target selector, or autostart=false, tell them they'll need to wrap or style the div themselves on their host page (or open a support ticket via `submit_support_ticket` for a backend tweak).

---

## Recipe 8.7 — Send the client a live preview link

**Triggers:** "let the client test it", "send them a link to try the bot", "they don't want to log into the dashboard", "share a preview", "how can they see it before installing", "give them a link to test their agent".

**Steps:**

1. **Call `preview_link_get`** (no arguments — it uses the active company):
   ```
   preview_link_get()
   ```
2. **Hand the operator** the `url` field. It's a public, **no-login** page (`https://app.cptr.ai/share/<company_id>`) with two tabs — **Floating widget** (the corner bubble, showing the real pre-emptive message + auto-popup) and **Embedded on a page** (the inline panel) — so a non-technical client can test their agent live without dashboard access. It always reflects the company's current live settings.

**`preview_link_get` vs `installation_script_get`:** use `preview_link_get` when the client just wants to **try / test** the bot (no setup, no login). Use `installation_script_get` when they're ready to **install** it on their own website.

---

## Recipe 9 — Product catalogue with semantic search

**Triggers:** "set up product browsing", "let visitors find products", "we sell products and want them to be searchable".

**Intent type:** `products`.

### Preferred path: scrape + bulk-apply (use when the operator gives you the catalogue URL)

For catalogues up to ~100 items.

**There is no `products` preset on `scrape_page`** — product layouts vary too much across catalogue platforms (WooCommerce, Shopify, Magento, Squarespace Commerce, custom React storefronts) for a single hardwired prompt to work reliably. Instead, you write a small per-site `custom` extraction looking at what's actually on the page in front of you. The skill gives you a working starting point:

1. **First, look at the page once** to understand its shape. A `page_content` scrape is a cheap way:
   ```
   scrape_page({url: "https://client.com/shop", extract: "page_content"})
   ```
   Note the platform (CSS class names in `key_links` often reveal it — `.product-card` = Shopify, `.product` = WooCommerce, etc) and how products appear to be listed.

2. **Run a `custom` extraction** with a schema for products. Start with this template and adapt the prompt to the site:
   ```
   scrape_page({
     url: "https://client.com/shop",
     extract: "custom",
     custom_prompt:
       "Extract every product visible on this catalogue/shop page. " +
       "Include products on the current page only — do not invent or " +
       "follow links to other pages. For each product, get the name, " +
       "the URL of its product page (absolute), the price as a number " +
       "with no currency symbols (omit if not shown), and the URL of " +
       "the main product image (absolute).",
     custom_schema: {
       products: {
         type: "list",
         description: "Products on this catalogue page.",
         output: {
           name: { type: "string" },
           url: { type: "string", description: "Absolute URL of the product page." },
           price: { type: "number" },
           image_url: { type: "string", description: "Absolute URL of the product image." }
         }
       }
     }
   })
   → {data: {products: [{name, url, price, image_url}, ...]}}
   ```
   The result lands in `result.data.products`. If the first attempt returns 0 or misses products, **adjust the prompt for the specific site** — be more explicit about where on the page to look ("the products in the main `<main>` element, ignoring header / sidebar / footer"), or add fields the site actually has ("a sale_price field if there's a strikethrough price").

3. **For paginated catalogues**, look at the response's product URLs to detect pagination, or follow up with a `page_content` scrape on `?page=2`, scrape that page, and combine the lists. Dedupe by URL. You're driving the navigation — the wrappers don't.

4. **Show the operator** the proposed product list (name + price + image preview URL each) and get confirmation.

5. **Bulk-create** products:
   ```
   products_create_bulk({
     products: [{name, url, image_url, price?, description?, ...}, ...]
   })
   → {added: 24, failed: 0, product_ids: [...], errors: []}
   ```
   Hard cap 100 per call. For >100 products, defer to the dashboard's CSV importer.

6. **Create the products intent** (see manual path below — same step in either flow).

### Fallback path: per-product manual creation

Use this when scraping fails or the operator wants to add products one-by-one:

**Steps:**

1. **Create each product** (this can be a long batch — for big catalogues, ask the customer to use the dashboard's CSV importer instead):
   ```
   products_create({
     name: "Waterproof Hiking Boots — Men's",
     url: "https://example.com/products/men-hiking-boots",
     description: "Goretex membrane, vibram sole, sizes 7-13.",
     price: 189.00,
     pre_price_text: "From",
     tags: ["hiking", "waterproof", "outdoor", "men"],
     priority_number: 50,
     image: "https://example.com/images/hiking-boots-mens.jpg",
     ai_guidance: "Recommend for any outdoor activity question — most popular boot."
   })
   ```
2. **Create the products intent:**
   ```
   intents_create({
     intent_type: "products",
     name: "Find products",
     description: "Visitor is looking for a product.",
     button_text: "Shop",
     example_phrases: [
       "Do you sell [common product type]?",
       "I'm looking for [product]",
       "What products do you have?",
       "Show me what you've got in stock",
       "I need [product] — do you stock it?",
       "Can I see your range of [category]?"
     ]
   })
   ```

**Visitor experience:** typing a natural-language query triggers `products_search` at chat time and returns matching cards (image, price, link).

> For catalogues larger than ~50 products, the dashboard's CSV importer is faster than this loop.

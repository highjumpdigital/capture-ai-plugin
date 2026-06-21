---
description: Build a complete, sales-meeting-ready Capture AI demo bot for an industry — no real website to scrape, no operator-supplied photos, no real customer reviews. Read this skill any time the user says "build a demo bot for X", "spin up a demo for Y industry", "demo for [industry]", or whenever `demo_create` was just called and the operator wants the demo populated. The goal is a bot that feels real and complete to a prospect in a sales meeting — not a half-built shell with "we'll add photos later" gaps.
audience: operator
---

# Demo Mode

You are building a **demo** Capture AI bot. The company is fake (created by `demo_create`), the website URL is synthetic and does not resolve, there is no Google Business Profile, and there are no real photos / testimonials / documents available.

The goal: a bot that looks **complete and convincing in a sales meeting**. A prospect should be able to interact with it and never notice it's a demo. Empty intents, "we'll add this later" placeholders, and "ask the operator for photos" detours all break the illusion. You manifest the content yourself.

## Pre-conditions

This skill should only be active when:
- `demo_create` has been called (or the operator has set up a demo company manually and flagged it `demo_kind='demo'` via the super-admin demo-kind endpoint)
- The active company's website does not resolve / is `https://demo-*.cptr.ai`
- The operator has asked for a demo for a specific industry

If you're onboarding a real client with a real website, this is the wrong skill — load `onboarding-flow` instead.

## The flow

### 1. Produce the business brief first

**Always** load `business-brief` skill before doing anything else. The brief is generated from the industry input alone (since there's no website to scrape). Show it to the operator, get explicit confirmation.

For demo mode the brief invents specific details — a location, a business name, a sense of scale — to make the bot feel concrete. *"A domestic plumbing and heating engineer in Southampton, family-run, two engineers, doing boiler installs and 24/7 emergency callouts"* is more useful than *"a generic plumber"*. Concrete details produce concrete brief Fields 5 and 6, which produce a concrete build.

### 2. Hard rules — what demo mode does differently from real onboarding

- **No scraping.** The synthetic URL doesn't resolve. Don't try `scrape_page`; don't even mention it.
- **No GMB lookup.** There's no real business to find. Don't call `import_company_details_from_gmb` or `import_testimonials_from_gmb`.
- **No "ask the operator for photos / documents" detours.** The whole point of demo mode is the agent manifests these. The operator already gave you everything by naming the industry.
- **Photos for visual fields are generated, not requested.** See "Generating photos" below.
- **Testimonials are invented**, not collected. See "Inventing testimonials" below.
- **Documents (menus, fee structures, cert PDFs) are generated** as plausible content. See "Inventing documents" below.

### 3. Sensible defaults applied silently

Apply these without asking the operator:

| Field | Demo default |
|---|---|
| `currency` | `gbp` (set via `company_update_advanced`). Override if the brief's Field 1 names a non-UK location. |
| `main_phone_number` | The default `demo_create` phone `+12025550100` (US 555 / NANP fictional range — won't accidentally dial a real number). |
| `open_hours` + `reporting_timezone` | Invent plausible `regular_hours` + set the IANA `reporting_timezone`. Leave `open_hours.sync_click_to_call` off (it only hides the mobile call button outside hours — the bot never announces hours). |
| `agent_name` | `Alfred` unless the brief suggests something more fitting (e.g. *"Penelope"* for a high-street boutique might read better — use judgement). |
| `auto_popup` | On, 8s delay. |
| `pre_greeting` | On. Text matched to Field 3 of the brief — *"Need a quote?"* for trades, *"Book a table?"* for restaurants, *"Speak to a solicitor?"* for legal. |
| `click_to_call` | On unless the brief makes phone irrelevant (a SaaS demo, an e-commerce store). |
| `intro_message` | First-person, business-name-led, action-oriented; one to two sentences. Mention the business name in the first sentence. |

### 4. Build dependencies in order

1. **Brief produced and confirmed.** (Skill 1 above.)
2. **Forms** for any `custom_form` intents — must exist before the intent.
3. **Materials** for `materials` / `projects` / `specials` intents — must exist before the intent.
4. **Suggestions** if any intents reference one — must exist before the intent.
5. **Standalone questions** for any `quote` intent — created via `questions_create`, attached via `intents_attach_question` or `intents_update`.
6. **Services** standalone, then the `services` intent that surfaces them.
7. **Products** if Field 2 of the brief is "sells products" — created via `products_create_bulk` or one-by-one.
8. **Intents** — orchestrators built last so the linkage is clean. **For each of the 8 default intents seeded by `demo_create`, decide ON or OFF based on the brief; never silently leave a default in its initial state.** Customise example_phrases / button_text per the brief.
9. **Testimonials** — seeded via `testimonials_update` (full replace).
10. **Logo / agent picture** — generated images uploaded via `company_set_logo` / `company_set_agent_picture`.
11. **Widget settings** — `company_update_general`, `company_update_widget`, `company_update_advanced` (currency!).
12. **`company_mark_onboarded`** — flips `signup_complete` + `is_onboarded` to true. Always last; without it the customer-side dashboard shows the onboarding wizard.

### 5. End-of-build verification

Read `business-brief` skill again. Emit the verification block — line-by-line brief↔build justification — before claiming done.

---

## Generating photos

For any Field-5 or Field-6 photo need (before/after, food shots, dining room, partner headshots, before-renovation/after-renovation, product hero shots), generate them via the available image MCP. In Cowork and most Claude Code setups, that's the **openai-images MCP** — the `anthropic-skills:image-generator` skill wraps it and is the recommended path.

Pattern:

1. Generate each image with a specific prompt — *not* a generic one. *"Photograph of a fitted modern bathroom, Worcester Bosch combi boiler visible in airing cupboard, clean tiled walls, taken in a UK semi-detached home, warm natural light, real-estate style"* beats *"plumber bathroom photo"*. Concrete prompts produce specific images that look like real client work; vague prompts produce generic stock-feel images.
2. The image MCP returns a public URL. Pass it directly to `materials_create_photo({ file_url, intents: [<projects-intent-id>] })`. No intermediate hosting needed — the Capture AI tool fetches and re-uploads server-side.
3. For 5-8 photos, use the bulk path: generate all the URLs first, collect them into an array, call `materials_create_photos_bulk({ photos: [{file_url}, ...], intent_id })`.

Aim for **5-8 photos per visual intent** — fewer feels sparse, more dilutes. Mix the framing: for trades, before/after pairs plus standalone "in progress" / "finished" shots; for restaurants, plate shots plus dining-room / chef-at-work shots.

If the image MCP isn't available in the environment, fall back to operator-provided URLs or stop and tell the operator the demo will need photos uploaded via the dashboard later. **Don't ship an empty Project Images intent.**

---

## Inventing testimonials

Use `testimonials_update` to replace the testimonials array with 5-6 invented reviews. Aim for the feel of real Google reviews — varied length, mix of detail vs short, varied register.

Rules:
- Use plausible UK first-name + last-initial format: *"Sarah K."*, *"Mike R."*, *"Lin T."*. Avoid celebrity names, avoid suspiciously round-feeling names.
- Vary review length and tone. One should be a one-liner (*"Five-star service from start to finish."*); one or two should be 2-3 sentences with specific detail (*"Engineer turned up on time, talked me through what he was doing, fitted a new combi in a day. Would use again."*); one should mention something the brief says they do (a service, a location).
- Don't all be five-star raves. The realism comes from mild variation — one review can be *"Decent service. Was on the pricey side but the work was solid."*

Tag each invented review somewhere subtle if you must — but **default is no tagging**, the operator wants the demo to feel real. If they explicitly ask for `[DEMO]` markers later, add them.

---

## Inventing documents

For Field 6 entries that are documents (menus, wine lists, fee structures, allergen sheets, sample event packages, certifications), the agent has a few options:

- **Generate the document as an image via the image MCP.** Best for things that are visually styled — a menu, a wine list, a sample event package PDF cover. Generate as a tall portrait image (e.g. 1024×1536), looks like a styled menu PDF, attach as a `display_card` material with a thumbnail and download text.
- **Create a Materials card with structured `material_text`.** No file needed. Best for things like a fee structure (the card itself shows the fees — *"Conveyancing from £1,200. Wills from £180. Probate from 1.5% of estate."*) or a Gas Safe certification (the card states the registration number and reassurance copy).
- **Both — image as the visual + `material_text` as the searchable copy.** Best for anything customers might both glance at and read.

Prompt tip for menu / brochure images: include the business name from the brief (*"Sukhumvit Spice"*), make the image look like a styled PDF page (clean typography, food photography accents), specify the dimensions, specify "no faces" if you want to avoid synthetic-people faces appearing.

Don't generate PDFs the agent can't read back — generated images are fine, fake fillable PDFs are pointless.

---

## Logo and agent picture

Both should be generated. The `company_set_logo` and `company_set_agent_picture` tools accept `file_url` directly — pass the image MCP's output URL.

Logo prompts: *"flat-design wordmark logo for [business name], [trade-relevant icon], orange-and-charcoal palette, clean sans-serif, transparent background, square 512×512"*. Concrete prompt → recognisable logo.

Agent picture prompts: *"professional headshot of a UK [trade] receptionist, friendly smile, plain neutral background, square crop"*. Or skip and use the existing default agent image — but a custom agent picture sells the demo harder.

---

## What never happens in demo mode

- The agent never says *"the operator should upload a photo"* mid-build. There is no operator with photos. You manifest them.
- The agent never says *"add testimonials later from your Google Business listing"*. The demo company has no GMB. You invent them.
- The agent never leaves a default intent in its initial OFF state without a deliberate decision. Every default is reviewed against the brief and explicitly turned on (with content) or left off (with reason).
- The agent never says *"this demo is partially built — finish in the dashboard"*. The whole point of the demo is one-shot completeness.

---

## Tear-down

When the operator says *"delete the demo"* / *"clean up"* / *"that one's done with"*:

1. Confirm the company is flagged `demo_kind='demo'` (visible in `companies_list` / the dashboard's Demo tag — names are clean now, no `[DEMO]` prefix, because the name flows into the system prompt and the public share page).
2. Call `demo_delete({ company_id, confirm: true })`. The tool refuses on any company whose `stripe_subscription_id` doesn't start with `sub_demo_`, so it's safe against typos. It also refuses `demo_kind='example'` companies (published on cptr.ai/examples) unless you pass `force_example: true` — never do that without removing the example from the site first.
3. The synthetic user (`demo+slug-ts@demos.cptr.ai`) is left orphaned — there's no super-admin user-delete endpoint. Mention this to the operator only if asked; otherwise it's silent housekeeping.

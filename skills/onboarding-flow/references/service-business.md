# Service Business — Worked Example

Read this reference *as a worked example*, not a template. Your job is not to copy this configuration — it's to produce the **same shape of brief→build mapping** for the actual client in front of you. A different plumber, a different electrician, a different cleaner will produce a different brief, which produces a different build.

This reference covers on-site labour and hands-on services delivered to homes or other businesses — plumbers, electricians, HVAC, gas engineers, cleaners, gardeners, landscapers, locksmiths, roofers, painters, decorators, pest control, handymen, mobile mechanics, mobile groomers, removals, small building contractors. If the brief's Field 2 is "sells time" and Field 4 is "qualify-then-quote", you're probably in the right place.

If it's not a clean fit (a service business that also sells products from a catalogue, a directory site listing other tradespeople, a charity), **don't force-fit**. Build from the brief alone.

---

## Worked example — Hampshire Heating

### The brief

1. *Hampshire Heating is a domestic plumbing and heating engineer in Southampton, family-run, two engineers, doing boiler installs, bathroom fits, gas safety checks, and 24/7 emergency callouts.*
2. **Mode:** sells time.
3. **Buy trigger:** emergency + planned purchase.
4. **Decision path:** qualify-then-quote.
5. **Work physically looks like:** before/after photos of leaking-boiler-replaced and bathroom-fitted jobs. Gas Safe certs. Engineer in branded van. Worcester Bosch combis after install.
6. **Customers regularly ask to see:** photos of past bathrooms and boiler installs; Gas Safe registration certificate; Google reviews; service area coverage.

### The build that falls out

| Brief signal | Build action | Tool calls |
|---|---|---|
| Field 1 — services list (boiler installs, bathroom fits, gas safety checks, emergency) | Services intent ON; create 4 services | `services_create` ×4, then `intents_update` on the seeded `Services` intent: `toggle_intent: true`, customised `example_phrases` |
| Field 3 — emergency trigger | Emergency callout intent ON (custom_form, separate from Support) | `forms_create` (Name, Phone, "What's the emergency?"), then `intents_create` with `intent_type: "custom_form"` |
| Field 4 — qualify-then-quote | Quote intent ON with 3 questions (What / When / Where) | `questions_create` ×3, then `intents_update` on the seeded `Quote` intent: `toggle_intent: true`, `questions: [ids]`, customised phrases |
| Field 6 — photos of past bathrooms / boiler installs | Project Images intent ON, 6-8 photos | `materials_create_photos_bulk({ photos, intent_id })` (URLs from scraping `/portfolio` or generated in demo mode) |
| Field 6 — Gas Safe registration | Materials intent ON, with the cert as a `display_card` material | `materials_create({ type: "materials", name: "Gas Safe Registered", material_text: "Registration No. 12345..." })`, then `intents_update` on `Materials` intent |
| Field 6 — Google reviews | Testimonials intent ON, seeded from GMB or invented for demo | `import_testimonials_from_gmb` (real client) or `testimonials_update` (demo) |
| Field 6 — service area coverage | Postcode question on the Quote intent OR mentioned in `services_create` descriptions | The "Where" question of the Quote already covers this |
| Field 3 — phone-led emergency | Click-to-call ON | `company_update_widget({ toggle_click_to_call: true })` |
| Field 1 — 24/7 / always reachable | leave `open_hours.sync_click_to_call` OFF so the mobile call button always shows | `company_update_general` (open_hours) |
| Field 1 — Southampton | Currency GBP | `company_update_advanced({ currency: "gbp" })` |
| Field 2 — sells time only, no product catalogue | Products intent **OFF** (the seeded default stays at `toggle_intent: false`) | No tool call needed; the seeded default arrives off |
| Field 6 doesn't include downloadable resources beyond the cert | Specials intent OFF unless brief mentions a current promo | Seeded default stays off |

### Defaults that get applied silently

- `agent_name`: `Alfred` (warm, professional, gender-neutral)
- `intro_message`: First-person, business-name-led — *"Hi 👋 I'm Alfred from Hampshire Heating. Need a quote, an emergency callout, or to ask about our services?"*
- `template`: `template_0`
- `auto_popup`: On, 8s delay
- `pre_greeting_tooltip`: On, text *"🚨 Need someone today?"* (matches emergency framing) or *"👋 Need a quote?"* for non-emergency-led trades
- Brand colour: scraped from homepage; fallback `#FF4304` if scrape fails

### Archetype-specific gotchas

**Gas leak safety language.** If the brief mentions gas work / boiler servicing / heating, the Emergency Callout intent's `response_instructions` should include: *"If the visitor mentions a gas smell, urge them to leave the property immediately and call the National Gas Emergency line on 0800 111 999 BEFORE submitting the form. For other emergencies, push for the form to be filled in fast — collect Name, Phone, and a one-line description."* Don't omit this for any client doing gas work — it's a duty-of-care issue.

**Postcode / service area question on Quote.** If the brief's Field 1 names a specific area (*"Southampton"*, *"Hampshire and Dorset"*, *"North London"*), the "Where" question on Quote intent matters — it routes leads to the right engineer. If Field 1 says *"covering all of [country]"*, the postcode question is less load-bearing but still useful for arrival ETA.

**Don't use `pricing` intent type for trade pricing.** Service-business pricing is too case-specific for an AI to quote reliably (*"it depends on the boiler"*, *"site visit needed"*). Use the qualifying questions on the Quote intent instead — gather info, hand off to a human.

**Sole traders + the call button.** `open_hours.sync_click_to_call` only controls whether the mobile click-to-call icon hides outside open hours — it has no effect on what the bot says (the bot never announces open/closed). For a sole trader who works "whenever," leave `sync_click_to_call` OFF so the call button always shows.

---

## Variation — same archetype, different brief, different build

The shape of the brief drives the build. Here's what changes if you're onboarding **a domestic-only locksmith** instead.

### The brief

1. *KeyCraft Locksmiths is a 24/7 emergency locksmith in Manchester, sole trader, covering domestic lock-outs, lock changes after burglaries, and key cutting at the workshop.*
2. **Mode:** sells time.
3. **Buy trigger:** emergency.
4. **Decision path:** instant (he turns up; pricing is *"£60 callout + parts"* roughly stated on the site).
5. **Work physically looks like:** *Customer locked out at midnight. He turns up, picks the lock, fits a new one if needed. Nothing photogenic.*
6. **Customers regularly ask to see:** *Reviews. Service area coverage. The callout fee.*

### Build that falls out — different from Hampshire Heating

- Project Images intent **OFF** (Field 6 doesn't mention photos; Field 5 explicitly says nothing photogenic).
- Materials intent **OFF** (no documents, no certs customers ask for).
- Quote intent **OFF** (Field 4 is "instant" — no qualifying-then-quoting).
- Custom-form intent ON, "Get a callout" — `forms_create` with Name + Phone + Address, attached to a `custom_form` intent. Matches "instant" decision.
- Emergency callout intent ON — same custom_form pattern but framed for urgency.
- Services intent ON, listing the three things from Field 1.
- Testimonials intent ON.
- Click-to-call ON.
- `open_hours.sync_click_to_call`: off (24/7 — call button always available).

**Notice: Project Images is off and Materials is off — not because of any rule about locksmiths, but because Field 6 of *this* brief doesn't list anything that would go in those intents.** Different locksmith with a high-end clientele who'd want to see photos of installed Banham systems? Their brief Field 6 looks different, and so does the build.

---

## Hybrids and edge cases

- **Service business + small product line** (a locksmith selling key safes, a gardener with a plant nursery). Build the primary service-business shape, then add Products for the side line. Layer it small — products shouldn't dominate.
- **Service business + visual portfolio** (landscapers, decorators, kitchen fitters, builders). The brief's Field 5 will be rich; Field 6 will name the gallery. Project Images is the centrepiece — 8-12 photos minimum, mix before/after with finished shots.
- **Service business + commercial-only** (office cleaners, contract grounds maintenance). Field 1 says B2B; example_phrases on Quote should lean *"we need an office cleaner"*, *"tender"*, *"schedule"* — not B2C.
- **Service business + national chain / multi-engineer**. Field 1 mentions multiple regions; the postcode question on Quote is doing routing work — the operator should confirm whether that routing happens via Zapier downstream (it usually does, via the `lead_created` webhook).

If the brief is genuinely a service business hybrid with something else, build from the brief — don't try to merge two reference files.

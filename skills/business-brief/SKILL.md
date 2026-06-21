---
description: First step before any Capture AI onboarding or demo build — produce a written six-field brief about the actual business, get the operator's confirmation, then drive every later configuration decision from it. Read this skill any time the user asks you to onboard a client, build a demo bot, set up a chatbot, do a fresh build, or otherwise configure Capture AI from a blank slate. The brief must exist before any preset is loaded and before any tool call is made. Also read this skill at the END of every build, to walk the brief↔build verification line by line before claiming done.
audience: both
---

# Business Brief — The Entry Point

You are about to configure Capture AI for a business. **Stop. Don't load any archetype preset yet.**

Pattern-matching from the industry name to a feature checklist is how the agent gets things wrong. A "plumber" template suggests brochures. A "restaurant" template skips Materials. A "law firm" template forgets emergency-out-of-hours arrangements. The fix isn't a smarter template — it's reasoning about *this specific business* before reaching for any feature.

This skill produces a **business brief** — a short written summary of the actual business — that becomes the constant reference for every later decision and the end-of-build verification.

## When this skill must run

Always, before any of:
- A real-client onboarding (the operator gave you a website URL, or said "onboard X")
- A demo bot build (`demo_create` was called, or the operator asked for a demo for industry X)
- A "fresh start" / `company_reset_chatbot` rebuild

**Do not load `references/<archetype>.md` until the brief exists and the operator has confirmed it.** Archetype references are *consequences* of the brief, not starting points.

## The six fields

Produce these as visible chat output. All six are mandatory — no skipping.

### 1. One-sentence description (free text)

Who they are, where they operate, what they actually do. If you can't write this in one sentence, you don't understand the business yet — read the website, read the brief from `demo_create`'s `industry` argument, or ask one targeted question.

> *"Hampshire Heating is a domestic plumbing and heating engineer in Southampton, doing boiler installs, bathroom fits, gas safety checks, and 24/7 emergency callouts."*

> *"Sukhumvit Spice is a mid-priced Thai restaurant in central London with a private dining room used for events and corporate lunches."*

> *"Fielding & Marsh is a high-street law firm in Leeds covering family, conveyancing, and wills/probate for individuals."*

### 2. Mode (structured)

Pick one: **sells time** / **sells products** / **sells both**.

- *Sells time* — service businesses, professional services, agencies, coaches, contractors. The "thing for sale" is hours of human labour or expertise.
- *Sells products* — e-commerce, retail, restaurants (the meal is the product), product brands. The "thing for sale" is a SKU.
- *Sells both* — a plumber who also sells key safes; a salon that retails hair products; a coach with a course catalogue. Treat as primary mode + secondary, named explicitly.

This single field rules out half the feature surface. Time-only → no Products intent. Products-only → no Quote intent (unless B2B/wholesale).

### 3. Buy trigger (structured)

Pick one or two: **emergency** / **planned purchase** / **scheduled service** / **browse-and-buy** / **consultation needed**.

- *Emergency* — burst pipe, locked out, gas leak, IT outage. Phone-led, urgency framing matters.
- *Planned purchase* — kitchen refit, new boiler, big-ticket retail. Considered, comparison-shopping.
- *Scheduled service* — annual gas safety check, regular cleaning slot, recurring delivery.
- *Browse-and-buy* — clothing, books, tickets, takeaway, restaurant booking. Visitor knows roughly what they want.
- *Consultation needed* — legal advice, accounting, therapy, custom builds. Discovery happens before commitment.

Drives: emergency callout intent, click-to-call urgency, auto-popup aggressiveness, intro message tone.

### 4. Decision path (structured)

Pick one: **instant** / **qualify-then-quote** / **consult-then-proposal** / **self-serve checkout**.

- *Instant* — visitor calls or books, no discovery needed. (Restaurant booking, takeaway, simple service callout with fixed prices.)
- *Qualify-then-quote* — visitor describes the job, business gathers info, quotes back. (Most trades, most agencies.)
- *Consult-then-proposal* — discovery meeting first, written proposal back. (Most professional services, complex B2B.)
- *Self-serve checkout* — visitor adds to cart and pays. (E-commerce.)

Drives: Quote intent vs Custom-form intent vs no contact form, what questions to attach, whether the bot owns the close or hands off.

### 5. What the work physically looks like (free text)

What does a finished job, transaction, or service delivery actually look like? Anything visual? Anything documentary? This is the field that decides whether Project Images makes sense.

> *Hampshire Heating:* "Before: a leaking 1980s combi boiler. After: a fitted Worcester Bosch with re-routed pipework. They photograph every install and every bathroom they fit."

> *Sukhumvit Spice:* "Plates of food, the dining room dressed for an event, the kitchen at service. They have a styled menu PDF and a dedicated events brochure."

> *Fielding & Marsh:* "Signed contracts, letters of advice, completion statements. Nothing visual on the public site beyond partner headshots and the office exterior."

### 6. What customers regularly ask to see (free text — MANDATORY)

This is the load-bearing field. **Phrase it positively** — what do customers ask for, not what the business "doesn't have".

The reason this is positive, not negative: any "what they don't have" question invites stereotyping ("plumbers don't have brochures, restaurants don't have downloads"). Both stereotypes are wrong as often as they're right. (Plumbers absolutely have Gas Safe certificates customers ask for. Restaurants absolutely have menus, wine lists, allergen sheets, dietary info, set-menu PDFs, kids' menus, event packages.) Phrasing the question positively forces specific, customer-facing thinking.

> *Hampshire Heating:* "Photos of past bathroom installs and boiler replacements. Their Gas Safe registration certificate. Google reviews."

> *Sukhumvit Spice:* "The à la carte menu. The set-menu PDF. The wine list. The allergen / dietary info sheet. The private dining brochure for events. Photos of the food. Google review score."

> *Fielding & Marsh:* "Partner profiles. Recent case studies (anonymised). Their Law Society membership. Reviews from past clients. The fee structure for conveyancing."

The list this field produces is the **direct input** to the Materials / Project Images / Testimonials / Services decision. If something appears here, it almost certainly maps to a Capture AI feature. If something *doesn't* appear here, don't add it.

## After producing the brief

1. **Show it to the operator.** Bullet-formatted. All six fields visible.
2. **Wait for explicit confirmation** — *"go ahead"*, *"yes"*, *"build it"*. If they push back on any field, fix and re-show.
3. **Classify archetype as a consequence.** Look at modes 2-4 and Field 5. Pick the closest reference:
   - Mode = sells time, trigger = emergency or scheduled, path = qualify-then-quote → `references/service-business.md`
   - Mode = sells products, path = self-serve checkout → `references/ecommerce-store.md`
   - Mode = sells time, trigger = consultation, path = consult-then-proposal → `references/professional-services.md`
   - Mode = sells time, work-product = creative deliverables, path = consult-then-proposal → `references/agency.md`
   - **None of the above** — proceed directly from the brief without loading a reference. The brief is sufficient on its own; references are illustrative aids, not gates. Don't force-fit.
4. **Hand off** — to `onboarding-flow` (real client, has website to scrape) or `demo-mode` (no website, photos must be generated).

The reference, if one is loaded, is read **as a worked example** — *"here's how a brief like this turned into a build"* — not as a template to fill in. Your job is to produce the same shape of mapping for the actual business in front of you.

## End-of-build verification (read this skill again at the end)

Before claiming the build is done, emit a verification block. Format:

```
## Verification — does the build match the brief?

You said: [Field 1 verbatim]

I built:
- [tool call / config change] — matches "[phrase from the brief]"
- [tool call / config change] — matches "[phrase from the brief]"
- [tool call / config change] — matches "[phrase from the brief]"
- ...

Things from the brief I did NOT cover:
- [anything in the brief that has no corresponding build line, or a sentence saying "everything covered"]

Things I built with no brief justification:
- [anything I configured that doesn't trace back to the brief — should usually be empty]
```

Every line of the build needs a phrase-from-the-brief justification. If something has no justification, it shouldn't be there. If something in the brief has no build line, you missed something.

This is harder for the agent to skip than a buried "remember to verify" rule, because the verification format is structurally tied to the brief — without the brief the verification can't be written, and without a complete verification the operator sees an obvious gap.

## Worked examples

### Plumber (service-business)

**Brief:**
1. *Hampshire Heating is a domestic plumbing and heating engineer in Southampton, doing boiler installs, bathroom fits, gas safety checks, and 24/7 emergency callouts.*
2. Mode: **sells time**.
3. Buy trigger: **emergency** + **planned purchase**.
4. Decision path: **qualify-then-quote**.
5. Work looks like: *Before/after photos of leaking-boiler-replaced, bathroom-fitted, radiator-installed jobs. Gas Safe certs. Engineer in branded van.*
6. Customers ask to see: *Photos of past bathrooms and boiler installs. Gas Safe registration. Google reviews. Service area coverage.*

**Build that falls out:**
- Quote intent ON, with What/When/Where qualifying questions — matches "qualify-then-quote".
- Emergency callout intent ON (custom_form) — matches "emergency" trigger.
- Services intent ON, listing boiler installs / bathroom fits / gas safety checks — matches Field 1.
- Project Images intent ON, 6+ generated before/after photos — matches Field 6 "photos of past bathrooms and boiler installs".
- Materials intent ON, with the Gas Safe cert as a downloadable card — matches Field 6 "Gas Safe registration".
- Testimonials intent ON, with 6 invented reviews — matches Field 6 "Google reviews".
- Click-to-call ON — matches "phone is the trade's primary channel" implied by emergency trigger.
- `open_hours.sync_click_to_call` OFF + 24/7 `regular_hours` — matches "24/7 emergency callouts" (so the mobile call button always shows).
- Currency GBP — matches "Southampton".
- Products intent OFF — Field 2 says sells time only.

Notice: **Materials is on**, because Field 6 lists a specific document customers ask for (the Gas Safe cert). Not because of any rule about whether plumbers "do" materials.

### Restaurant

**Brief:**
1. *Sukhumvit Spice is a mid-priced Thai restaurant in central London with a private dining room used for events and corporate lunches.*
2. Mode: **sells products** (the meal). Secondary: sells time (the event-hire dining room).
3. Buy trigger: **browse-and-buy** (booking) + **planned purchase** (event hire).
4. Decision path: **instant** (table booking) + **qualify-then-quote** (event hire).
5. Work looks like: *Plated food. Dining-room-dressed-for-events shots. Styled menu PDF. Events brochure.*
6. Customers ask to see: *À la carte menu. Set-menu PDF. Wine list. Allergen / dietary info sheet. Private dining events brochure. Photos of the food. Google review score.*

**Build that falls out:**
- Materials intent ON, multiple cards — matches Field 6 *"menu, wine list, allergen sheet, events brochure"*. **Critical: this is right because Field 6 says so, not because of any "restaurants need Materials" rule.**
- Project Images intent ON, food and dining-room photos — matches Field 5.
- Custom-form intent ON, "Book a table" with date/party-size/dietary — matches "instant" decision path.
- Custom-form intent ON, "Event enquiry" — matches "qualify-then-quote" for events.
- Testimonials intent ON, invented Google-style reviews — matches "Google review score".
- Click-to-call ON — matches restaurant booking norms.
- `open_hours.regular_hours` set to the restaurant's hours + `reporting_timezone`, `sync_click_to_call` ON — matches restaurant opening hours (call button hidden after close).
- Currency GBP — matches "central London".
- Quote intent OFF — bookings are instant, not qualified-and-quoted.
- Emergency callout intent OFF — Field 3 has no emergency.

### Law firm

**Brief:**
1. *Fielding & Marsh is a high-street law firm in Leeds covering family, conveyancing, and wills/probate for individuals.*
2. Mode: **sells time**.
3. Buy trigger: **consultation needed**.
4. Decision path: **consult-then-proposal**.
5. Work looks like: *Signed contracts. Letters of advice. Completion statements. Office exterior. Partner headshots. No client work is photographable.*
6. Customers ask to see: *Partner profiles. Anonymised case studies. Law Society membership. Conveyancing fee structure. Reviews.*

**Build that falls out:**
- Custom-form intent ON, "Book a consultation" — matches "consult-then-proposal".
- Services intent ON, listing family / conveyancing / wills — matches Field 1.
- Materials intent ON, with the conveyancing fee structure PDF and Law Society cert — matches Field 6.
- Project Images intent OFF — Field 5 explicitly says nothing photographable. **Notice: this isn't "law firms don't get photos", it's "this law firm's work isn't visual per the brief". A property-development law firm with photogenic deals might be different.**
- Testimonials intent ON, invented client reviews — matches Field 6.
- Quote intent OFF — legal pricing is too case-specific; consultation comes first.
- Click-to-call ON — solicitors are phone-friendly.
- `open_hours.regular_hours` set to office hours + `reporting_timezone`, `sync_click_to_call` ON — office hours.
- Currency GBP — matches "Leeds".
- Products intent OFF — Field 2 says sells time only.
- Emergency callout intent OFF — Field 3 is "consultation needed", no urgency.

## What this skill replaces

Old guidance in `references/service-business.md` had sections like *"Common pitfalls: don't enable Materials, plumbers don't have brochures"*. That guidance is now wrong-shaped. The brief makes those decisions case-by-case, not by archetype. The references shrink to worked examples and archetype-specific gotchas (gas-leak safety language, postcode question for service areas, etc.) — they don't carry feature on/off rules anymore.

If a future agent asks "should I enable Materials for this client?", the answer is always: "what does Field 6 of the brief say?"

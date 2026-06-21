---
description: Reference for the 12 intent types in Capture AI — what each does for the visitor, when to pick it, what entities it links to, and the most common mistakes. Read this skill any time you need to pick an `intent_type` for `intents_create`, or when the user describes a chatbot behaviour and you need to match it to a type.
audience: both
---

# Intent Types — When to Use Each

Every intent has a `intent_type` that determines what happens when the chatbot matches it. Pick wrong and the visitor experience breaks. The 12 types are split into two groups by how the platform treats them:

## Two groups: creatable vs singleton-default

**Creatable types (you can have many of these per company):**
- `custom_form` — a form-based intent. Each links to its own form.
- `materials` — a card/gallery intent. Each links to its own material list.
- `questions` — a Q&A flow. Each links to its own questions.
- `suggestions` — a follow-up suggestion card. Each links to its own suggestion.

These are the only four types where `intents_create` works. They mirror the dashboard's "create new intent" UI exactly.

**Singleton-default types (exactly one per company, seeded at signup):**
- `services` — links to all services on the account.
- `testimonials` — links to the singleton TestimonialsConfig.
- `projects` — links to materials of `type: project`.
- `products` — links to all products on the account.
- `specials` — links to a material of `type: specials`.
- `quote` — Capture AI's built-in lead-capture flow.
- `support` — built-in support flow.
- `pricing` — built-in pricing intent.

For these eight, every company has **exactly one** seeded by `setup-bot` on signup, and **the platform only ever lets you have one**. The backend rejects `intents_create` calls for these types with a 409 — your only path is `intents_update` on the existing default to activate it and customise the copy. They also can't be deleted (`intents_delete` is rejected); use `intents_update` with `toggle_intent: false` to deactivate.

If `intents_list` shows you a default of these types and the brief calls for that behaviour, **always update the existing one** — never create a parallel.

---

## `custom_form`
**Visitor sees:** an inline form with fields you defined (name, email, phone, message, etc.). On submit, a lead is created.

**Use when:** the customer says any of "speak to a human", "request a callback", "contact us", "book a consultation", "free quote estimate" — anything that's structured contact-info capture.

**Links to:** a `form` (required). Optional: questions to ask before showing the form.

**Required setup order:** create the form first → create the intent with `intent_type: "custom_form"` and `form: <form_id>`.

**Common mistake:** picking `support` instead. `support` is a built-in handoff flow, not a form. If the customer wants visitor info collected via fields, it's `custom_form`.

---

## `quote`
**Visitor sees:** a sequence of qualifying questions (one at a time), then a summary, then a lead is created.

**Use when:** the customer wants to estimate jobs, qualify visitors, or build a structured pricing pipeline. "Get a quote", "request an estimate", "price my project".

**Links to:** questions (multiple). Optionally a form for final contact details.

**Required setup order:** create each question (standalone) → create the intent with `intent_type: "quote"` and `questions: [ids]`. Or create the intent first and use `intents_attach_question` per question.

**Common mistake:** trying to use `custom_form` for quotes. Use `quote` when the flow is a series of qualifying questions; use `custom_form` when it's a one-shot form submission.

**Don't repurpose `quote` for non-pricing intents.** Quote is specifically the price/estimate capture flow. A table reservation, appointment, callback, or "register interest" is NOT a quote — don't rename its `button_text` to "Book a Table" etc. and reuse it. Leave `quote` for pricing and build a purpose-fit intent for the other need (see below).

**Booking / reservation / appointment asks:** first check whether the business already runs its own booking flow — a "Book a table" / "Reserve" / "Book now" link or embedded widget on the site (OpenTable, eRestaurants, Calendly, etc.). If it does, the right setup is a `suggestions` intent that points visitors to that link in markdown (`[Book here](URL)`), NOT a `custom_form` (and definitely not a repurposed `quote`) — duplicating a flow the business already operates fragments their bookings. Only build a `custom_form` booking intent when there's no existing destination to send people to.

---

## `pricing`
**Visitor sees:** the chatbot answers a price question conversationally, using `response_instructions` you've set on the intent.

**Use when:** the customer wants the chatbot to handle simple "how much does X cost" questions with a stock answer or general guidance, NOT a structured estimate.

**Links to:** nothing. All the behaviour comes from `response_instructions`.

**Required setup order:** just create the intent with `intent_type: "pricing"` and a clear `response_instructions` field.

**Common mistake:** using `pricing` when the customer actually wants qualifying questions and a quote. If they want a back-and-forth, use `quote`. `pricing` is for one-shot answers.

---

## `services`
**Visitor sees:** a selectable list of the company's services. Pick one → see its message, buttons, and any custom buttons.

**Use when:** the customer wants to show what they offer. "Browse services", "what do you do", "what services do you offer".

**Links to:** the `services` you create separately via `services_create`. The intent itself doesn't store service IDs — it just triggers display of all active services.

**Required setup order:** create services (each via `services_create`) → create the intent with `intent_type: "services"`. Set `toggle_service: true` on services you want shown.

**Common mistake:** thinking you need to link services to the intent. You don't — the `services` intent type displays ALL active services automatically.

---

## `materials`
**Visitor sees:** a horizontal carousel of material cards (PDFs with download buttons, image cards, info cards).

**Use when:** Field 6 of the business brief lists specific documents, certifications, info sheets, price lists, menus, allergen sheets, fee structures, set-menu PDFs, partner profiles, process write-ups, or similar things that customers regularly ask to see. **The decision is driven by the brief's Field 6, not by the industry.** A plumber whose brief lists their Gas Safe cert needs Materials. A restaurant whose brief lists menus and a wine list needs Materials. A law firm whose brief lists a fee structure needs Materials. A locksmith whose brief lists nothing of the sort doesn't.

**Don't reach for this intent type from the industry name** — *"agencies have brochures"*, *"plumbers don't have downloads"* — both stereotypes. Read Field 6.

**Links to:** materials with `type: "materials"` (or `type: "showcase"` / `display_card`).

**Required setup order:** create each material → create the intent with `intent_type: "materials"` and `materials: [ids]`.

**Common mistake:** using `materials` for project/portfolio displays. Use the `projects` intent type (with materials of `type: "project"`) for portfolios — the visual layout is different.

---

## `projects`
**Visitor sees:** a full-bleed photo carousel with location/date overlays — designed for portfolios, case studies, past work.

**Use when:** the customer wants to showcase past projects, completed work, case studies, photos with descriptions.

**Links to:** materials with `type: "project"`.

**Required setup order:** create each material with `type: "project"` → create the intent with `intent_type: "projects"` and `materials: [ids]`.

**Common mistake:** creating `materials` of type `materials` instead of type `project`. Without the right material type, the layout falls back to a regular materials carousel.

---

## `specials`
**Visitor sees:** a card highlighting a promotional offer (Black Friday, seasonal discount, limited-time deal).

**Use when:** the customer wants to surface a specific offer.

**Links to:** materials with `type: "specials"`.

**Required setup order:** create a material with `type: "specials"` → create the intent with `intent_type: "specials"` and `materials: [id]`. Optionally update `pre_greeting_text` on the widget so visitors see the offer before they even open the chat.

**Common mistake:** none unique to this type — same pattern as materials.

---

## `products`
**Visitor sees:** a natural-language product search. The visitor types what they want; the chatbot returns matching product cards with images, prices, and links.

**Use when:** the customer has a product catalogue and wants visitors to find products by typing.

**Links to:** the company's products (created standalone via `products_create`). The intent itself doesn't list product IDs — it triggers semantic search at chat time.

**Required setup order:** create each product (with name, url, description, tags, image, ai_guidance) → create the intent with `intent_type: "products"`.

**Common mistake:** trying to link products to the intent. You don't — `products` intent triggers `products_search` at runtime.

---

## `testimonials`
**Visitor sees:** a vertical stack of up to 3 testimonial cards (reviewer name + comment).

**Use when:** the customer wants social proof when visitors ask about reviews/credibility.

**Links to:** the singleton TestimonialsConfig (managed via `testimonials_get` / `testimonials_update`). There's NO separate "testimonials list" entity — the array of testimonials lives inside the config.

**Required setup order:** call `testimonials_update` with the array of `{name, comment}` items, plus the `toggle_intent` and `example_phrases` for the intent itself. (The testimonials config IS the intent for this type.) No `intents_create` needed.

**Common mistake:** trying to create individual testimonial entities, or creating a separate `testimonials` intent. Both are wrong. Testimonials are unique — there's one config row that combines the testimonial data and the intent settings.

---

## `suggestions`
**Visitor sees:** the chatbot replies to their message with a scripted line — the suggestion's `text`, which the AI may lightly rewrite to fit the conversation (steer this with the suggestion's `ai_instructions`). It can ask one or more qualifying questions first. No form, no lead capture. (The suggestion `buttons` / `multiple_choice` fields are obsolete legacy and aren't rendered — ignore them.)

**Use when:** you want a specific kind of visitor message to get a specific, mostly-fixed response. Two common shapes: (a) **point them somewhere** — "to book, use [Book here](URL)"; (b) **deliver a set line** — a refusal/policy statement, an FYI, a "we don't offer X". If the wording must be exact (legally sensitive, etc.), say so in the suggestion's `ai_instructions` (e.g. "Reply with this text verbatim — do not reword, soften, or add to it").

**How it actually fires (important):** a `suggestions` intent is triggered the same way every other intent is — the **visitor's message is classified to it** (immediate-intent matching). It is NOT a card that auto-appends after some other flow finishes. There is no "after the quote completes, show a follow-up suggestion" chaining — that behaviour does not exist. If you want the bot to suggest booking a call after a quote, the quote flow itself has to say it; a `suggestions` intent only triggers when the visitor says something that matches *it*.

**Pointer suggestions must carry the real URL.** When the suggestion's job is to send the visitor somewhere (book a table, order online, an external form), the destination URL MUST be inside the suggestion's `text` as a markdown link — `[Book a table](https://the-real-booking-url)`. The `buttons` / `alt_buttons` / `multiple_choice` fields are obsolete and NOT rendered, so a URL placed there is invisible to the visitor. Get the real URL first — scrape the booking / order / contact page and look for the OpenTable / ResDiary / Quandoo / Calendly / order-online link. A suggestion that names a destination but has no clickable link is a dead end — and because the visitor's message is *classified to this intent*, it intercepts and replaces the knowledge-base answer that might otherwise have linked the destination. If you can't find the real URL, don't create the pointer suggestion: leave the query to the knowledge base, or flag it for the operator.

**Links to:** a single `suggestion` entity (created via `suggestions_create`), referenced by the intent's `suggestion` field.

**Required setup order:** create the suggestion → create the intent with `intent_type: "suggestions"` and `suggestion: <suggestion_id>`.

**Common mistake:** thinking the `suggestion` field works on any intent type. The chatbot only fetches/presents a suggestion when the matched intent's own `intent_type` is `suggestions` (the engine attaches the suggestion tool only for that type). Setting `suggestion` on a `custom_form`, `quote`, `services`, etc. intent does nothing at chat time — it will never be shown. Switching a `custom_form` whose only job is to deliver a message (no fields needed) over to a `suggestions` intent is a legitimate and common move — but it's because the suggestion *becomes the matched intent's response*, not because it "attaches" to the form.

---

## `questions`
**Visitor sees:** a sequence of questions, but with no quote/lead at the end — just answers logged.

**Use when:** rare. Almost always the customer wants `quote` instead (which creates a lead at the end). Use `questions` only if the customer specifically wants qualifying questions with no lead capture.

**Links to:** questions (multiple). Same setup as `quote`.

**Common mistake:** picking this when the customer wants a lead. Use `quote` if a lead should be created at the end of the question flow.

---

## `support`
**Visitor sees:** a built-in handoff flow (the specifics depend on the company's plan and integrations).

**Use when:** the customer specifically wants Capture AI's built-in support routing, not a custom form.

**Links to:** the built-in handoff config — you don't typically link other entities.

**Common mistake:** picking `support` when the customer wants "let people contact us." Almost always they want `custom_form` — a form you can name "Contact us" or "Speak to a human" with the fields they care about. Default to `custom_form` unless they explicitly mention "Capture AI's support flow".

---

## Quick decision table

| The customer wants… | Type |
|---|---|
| Capture contact details on demand | `custom_form` |
| Multi-step pricing/estimate flow | `quote` |
| One-shot answer to "how much?" | `pricing` |
| Show service offerings | `services` |
| Show specific documents / certs / info sheets the brief Field 6 lists | `materials` |
| Show portfolio / past work | `projects` |
| Surface a promotion | `specials` |
| Help visitors find a product | `products` |
| Show reviews | `testimonials` |
| Reply to a matching query with a scripted line / point to a link — no form | `suggestions` |
| Qualify without lead capture (rare) | `questions` |
| Built-in support routing (rare) | `support` |

---
description: The Capture AI mental model — how the company-level settings, intents, and linked entities (questions, forms, materials, suggestions) fit together. Read this when the user asks "how does this work" or seems confused about the relationship between concepts. Also read before configuring anything for the first time in a session.
audience: both
---

# How Capture AI Fits Together

Three layers, top to bottom.

```
┌──────────────────────────────────────────────────────────────────┐
│  COMPANY                                                         │
│  brand colour, agent name (e.g. "Ava"), intro message, widget   │
│  title, auto-popup behaviour, pre-greeting tooltip              │
└──────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────────┐
│  INTENTS                                                         │
│  the menu of things visitors can do                              │
│  each intent has a TYPE that determines its flow                 │
│  e.g. Get a Quote (quote), Speak to a Human (custom_form),       │
│       Browse Services (services), See Past Work (projects)       │
└──────────────────────────────────────────────────────────────────┘
                  ┌───────┬───────┴────┬────────┬──────────┐
                  ▼       ▼            ▼        ▼          ▼
              QUESTIONS  FORMS    MATERIALS  SUGGESTIONS  (built-in
              what to    structured what to  what to show  flows for
              ask        contact   display    after        quote /
              visitors   forms     (PDFs,                   support /
                                    images,                 pricing /
                                    cards)                  testimonials
                                                            etc.)
```

## The four facts that matter

**1. Intents are the routing hub.** When a visitor types something, the chatbot tries to match it to an intent. If matched, it runs that intent's flow. You configure 95% of customer requests by creating or modifying intents.

**2. Each intent has a `type` that decides what happens.** A `custom_form` intent shows a form. A `services` intent shows a list of services. A `materials` intent shows a carousel of cards. Picking the right type IS the job — see the **`intent-types`** skill.

**3. Linked entities wrap an intent.** Most intents need other things linked to them:
- Questions to ask the visitor → `intent.questions: [ids]`
- A form to display → `intent.form: id`
- Materials/cards to show → `intent.materials: [ids]`
- A scripted reply for a `suggestions` intent → `intent.suggestion: id` (only takes effect when the intent's own type is `suggestions`)

These linked entities are **reusable** — the same form can be linked to multiple intents; the same suggestion can back multiple `suggestions` intents.

**4. Order of creation matters.** Always create the dependencies first, then the intent that links them:

| Linking… | Order |
|---|---|
| A form to a `custom_form` intent | Create form → create intent with `form: <form_id>` |
| Materials to a `materials`/`projects`/`specials` intent | Create each material → create intent with `materials: [ids]` |
| A suggestion to a `suggestions` intent | Create suggestion → create intent with `intent_type: "suggestions"` and `suggestion: <suggestion_id>` |
| Questions to an intent | Create the intent first → create each question standalone → call `intents_attach_question` for each |

> **Why questions are different:** questions are created with no intent reference — they're standalone, reusable. Use the `intents_attach_question` tool (or include their IDs in `intents_create`/`intents_update`) to wire them up.

## Things that are NOT linked to intents

- **Products** — standalone catalogue. The `products` intent type searches the catalogue at chat time (the runtime `search_company_products` tool) to recommend matches.
- **Knowledge base** — standalone URL/file content. The chatbot DOES use it to answer freeform visitor questions: the live agent always has a KB search tool mounted and is instructed to search it before saying it lacks an answer (capped at a few lookups per conversation). Index the content customers will ask about.
- **Testimonials** — a single config row per company. The `testimonials` intent type displays from this single config; you don't create individual testimonial entities.

## When the customer says something, translate it

| Customer says… | Configure… |
|---|---|
| "When customers ask X, do Y" | An intent — pick the type that matches Y |
| "Capture name and email when they ask Y" | A form + a `custom_form` intent linked to it |
| "Ask qualifying questions before showing pricing" | Standalone questions + a `quote` (or `pricing`) intent attached to them |
| "Show our portfolio" | Materials with `type: project` + a `projects` intent linked to them |
| "Add a Black Friday offer" | A material with `type: specials` + a `specials` intent |
| "Change the chatbot's name and welcome" | `company_update_widget({agent_name, intro_message})` |
| "Make my brand colour blue" | `company_update_general({brand_colour})` |

If the request is ambiguous, ask one clarifying question. Don't guess and create.

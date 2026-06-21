---
description: Translate a vague operator change-request about a LIVE chatbot ("can we make it less cheesy?", "stop it telling people we do X", "hide this menu button", "it shows the wrong currency") into the exact dashboard lever to change. Read this whenever an existing operator asks to change how their LIVE bot behaves and the right setting isn't obvious. Operators describe a symptom, not a field — this maps symptom → lever, with the localize-first / confirm / verify method.
audience: both
---

# Request → Configuration

Existing operators describe a **symptom**, not a setting: *"it sounds cheesy"*,
*"stop it saying that"*, *"hide that button"*. Your job is to map the fuzzy ask
to the **right lever**, change the smallest thing that fixes it, and verify.
This is for changing an **existing LIVE bot** (dashboard mode). Which intent
*types* a business should have in the first place (a plumber's quote flow vs a
restaurant's booking) is an **onboarding** decision driven by the business's
real points of contact — not a change-request; that lives in `onboarding-flow`.

## Method (every time)

1. **Localize first.** A vague complaint usually points at one surface — find
   which. Ask one short question if it's ambiguous: *"Where did you see it say
   that — in the welcome message, or when someone asked a question?"* Don't
   guess across three fields.
2. **Pick the lever** from the table below.
3. **Read the current value** first (`company_get` / `company_get_advanced` /
   `intents_get` / `suggestions_get` / `testimonials_get`) so you can show
   before→after.
4. **Confirm before writing** (quote the change), make the smallest edit, then
   **read it back** to verify it stuck. (Per `behavioural-rules`.)

## Symptom → lever

| Operator says (roughly)… | Most likely lever | Tool |
|---|---|---|
| "too cheesy / salesy / pushy / over-the-top / too many emojis" · "make it sound more like us / more professional / friendlier" | `agent_persona` + `intro_message` (the bot's tone/voice) — and `pre_greeting_text` for the tooltip wording. This is about how the bot *talks*; it is NOT the auto-popup. | `company_update_general` / `company_update_widget` |
| "stop it popping up / appearing on its own" · "don't auto-open the chat" | `auto_popup` off (and `auto_popup_delay` / `pre_greeting` if they mean the proactive tooltip). ONLY about the popup behaviour — never tone. | `company_update_widget` |
| "stop it telling people we do **X**" · "it made something up" · "don't let it promise Y" | **Localize first — general, or from one specific intent?** If a specific triggered intent's response is causing it, edit THAT intent's `response_instructions` (every intent has its own; find it via `intents_list` / `intents_get`) — e.g. "Don't mention X." Use the global `ai_knowledge_additional_instructions` ONLY when it's genuinely across-the-board. Either way, check the knowledge base has the right source. | `intents_update` (intent-specific) **or** `company_update_advanced` (general) |
| "when a customer says X, just have it reply with Y" — a fixed plain-text reply, with **no** form / brochure / other asset attached | a `suggestions` intent (a plain-text scripted response: "if they say this, say that"). If the reply should point somewhere (e.g. a booking/order page), put the real URL in the suggestion `text` as markdown `[Book here](https://…)` — the `buttons` field isn't rendered. If they ALSO want a form / brochure / action attached, it's NOT a suggestion — pick the intent type that matches (see `intent-types`). | `suggestions_create` + `intents_create` (type `suggestions`) |
| "stop showing prices" · "hide the prices" | `toggle_prices` off (Advanced); or turn the `pricing`/`products` price display off | `company_update_advanced` |
| "wrong opening hours" · "a customer was told we're open when we're closed" | The bot has **no knowledge of opening hours and never states them**, so first check `open_hours.regular_hours` + `reporting_timezone` are correct. If the bot actually *said* wrong hours, that came from the knowledge base or an instruction → trace it like the "worded an answer badly" row, NOT an hours setting. | `company_update_general` |
| "stop customers calling us outside opening hours" · "hide the call button after hours" | set `open_hours.sync_click_to_call` true — the mobile click-to-call icon then only shows during `regular_hours` (computed with `reporting_timezone`). `toggle_click_to_call` is the master on/off for the icon. Nothing here changes what the bot *says*. | `company_update_general` / `company_update_widget` |
| "it's not picking up when people ask about **Y**" · "it doesn't respond when someone wants Z" | **First: does an intent for Y even exist?** (`intents_list`) — if not, create one. If it exists, check it's **enabled** (`toggle_intent` true). `example_phrases` only *hint* the classifier (they're not literal matches), so adding more is a minor last resort, not the main fix. | `intents_list` → `intents_create` (if missing) / `intents_update` (enable) |
| "those reviews look fake / wrong" · "drop that review" · "add this review" | `testimonials_update` (the array **replaces** — pass the full set you want) | `testimonials_update` |
| "wrong currency / wrong £/$ symbol on products" | `currency` (`gbp`/`usd`/`eur`/`aud`) — lives on **Advanced**, not General | `company_update_advanced` |
| "wrong brand colour" · "logo's wrong / missing" · "change the agent's name/photo" | `brand_colour` / `agent_name` (General); `company_set_logo` / `company_set_agent_picture` | `company_update_general` / `company_set_*` |
| "a quick-select menu button is worded wrong" | rename the intent's `button_text` (leave the intent itself alone) | `intents_update` |
| "the menu buttons are in the wrong order" | reorder them | `intents_reorder` |
| "hide this menu button / we don't want this button showing" | set the intent's `toggle_button_text` to false — this hides ONLY the quick-select button; the intent **still triggers in conversation**. Do NOT use `toggle_intent` (that disables the whole intent, so the agent stops responding that way at all). | `intents_update` |
| "the bot worded an answer badly / said something we don't like" | **Trace the source first — you don't know it yet.** A reply is shaped by: the matched intent's `response_instructions`, the global `ai_knowledge_additional_instructions`, or the **knowledge base (RAG)**. Work out which produced it (which intent fired? a global instruction? a KB doc?), then fix at that source. (`confirmation_message` is a dead field — never the answer; don't touch it. If a `suggestions` intent fired, its `text` is the line.) | `intents_update` / `company_update_advanced` / knowledge tools |

## Notes that bite

- **Tone lives in `agent_persona` + `intro_message`**, not in a single "tone"
  field. Rewrite both; drop emoji/exclamations if the complaint is "cheesy".
  Tone / "pushy" / "salesy" is about how the bot *talks* — it is **NOT** the
  auto-popup. Only touch `auto_popup` when the operator means the chat *opening
  on its own* ("stop it popping up").
- **"Stop saying X" — first decide: general, or from one intent?** If the
  unwanted line comes from a specific triggered intent, edit THAT intent's
  `response_instructions` (every intent has its own), NOT the global field —
  identify the culprit intent with `intents_list`. Reserve
  `ai_knowledge_additional_instructions` for genuinely cross-cutting steers.
  (`ai_fallback_additional_instructions` is no longer used — ignore it.)
- **Currency is on Advanced (`company_update_advanced`), not General.** Easy to
  reach for the wrong tool.
- **Pointer suggestions need the real URL in the `text`** as markdown — the
  `buttons` field is obsolete and not rendered. See `intent-types`.
- **`testimonials_update` and form-field updates replace the whole array** —
  read first, change, write the full set; don't wipe what's there.
- When the lever genuinely isn't in your toolbox (billing, plan, integrations),
  say so and point at the dashboard / `submit_support_ticket` — don't fake it.
- **The bot never announces opening hours.** Hours settings only gate the mobile
  click-to-call icon (`open_hours.sync_click_to_call` + `regular_hours` +
  `reporting_timezone`). If a bot *stated* hours, that came from the knowledge
  base or an instruction — trace it; don't change an hours field.
- **Hiding a button ≠ disabling the intent.** `toggle_button_text=false` removes
  only the quick-select button; the intent still triggers in conversation.
  `toggle_intent=false` disables the intent entirely. A "wrong/unwanted button"
  request must never disable the intent.
- **"Why did it say that?" has three possible sources** — the matched intent's
  `response_instructions`, the global `ai_knowledge_additional_instructions`, or
  the RAG knowledge base. Identify which before editing; never assume.
  `confirmation_message` is a dead field — it is never the answer text.

## Where each lever lives (for read-back + UI directions)

Field meanings: `field-reference`. Which dashboard screen a field is on (for
telling the operator where to look): `dashboard-locations`. What the visitor
ends up seeing: `visitor-experience`. Intent-type choice: `intent-types`.

---
description: Per-entity field cheat sheet for Capture AI — what every field on intents, questions, forms, services, materials, products, suggestions, testimonials, and the company widget actually means in plain English. Read this when filling out specific fields on `*_create` or `*_update` tools and you're not sure what a field does or what value to use.
audience: both
---

# Capture AI Field Reference

Plain-English descriptions of every field on every entity. The MCP tool descriptions are concise; this skill is the long-form reference for when you need detail.

---

## Intents

| Field | What it means |
|---|---|
| `name` | Internal label for the intent. Visitors don't see this. Use for your own organisation: "Get a quote", "Speak to human". |
| `intent_type` | The type that controls the flow. See the **`intent-types`** skill for the full list with guidance. |
| `description` | Plain-English description of what the intent does. The AI uses this to help with classification when example_phrases don't directly match. |
| `confirmation_message` | **Near-legacy — not visitor-rendered.** Passed to the model only as a soft *example* reply for some intent types (the AI may adapt or ignore it); it is NOT a verbatim message sent to the visitor. To shape what the bot actually says for an intent, use `response_instructions`. |
| `button_text` | What visitors see on the in-chat button or chip for this intent. Short — under 50 characters. |
| `example_phrases` | **Full natural-language utterances a visitor would actually type or say**, NOT keywords. The classifier matches against conversational input, not search terms — so it learns the *patterns* of how visitors phrase their needs. Provide **6-12 phrasings**, mix questions ("Do you do…?", "How much for…?", "Can I…?") with statements ("My boiler stopped working", "There's a leak in the kitchen"). Vary length and register. Include 2-3 trade/industry-specific phrases. Include a couple of harder cases that don't contain the obvious keyword but clearly fit. **See "Writing example_phrases" below.** |
| `negative_phrases` | Optional. Full visitor utterances (same rules as example_phrases — not keywords) that look like they'd match this intent but should NOT. Useful when two intents have overlapping vocabulary. |
| `toggle_intent` | `true` = the intent is active (can be triggered in conversation and shown as a button). `false` = the intent is **fully disabled** — it won't classify or trigger at all. To keep it triggerable but hide only the quick-select button, use `toggle_button_text`. |
| `toggle_button_text` | `true` = show the button on the chat UI; `false` = match by text only, no visible button. |
| `response_instructions` | Free-form AI guidance for how the chatbot should respond within this intent's flow. Used heavily by `pricing` and `support` intents (which don't have linked entities). |
| `questions` | List of question IDs to ask, in order. |
| `materials` | List of material IDs to display, in order. |
| `form` | Single form ID to show (only for `custom_form` intents). |
| `suggestion` | Single suggestion ID — only used when `intent_type` is `suggestions` (the suggestion becomes that intent's response). Ignored at chat time on other intent types; there is no post-flow follow-up chaining. |
| `order_number` | Display order on the chat menu. Lower = higher priority. |

### Writing example_phrases (and negative_phrases)

The classifier behind intent matching is a language model, not a keyword search. It learns from realistic patterns of how visitors phrase their requests. Your job when filling these in is to imagine real people typing into the chat and write down what they'd actually say.

**Rules:**
- ✅ Full sentences, questions, or statements — *"Can someone come out today?"*, *"My boiler isn't firing up"*, *"Do you fit bathrooms?"*
- ❌ Single keywords — *"emergency"*, *"quote"*, *"today"*, *"prices"*. These give the classifier nothing to learn from.
- Aim for **6-12 phrases per intent**.
- Mix question forms (*"Do you…?"*, *"How much for…?"*, *"Can I…?"*) with statement forms (*"My radiator is leaking"*, *"There's water under the sink"*).
- Include **2-3 industry- or trade-specific** phrases for the client's actual business — not just generic ones. A plumber's quote intent should mention boilers / bathrooms / radiators specifically, not just "I need a quote".
- Match the register the client's customers actually use — UK domestic chatty vs B2B procurement vs SaaS user, etc.
- Include **1-2 harder edge cases** — phrases that don't contain the obvious keyword but clearly belong. E.g. for a Quote intent: *"I'm thinking about replacing my boiler — what would I be looking at?"* (no word "quote", but obviously a quote request).

**Bad / good examples:**

| ❌ Don't | ✅ Do |
|---|---|
| `"emergency"` | `"I need someone to come out today"` |
| `"urgent"` | `"There's a pipe burst, water everywhere"` |
| `"quote"` | `"Can I get a quote for a new boiler?"` |
| `"prices"` | `"How much do you charge for boiler servicing?"` |
| `"contact"` | `"Can I speak to one of your engineers?"` |
| `"reviews"` | `"What do your customers say about you?"` |

The same rules apply to `negative_phrases`. If you want to teach the classifier "this looks like Quote but actually means Support", write the full utterance — *"What kind of support do you offer?"* — not the keyword `"support"`.

---

## Questions

| Field | What it means |
|---|---|
| `name` | Internal label, e.g. "Budget". Visitors don't see this. |
| `text` | The actual question shown to the visitor. "What's your budget for this project?" |
| `type` | `standard` = free-text input; `multiple_choice` = predefined options. **Note: multiple_choice renders as a dropdown in the widget, not a row of buttons.** |
| `examples` | Pairs of `{example_answer, example_variable}` showing how the AI should extract data from free-text answers. Provide 3-5 examples covering different phrasings. |
| `guidance` | Optional extra hint to the AI for ambiguous answers. |
| `buttons` | Only for `multiple_choice` questions — the option labels. Become dropdown choices. |
| `always_ask` | If `true`, the question is asked every time the intent runs, even if the visitor has answered it before in a previous session. Default: `false` (skip if already known). |

---

## Forms

| Field | What it means |
|---|---|
| `name` | Internal name, e.g. "Quote Request". Also shown as the form's heading to visitors. |
| `description` | Optional one-line description shown above the form fields. |
| `fields` | Ordered list of `FormFieldItem`. See below. |

**FormFieldItem fields:**

| Field | Values |
|---|---|
| `question` | The label/question shown above the input. "Your email", "What's your phone number?" |
| `type` | `text` / `email` / `phone` / `long_text` / `single_select`. (`long_text` = multi-line textarea; `single_select` = dropdown.) Older docs said `select`/`radio` — the widget never rendered those as dropdowns; always use `single_select`. |
| `required_optional` | The literal string `"required"` or `"optional"`. Required fields show a red asterisk. |
| `options` | List of strings — REQUIRED for `single_select` (they're the dropdown choices), omit for other types. |

---

## Services

| Field | What it means |
|---|---|
| `name` | Service name, visible to visitors. |
| `description` | Description shown on the service card. |
| `toggle_service` | `true` = active and shown to visitors; `false` = hidden. |
| `website_url` | Link to the service page on the company website. |
| `ai_instructions` | AI guidance for how to describe this service when discussed conversationally. |

> **Only these are agent-settable.** `services_create` / `services_update` accept just `name`, `description`, `website_url`, `ai_instructions`, `toggle_service`. The legacy fields `template`, `message_text`, `service_button_1/2`, `buttons`, `toggle_click_to_call` are **not** exposed by the MCP (the handler forces them to defaults). `buttons` / multiple-choice are obsolete and not rendered anywhere; `message_text` is not read at chat time. Don't try to set them.

---

## Materials

| Field | What it means |
|---|---|
| `name` | Display name on the material card. |
| `type` | `materials` / `showcase` / `display_card` / `project` / `specials`. Pick by use case (see `intent-types` skill). |
| `description` | Optional longer description. |
| `terminology` | Specific words the AI should use when discussing this material — helps consistency. |
| `material_text` | Main text content shown on the card. |
| `material_text2` | Optional secondary text content. |
| `message_template` | `default` or `custom`. Controls how the AI introduces the material. |
| `toggle_download_link` | If the material has a file (uploaded via dashboard), whether to show a download button. Default: `true`. |
| `ai_instruction` | AI guidance for when to surface and how to talk about this material. |
| `intents` | Optional list of intent IDs to link this material to immediately on creation. |

> **File uploads (PDFs, images):** supported via MCP — `materials_create` / `materials_create_photo` accept `file_base64`, `file_url`, or `file_path` (and `materials_create_photos_bulk` for batches). Customers can also upload through the dashboard.

---

## Products

| Field | What it means |
|---|---|
| `name` | Product name. |
| `url` | Product page URL — required. |
| `description` | Description shown on the product card. Defaults to "To see more follow the link below 👇" if omitted. |
| `price` | Numeric price. Defaults to `0.0`. |
| `pre_price_text` | Text before the price (e.g. "From"). Defaults to "From". |
| `tags` | Search-relevant tags. Improve semantic match quality. |
| `priority_number` | Higher values rank higher in search. Default: `10`. |
| `image` | Image URL for the product card. |
| `product_specific_message` | Message shown when the AI recommends this product. |
| `product_selected_message` | Message shown when the visitor clicks/selects this product. |
| `ai_guidance` | When to recommend this product — what kinds of visitor needs it answers. |

---

## Suggestions

| Field | What it means |
|---|---|
| `name` | Internal label. |
| `text` | The primary text shown on the suggestion card. |
| `template` | `template_0` through `template_4`. **Differences not authoritatively documented; recommend dashboard preview if unsure.** |
| `alt_text` | Alternative text shown in some flows. |
| `buttons` | List of button **labels** (just strings — URLs are configured at the intent level). |
| `alt_buttons` | Alternative button labels. |
| `toggle_click_to_call` | If `true`, shows a click-to-call button on this suggestion (mobile/tablet only). |
| `allow_ai_rewrite` | If `true`, the AI may rewrite the suggestion text contextually based on the conversation. Default: `true`. |
| `ai_instructions` | Instructions for the AI when rewriting. |

---

## Testimonials (the singleton config)

The testimonials config is unusual — there's one config per company that combines the array of testimonials AND the `testimonials` intent's settings.

| Field | What it means |
|---|---|
| `testimonials` | Array of `{name, comment}` items. |
| `toggle_intent` | Whether the testimonials intent is active. |
| `toggle_button_text` | Whether to show the button. |
| `button_text` | Button label. |
| `example_phrases` | First-pass classifier phrases. |
| `negative_phrases` | Optional kill-switches. |
| `description` | Description for AI classification. |
| `response_instructions` | AI guidance when discussing testimonials. |
| `above_message` | Message shown above the testimonials carousel. |
| `below_message` | Message shown below. |
| `template` | `template_0` / `template_1` / `template_2`. |
| `buttons` | Additional button labels. |
| `toggle_click_to_call` | Click-to-call toggle. |

> Use `testimonials_update` to set any of these. The tool does read-modify-write, so partial patches are fine.

---

## Company widget settings

Set via `company_update_general` and `company_update_widget`. **Currency, product display copy, and AI knowledge / fallback instructions live separately on advanced settings — use `company_update_advanced` for those.**

| Field | What it means |
|---|---|
| `agent_name` | The chatbot's display name (e.g. "Ava", "Capture Bot"). Visitors see this in the header and as the bot's "name". |
| `intro_message` | The first message the chatbot sends in a new conversation. It's saved as the bot's opening turn, so it's part of the AI's conversation context — write it as the bot greeting the visitor, not as hidden AI-steering text. For AI setup instructions, use `ai_knowledge_additional_instructions` instead. |
| `widget_title` | Header text shown at the top of the chat window. |
| `widget_description` | Subtitle in the header. |
| `launch_button_text` | Text shown on the launcher button (the floating button that opens the chat). |
| `brand_colour` | Hex colour like `#ff6600`. Tints the header, primary buttons, focus rings, and visitor message bubbles. (British spelling — `brand_color` is not a valid key.) |
| `toggle_auto_popup` | If `true`, the widget auto-opens after `auto_popup_delay` seconds. |
| `auto_popup_delay` | **Seconds** before auto-popup. Common values: `5`, `8`, `15`. Default `10`. (This is seconds, not milliseconds — `5000` would mean 5000 seconds.) |
| `toggle_pre_greeting` | If `true`, shows a tooltip-style greeting bubble above the launcher (desktop only). |
| `pre_greeting_text` | The tooltip text. Max 3 lines. |
| `pre_greeting_delay` | **Seconds** before the pre-greeting tooltip appears. Default `5`. |
| `toggle_click_to_call` | If `true`, shows a phone icon in the header on mobile/tablet that triggers a `tel:` call. |
| `ai_knowledge_additional_instructions` | Free-form guidance for the AI's general behaviour beyond intents. |

> **Image uploads (logo, agent image):** supported via `company_set_logo` and `company_set_agent_picture` (both accept `file_base64` + `filename`, `file_url`, or `file_path`).

---

## Company advanced settings

Set via `company_update_advanced`. This is the third settings group alongside General and Widget — owns currency + product display config + AI prompt steering + intent/material/question conversational copy. Read-modify-write semantics: pass only the fields you're changing.

### Currency + pricing

| Field | What it means |
|---|---|
| `currency` | Lower-case ISO code: `usd`, `gbp`, `aud`, `eur`. **Drives the price prefix on product cards** — `gbp` → `£26999.00`, `usd` → `$26999.00`, `eur` → `€26999.00`, `aud` → `$26999.00`. Set this to the client's local currency on day-one of any product-using build. |
| `toggle_prices` | If `false`, prices are hidden on product cards entirely (cards show name + image only). Useful for "request a quote" catalogues where pricing varies. |
| `product_classifier` | What the agent calls items in conversation: `product`, `service`, `package`, `model`, etc. Singular noun. |
| `product_button_text` | CTA on each product card (e.g. "Learn more", "Buy now", "Get a quote"). |
| `example_product_query_1` / `_2` | Two seed prompts shown in the product-search picker if the visitor doesn't know what to ask. |
| `confirm_products_found_text` | Sent before the agent presents matched products. |
| `no_products_found_text` | Sent when search returns nothing. |
| `specify_product_text` | Asks the visitor to narrow down. |
| `final_cta_text` | Closing call-to-action after products are shown ("Want me to put you in touch?"). |

### Materials / Questions / AI conversational copy

Same shape — overrideable strings the agent uses at specific moments. See the tool's input schema for the full list (`materials_provided_text`, `confirm_details_text`, `ai_knowledge_additional_instructions`, etc.).

> All advanced-settings fields are optional in the MCP tool. The MCP fetches the current full payload, overlays your changes, and posts the merged result back, so unspecified fields are preserved.

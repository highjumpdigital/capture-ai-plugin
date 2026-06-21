---
description: Description-mode walkthrough of one of the active client's intents — narrate to the user exactly what a visitor would see, step by step, when triggering the intent. No live chat, no writes. Useful for sanity-checking an intent before showing the client their dashboard preview.
---

Walk through what a visitor would experience when triggering one of the active client's intents. Load:

- `capture-ai:multi-company-mode` (for picking the right client)
- `capture-ai:visitor-experience` (the source of truth for "what visitors see")
- `capture-ai:intent-types` (for type-specific behaviour)
- `capture-ai:behavioural-rules` (universal rules + tone) + `capture-ai:agent-guidelines` (multi-client overlay)

## Steps

1. **Confirm the active client.** If `get_active_company` is null, pick one. Otherwise narrate: "Testing intent flow for **<client name>**."

2. **Ask which intent to test.** If unspecified, call `intents_list` and show the active intents — let the user pick.

3. **Read the intent in full.** Call `intents_get(intent_id)` (or `get_entity_details(entity_type: "intent", …)`) to see name, type, button_text, example_phrases, linked entities (form, questions, materials, suggestion), confirmation_message, response_instructions.

4. **For each linked entity, also read it:**
   - If `form` is set: call `forms_get(form_id)` to see fields.
   - If `questions: [ids]`: call `questions_list_by_intent(intent_id)`.
   - If `materials: [ids]`: call `get_entity_details(entity_type: "material", …)` for each.
   - If `suggestion: id`: call `get_entity_details(entity_type: "suggestion", …)`.

5. **Narrate the visitor flow** step by step. Format like a script. Example for a `quote` intent:

   > **What a visitor sees on Acme Plumbing's "Get a quote" intent:**
   >
   > 1. Visitor types "I need a quote" (or any of: "estimate", "how much would it cost", …). The chatbot matches.
   > 2. Bot bubble appears: "Happy to help — a few quick questions."
   > 3. Bot asks: "What's your budget?" — visitor sees a dropdown with options: Under £5k, £5k-15k, £15k+. Picks one.
   > 4. Bot asks: "What's your timeline?" — text input. Types "next month".
   > 5. Bot asks: "What kind of project?" — text input. Types "kitchen renovation".
   > 6. Bot says "Got it — leave your contact details and we'll be in touch."
   > 7. Bordered form card appears with: Name (required), Email (required), Phone (optional). Visitor fills in.
   > 8. On submit, success overlay shows with lead ID like #A1B2C3.
   > 9. Lead created, Zapier webhook fires (if configured).

6. **Flag any gaps:**
   - Empty `example_phrases`: "this intent has no example phrases — it'll be hard to classify in practice."
   - Linked entity missing (intent references a deleted form/material/suggestion): "this intent references form ID X but that form doesn't exist anymore — broken link."
   - Empty `confirmation_message`: "no confirmation message set — visitor sees no feedback right after match. Consider adding one."

7. **Suggest improvements** ("more example phrases", "stronger confirmation message", "consider linking a follow-up suggestion") — non-prescriptive.

## Don't

- Don't actually trigger the intent on the live chatbot (no way to do that from MCP anyway).
- Don't make changes during the test. This is read-only narration.
- Don't speculate about template visual differences — say "preview in the client's dashboard" if the user wonders what `template_2` looks like.

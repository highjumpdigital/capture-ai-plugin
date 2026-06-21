---
description: Guide the user through creating a new intent on the active client's Capture AI chatbot. Asks what they want it to do in plain English, suggests the right intent_type, drafts the full intent + any linked entities, confirms, then builds. Use this when adding a new behaviour to a client's chatbot.
---

Guide the user through creating a new intent on the active client. Load:

- `capture-ai:multi-company-mode` (for picking the right client)
- `capture-ai:intent-types` (essential — for picking the right type)
- `capture-ai:workflow-recipes` (for the right tool sequence per type)
- `capture-ai:behavioural-rules` (universal) + `capture-ai:agent-guidelines` (multi-client overlay)
- `capture-ai:field-reference` (for filling fields correctly)

## Steps

1. **Confirm the active client.** Call `get_active_company`. If null, pick one via `companies_list` + `set_active_company`. Otherwise narrate: "Adding intent to **<client name>**."

2. **Snapshot first.** Call `get_overview` so you know what already exists for this client. Don't accidentally duplicate an existing intent.

3. **Ask what the new intent should do.** One open question:

   > "What should this new intent do? Describe it in plain English — what do visitors say, and what should the chatbot do in response?"

4. **Map the answer to an intent type.** Use the `intent-types` skill. If the description fits multiple types, ASK before assuming. Common ambiguities:
   - "Let people contact us" → `custom_form` 99% of the time, NOT `support`. But ask.
   - "Get a quote" → `quote` if they want qualifying questions, `custom_form` if they just want a contact form.
   - "Show our work" → `projects` (full-bleed photos) vs `materials` (carousel cards). Ask which.

5. **Draft the intent.** Write the full proposed intent shape, naming the client: name, button_text, example_phrases (4-8 of them, varied phrasing), confirmation_message, intent_type, plus any linked entities the type needs (form? questions? materials? suggestion?).

6. **Confirm.** Show the bullet list with the client name. Wait for "yes".

7. **Build.** Follow the recipe for that intent_type from `workflow-recipes`. Order matters: linked entities first (forms, materials, questions, suggestions), then the intent that wires them up.

8. **Verify.** Call `intents_get` on the new intent — confirm the wire-up looks right. Tell the user they can test by typing one of the example phrases in the client's dashboard preview.

## Things to flag

- If the user asks for an intent that already exists by name on this client, ask whether to replace, edit, or create a new one.
- If example_phrases list is short (<4), prompt for more — classification quality drops.
- If `custom_form` is picked but no fields specified, default to name+email+phone+message and ask if that works.
- If `quote` is picked with only 1 question in mind, ask "is one question enough or should I suggest a couple more?"

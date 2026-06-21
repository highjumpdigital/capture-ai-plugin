---
description: Guide the user through customising the active client's chatbot widget — brand colour, agent name, intro message, auto-popup, pre-greeting tooltip, click-to-call, and other appearance/behaviour settings. Describes what visitors will see at each step.
---

Walk the user through customising the active client's widget. Load:

- `capture-ai:multi-company-mode` (for picking the right client)
- `capture-ai:field-reference` (widget section especially)
- `capture-ai:visitor-experience` (so you can describe what visitors will see)
- `capture-ai:behavioural-rules` (universal) + `capture-ai:agent-guidelines` (multi-client overlay)

## Steps

1. **Confirm the active client.** If `get_active_company` is null, pick one. Otherwise narrate: "Editing widget for **<client name>**."

2. **Read current widget settings.** Call `company_get` to see what's set.

3. **Ask which dimension(s) to change.** Show a menu:

   > "What would you like to update for **<client name>**?
   > - **Brand colour** (tints buttons, header, message bubbles)
   > - **Agent name** (e.g. 'Ava' — visitors see this in the header)
   > - **Intro message** (the chatbot's first message)
   > - **Auto-popup** (whether the chat opens automatically after a delay)
   > - **Pre-greeting tooltip** (a teaser bubble above the launcher button — desktop only)
   > - **Click-to-call** (phone icon in header — mobile only)
   > - **Launcher button text** (e.g. 'Chat', 'Help')
   > - **Widget title and subtitle**
   >
   > Or describe what you want to change."

4. **For each thing they want to change**, briefly describe what visitors will see (use `visitor-experience` skill copy), confirm the new value, and call `company_update_general` for `brand_color` or `company_update_widget` for everything else.

5. **Verify.** After updating, call `company_get` again and show the new state. Optionally remind the user to reload the widget preview in the client's dashboard.

## Visitor-experience checks

When choosing a value, describe what visitors will see. Examples:

- **Brand colour:** "This will tint the launcher button, chat header, primary buttons, and visitor message bubbles. Bot bubbles stay white. Recommend hex like `#ff6600`."
- **Auto-popup:** "If on, the chat panel opens itself after the delay. 5-10 seconds is common — too short and visitors feel ambushed, too long and they may have left."
- **Pre-greeting tooltip:** "Shows as a small bubble above the launcher button — desktop only. 3-line max. Good for one-line teasers like '🔥 30% off this week — ask me how'."
- **Click-to-call:** "Adds a green phone icon in the header on mobile/tablet. Triggers a `tel:` call to the number you set. Doesn't show on desktop."
- **Agent name:** "Visitors see this in the header. Pick a friendly name — 'Ava', 'Robbie', 'Ask me'. Not a department like 'Customer Service'."
- **Intro message:** "Visitors see this as the chatbot's first message. **Important:** also gets prepended to the visitor's first message as context for the AI — write it to set both visitor expectations AND AI behaviour."

## Don't

- Don't try to upload images via the MCP. Logo and agent avatar uploads are dashboard-only — say so.
- Don't change settings the user didn't ask for.
- Don't pick brand colours yourself — ask. If unsure, suggest 3 options that fit the client's industry.

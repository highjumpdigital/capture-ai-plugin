---
description: Read-only audit of one of Dan's clients' current Capture AI configuration. Shows active intents, forms, services, widget settings, and flags potential issues like intents with empty example phrases or empty fields. Use to ask "what's currently configured for client X?" or take a snapshot before making changes.
---

You're running a read-only audit of the active client's Capture AI configuration. Load:

- `capture-ai:multi-company-mode` (for picking the right client)
- `capture-ai:behavioural-rules` (universal rules + tone) + `capture-ai:agent-guidelines` (multi-client overlay)

## What to do

1. **Pick the active client first.** If `get_active_company` is null, call `companies_list` and ask the user which client to audit (or match a named client from the trigger message), then `set_active_company`.

2. Call `get_overview` for high-level counts.
3. Call `intents_list` for the full intent list.
4. Call `forms_list` for forms.
5. Call `services_list` for services.
6. Call `company_get` for widget settings.
7. Call `stats_get` for live performance numbers (chats started, users served, leads captured, click-to-call, conversion rate, plus what visitors are asking about). Default args (no date range, both `include_*` flags true) give the all-time picture which is right for an audit. If the operator names a window ("last month", "this week"), pass `start_date` / `end_date`.

## Format the output

Print a clean human-readable summary, with the **client name** in the heading. Skip empty sections. Example:

> **Capture AI snapshot — Acme Plumbing (advanced plan)**
>
> **Widget**
> - Agent: Plumbo
> - Intro: "Hi, I'm Plumbo — ask me about emergencies, services, or get a quote."
> - Brand: #ff6600
> - Auto-popup: 8s after page load
>
> **Intents (5 total, 4 active)**
> | Name | Type | Active | Phrases |
> |---|---|---|---|
> | Get a quote | quote | yes | 8 example phrases |
> | Speak to a human | custom_form | yes | 6 example phrases |
> | Browse services | services | yes | 4 example phrases |
> | Emergency callout | custom_form | yes | 6 example phrases |
> | Old special offer | specials | **no** | 0 example phrases ⚠️ |
>
> **Forms (2)**: Quote Request (3 fields), Speak to us (4 fields)
> **Services (5)**: Emergency Plumbing, Boiler Repair, Bathroom Install, Kitchen Plumbing, Outdoor
>
> **Performance (all time)**
> - 142 chats started, 89 users served
> - 31 leads captured (21.8% conversion), 17 click-to-call presses
> - Top user questions: "boiler repair near me" (8), "emergency callout pricing" (6), "do you do bathrooms" (5)
>
> **⚠️ Issues found**
> - "Old special offer" intent is inactive AND has no example phrases — looks unused.
> - No knowledge base items indexed.
>
> **Suggested next steps**
> - Delete or archive "Old special offer" if not in use.
> - Consider adding testimonials if the client has reviews.

## Flag rules

In your audit output, flag:

- Intents with `toggle_intent: false` AND no recent activity.
- Intents with empty `example_phrases` (these can't be classified).
- Intents that reference deleted entities.
- Widget settings with empty `intro_message` or `agent_name`.
- Companies with zero intents at all ("**<client>** has no intents configured yet — want to run /capture-onboard?").

## Don't

- Don't write anything during status. This is read-only.
- Don't audit without an active client first — confirm scope before reading.
- Don't redact data — show real names, real counts.
- Don't overwhelm with raw tool output. Format readably.

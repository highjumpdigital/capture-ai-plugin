---
description: What visitors actually see in the Capture AI chat widget — how forms render, how testimonials display, what templates look like, what triggers auto-popup and click-to-call. Read this skill when you need to describe the visitor's experience back to the customer, or when the customer asks "what will my customers actually see?"
audience: both
---

# Visitor Experience — What Visitors See

The customer is configuring a chat widget. Be able to describe what their visitors will see at each step. Below is the authoritative behaviour.

## The widget itself

- **Launcher button** in the corner of the customer's website. Tinted with the company's `brand_colour`. Text comes from `launch_button_text`.
- **Pre-greeting tooltip** (if `toggle_pre_greeting: true`): a tooltip-style bubble appears ABOVE the launcher after `pre_greeting_delay` seconds. Text from `pre_greeting_text`. **Desktop only — does not show on mobile.**
- **Auto-popup** (if `toggle_auto_popup: true`): the chat panel opens itself after `auto_popup_delay` seconds.
- **Header**: shows the agent's avatar (small rounded square), the `agent_name`, and on mobile/tablet a green phone icon if `toggle_click_to_call: true`. Background tinted with `brand_colour`.
- **Mobile vs desktop**: on mobile the chat is full-screen; on desktop it's a 448px sidebar. Quick-action buttons collapse to a floating "+" sheet on small screens.

## Conversation flow

- The first thing the visitor sees is the `intro_message` (one bot message bubble). It's saved as the bot's opening turn, so it's part of the AI's context — write it as the bot's greeting to the visitor, not as hidden AI instructions.
- User messages are right-aligned in `brand_colour` bubbles. Bot messages are left-aligned in white with a border.
- **Typing indicator**: three bouncing dots appear in a light bubble while the bot is "thinking".
- **Streaming actions**: a branded box with a Zap icon shows what the agent is doing in real-time, with a pulse-and-checkmark per step.
- The chat auto-scrolls to the bottom on new messages.

## How each entity renders

### Forms (from `custom_form` intents)

A bordered card shows the form's `name` as a heading, the `description` underneath. Below that, **fields render one per row** — text inputs, textarea, dropdown for `select`, validated email/phone inputs. Required fields show a red asterisk. The submit button spans full-width and animates with bouncing dots while submitting. After submit, a success overlay appears: animated checkmark, green badge, lead ID like `#A1B2C3` (in the brand colour), and a "someone will review and respond" message.

### Questions (during a `quote` or `questions` flow)

- **`standard` questions** show as a regular text input in the message input area. Visitor types their answer, hits Send.
- (`multiple_choice` is legacy/obsolete — the current flow asks questions as free text. Don't rely on multiple-choice rendering.)

### Materials (from `materials` intents)

Horizontal carousel of cards. Each card: thumbnail/icon + title + size indicator + a download button. Visitor swipes/clicks arrows to navigate. Progress dots at the bottom.

### Photos / Projects (from `projects` intents — materials with `type: project`)

Full-width image carousel — different from regular materials. Each frame shows the image at full width with location/date overlay badges in the bottom-left, then below: title, description, prev/next buttons, frame counter, and an "Open" button. Below the main view, a horizontal strip of thumbnail previews lets the visitor jump to a specific frame.

### Services (from `services` intents)

A selectable list of service cards. Each card shows the service `name` and `description`. The AI describes the chosen service using its `description` / `ai_instructions`. (Legacy `message_text` and service buttons are no longer used.)

### Products (from `products` intents)

Single product cards in a carousel. Image at 4:3, bold title, price (in emerald text), 2-line clamped description, "Learn more" button linking to `url`. Carousel arrows on hover.

### Testimonials (from `testimonials` intents)

A vertical stack of up to **3** review cards (white, bordered). Each card: reviewer name, comment with a quote-mark icon. **Maximum 3 are shown at once** — even if you have more in the config, only the first 3 display.

### Suggestions

The suggestion's `text` is delivered as the bot's reply (the AI may lightly rewrite it per `allow_ai_rewrite` / `ai_instructions`). The legacy buttons row is obsolete and not rendered.

### Custom action buttons

Horizontal row below the message input area. Light gray border. If the screen is too narrow or the row would wrap, the buttons collapse into a floating action sheet (a grid icon button that opens a bottom sheet).

## Things that visually differ but aren't documented

Template values change layout in ways that **aren't authoritatively documented** (and the ranges differ per entity: suggestions `template_0..4`, services `template_0..3`, testimonials `template_0..2`; materials instead use `message_template: default | custom`). If the customer asks "what does template_2 look like?", say:

> "I don't have authoritative copy on each template's visual difference. The dashboard has a live preview — I'd recommend opening it in another tab and trying each template to see which looks best for your use case."

Don't guess. Templates ARE different from each other, but I (the agent) genuinely don't know how, and bluffing here erodes trust.

## What triggers a lead being created

- A visitor submits a `custom_form` form → lead created with the form values.
- A visitor completes all questions in a `quote` (or `questions` with capture configured) flow → lead created with the answers.
- A visitor clicks the click-to-call button on mobile/tablet → lead created.

Leads then trigger any Zapier webhooks the customer has set up.

## Knowledge base answering

**The chatbot DOES answer freeform visitor questions from the knowledge base.** The live agent always has a KB search tool mounted and is instructed to search it before saying it can't help (capped at a few lookups per conversation). So "I'll add my website to the KB and visitors get answers from it" is accurate — just make sure the pages customers will ask about are actually indexed.

## Brand colour spreads to:

- The launcher button background
- The header background
- Visitor message bubbles
- Primary buttons in forms
- The focus ring on inputs
- The lead-ID badge after a successful form submit

It does NOT change: text colours (always black-on-white inside cards), bot message bubbles (always white), the agent avatar tint (uses the actual image).

## Brand colour example

Recommend hex format with `#` prefix: `#ff6600`. CSS named colours work too (`teal`, `crimson`) but hex is more portable and predictable.

## Plain-English answers to common customer questions

| Customer asks | Honest answer |
|---|---|
| "Will the chatbot pop up automatically?" | "Yes if `auto_popup` is on — opens after the delay you set. Default off." |
| "Can the chatbot read my website?" | "Yes — we index your pages into the knowledge base and the chatbot searches it to answer visitors' freeform questions. Just make sure the pages they'll ask about are indexed." |
| "What does template_2 look like?" | "I don't have authoritative info on each template's look. Best to preview in your dashboard." |
| "Can my logo show in the chat?" | "Yes — agent image and company logo are uploaded in the dashboard, not via this plugin. I can take care of the text and behaviour, you upload images there." |
| "Will visitors see questions one at a time?" | "Yes — questions are asked sequentially, one bubble at a time." |
| "Does click-to-call work on desktop?" | "No — the click-to-call button only appears on mobile and tablet. Desktop visitors don't see it." |

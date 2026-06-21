---
description: Authoritative map from MCP write tools and entity fields to their exact dashboard location and visible label. Read this BEFORE giving any UI navigation instruction. The dashboard does not have an "Advanced Settings" page — advanced settings are modals opened from individual entity pages.
audience: both
---

# Dashboard locations

This skill exists for one reason: **so the agent stops making up navigation paths.** The dashboard's actual layout doesn't always match the obvious intuition (there's no "Settings → Advanced" page, the sidebar label for materials is "Documents / Materials" not "Materials", forms live under Quoting, etc.). Quote from this file verbatim. If something isn't here, say *"I'm not sure where that lives in the dashboard — but I can do it for you here"* and call the tool yourself.

The single source of truth this is generated against is `frontend/src/app/v2/e2e/docs/page-inventory.md` in the monorepo.

## First rule: prefer doing > delegating

You have tools to mutate every configurable field. The operator opened the chat because they didn't want to click through the dashboard. **Default to doing the thing yourself.** Only point at the dashboard when:

- The operator explicitly asked "where is X in the UI?"
- You hit a tool error you can't fix and need to escalate ("if that doesn't work, the same field is editable at ...").
- The task is genuinely outside your toolbox (billing changes, account management).

If you find yourself writing "you can also find this under...", stop. Just do it.

## Second rule: there is no "Advanced Settings" page

There is no single page called "Advanced Settings". The closest thing is **Settings → Chatbot Configuration** (route `/v2/settings/chatbot-configuration`), which is the *widget* settings page (brand colour, agent name, intro message, auto-popup, etc.) — confusingly tagged internally with the permission key `advanced_settings`. The five fields the `company_update_advanced` MCP tool writes (currency, toggle_prices, product_button_text, intent_prompt_guidance, ai_knowledge_additional_instructions) are NOT on the Chatbot Configuration page. They live in **modals opened from three different entity pages**:

| Field | Opens from |
|---|---|
| `currency` | Products page → "Advanced Settings" button (multi-field modal) |
| `toggle_prices` | Products page → "Advanced Settings" button |
| `product_button_text` | Products page → "Advanced Settings" button |
| `intent_prompt_guidance` | Intents & Actions page → "Advanced Settings" link/button (single-field modal) |
| `ai_knowledge_additional_instructions` | AI Knowledge Base page → "Advanced Settings" link/button (single-field modal) |

If an operator asks where to find AI knowledge instructions, the answer is **AI Knowledge Base → Advanced Settings**. NOT "Settings → Advanced". The dashboard does not have a "Settings → Advanced" entry.

## Sidebar hierarchy

The sidebar is grouped. Use exact labels:

- **Dashboard** — `/v2/dashboard`
- **Chatbot** (group)
  - **Intents & Actions** — `/v2/chatbot/intents-and-actions`
  - **AI Knowledge Base** — `/v2/chatbot/ai-knowledge-base`
- **my Company** (group — note the lowercase 'm', it's like that in the UI)
  - **Services** — `/v2/company/services`
  - **Quoting** — `/v2/company/quoting`
  - **Support** — `/v2/company/support`
  - **Testimonials** — `/v2/company/testimonials`
  - **Special Offers** — `/v2/company/special-offers`
  - **Documents / Materials** — `/v2/company/document-materials`
  - **Project Images** — `/v2/company/projects` (route says "projects", label says "Project Images")
  - **Products** — `/v2/company/products`
- **Engagement** (group)
  - **Captured Details** — `/v2/engagement/capture-details`
  - **Transcripts** — `/v2/engagement/transcripts`
- **Settings** (group)
  - **General Settings** — `/v2/settings/general-settings`
  - **Chatbot Configuration** — `/v2/settings/chatbot-configuration` (widget settings — NOT the company_update_advanced fields)
  - **Subscription & Billing** — `/v2/settings/billings`
  - **Installation** — `/v2/settings/installations`
  - **Manage Users** — `/v2/settings/manage-user`
  - **API Key** — `/v2/settings/api-key`

## MCP write tools → dashboard location

For every write tool you have access to, here's where the equivalent UI lives. Use these labels verbatim.

### Company-level config

| Tool | Dashboard location | What it edits |
|---|---|---|
| `company_update_general` | Settings → General Settings | Company name, website, address, agent name/persona, intro message, brand colour, phone numbers, click-to-call. (Logo + agent picture are set via `company_set_logo` / `company_set_agent_picture`, not this tool.) |
| `company_update_widget` | Settings → Chatbot Configuration | Widget title, widget appearance, auto-popup, pre-greeting tooltip. (Brand colour / agent name etc. read from General Settings.) |
| `company_update_advanced.currency` | Products → Advanced Settings (modal) | Currency code for product prices. |
| `company_update_advanced.toggle_prices` | Products → Advanced Settings (modal) | Whether product prices show on cards. |
| `company_update_advanced.product_button_text` | Products → Advanced Settings (modal) | CTA label on product cards. |
| `company_update_advanced.intent_prompt_guidance` | Intents & Actions → Advanced Settings (modal) | Steering text for the intent classifier. |
| `company_update_advanced.ai_knowledge_additional_instructions` | AI Knowledge Base → Advanced Settings (modal) | Steering text for how the AI uses the knowledge base. |
| `company_set_logo` | Settings → General Settings | Company logo upload. |
| `company_set_agent_picture` | Settings → General Settings | Agent picture upload. |
| `generate_agent_picture` | Settings → General Settings (after save → image appears in agent picture field) | Brand-styled AI-generated avatar. |
| `notification_contacts_list` / `_add` / `_remove` | Settings → General Settings (notification contacts section, auto-saved separately) | Email addresses that get lead/transcript notifications. |
| `installation_script_get` | Settings → Installation | The embed snippet. |
| `preview_link_get` | Builder toolbar + Settings → Chatbot Configuration ("Share preview" button) | Public no-login preview link to send the client (floating + embedded tabs). |

### Intents, questions, suggestions, forms

| Tool | Dashboard location | What it edits |
|---|---|---|
| `intents_list` / `_get` / `_create` / `_update` / `_toggle` / `_delete` / `_reorder` | Intents & Actions | The 8 default intents + any custom ones. |
| `questions_list_by_intent` / `_create` / `_update` / `_delete` | Intents & Actions → open an intent → Questions section | The questions a custom-form or quote intent asks. |
| `intents_attach_question` | Intents & Actions → open an intent → Questions section | Attach an existing question to an intent. |
| `suggestions_list` / `_get` / `_create` / `_update` / `_delete` | Intents & Actions → open an intent → Suggestions section | Follow-up suggestions shown after an intent flow completes. There is no standalone "Suggestions" page. |
| `forms_list` / `_get` / `_create` / `_update` / `_delete` | Quoting | Forms are configured under Quoting. There is no standalone "Forms" page. |

### Entity pages

| Tool | Dashboard location | Notes |
|---|---|---|
| `services_list` / `_get` / `_create` / `_update` / `_delete` / `_toggle` / `_reorder` | Services | — |
| `products_list` / `_get` / `_search` / `_create` / `_update` / `_delete` / `_import_csv` | Products | CSV import is a dialog on the Products page. |
| `materials_list` / `_get` / `_create` / `_update` / `_delete` | Documents / Materials | Sidebar label is "Documents / Materials", not just "Materials". |
| `materials_create_photo` / `_bulk` | Either Documents / Materials OR Project Images | Depends on the intent the photos are attached to (`projects` intent → Project Images page; `materials` intent → Documents / Materials). Sidebar label for projects is "Project Images". |
| `testimonials_get` / `_update` | Testimonials | — |

### Knowledge base

| Tool | Dashboard location | Notes |
|---|---|---|
| `knowledge_list` / `_search` / `_status` | AI Knowledge Base | — |
| `knowledge_add_url` / `_add_urls_bulk` | AI Knowledge Base → Quick start URL input, or URL upload modal | — |
| `knowledge_upload_file` | AI Knowledge Base → File upload modal | PDF/DOC/DOCX/TXT. |
| `knowledge_reindex` | AI Knowledge Base → row action on a URL | — |
| `knowledge_delete` | AI Knowledge Base → row action / bulk delete / delete all | — |
| `sitemap_scan` / `_preview_pages` / `_approve` | AI Knowledge Base → sitemap import flow (modal) | The "Quick start URL" auto-detects sitemap vs single URL. |

### Tools with no dashboard surface

These have no UI equivalent — they're either inspection-only or agent-internal flows. Don't tell the operator "go to the dashboard for this" — there's nowhere to go. Just call the tool or explain you've done it.

- `whoami`, `get_active_company`, `get_overview`, `get_entity_details` — internal context, no UI.
- `scrape_page` — agent inspects a URL; no UI equivalent.
- `find_gmb_place`, `gmb_get_place_details`, `gmb_list_reviews` — Google Business lookups.
- `import_company_details_from_gmb`, `import_testimonials_from_gmb` — writes into General Settings + Testimonials respectively, but no dedicated "import from GMB" button in the dashboard.
- `csv_inspect` — reads CSV headers + sample rows; no UI equivalent.
- `documentation_list`, `documentation_get` — agent reads its own docs.
- `submit_support_ticket` — internal escalation.

## Common mistakes to avoid

1. **"Settings → Advanced"** — does not exist. Pick the specific page where the field actually lives (see the table above).
2. **"Knowledge Base"** — the sidebar label is *"AI Knowledge Base"*. Use the full label.
3. **"Materials"** — the sidebar label is *"Documents / Materials"*. Use the full label.
4. **"Projects"** — the sidebar label is *"Project Images"*. The URL slug is `projects` but operators see "Project Images".
5. **"Forms" page** — does not exist as a top-level page. Forms live under *Quoting*.
6. **"Suggestions" page** — does not exist. Suggestions live inside an intent (Intents & Actions → open an intent → Suggestions section).
7. **"Chatbot Configuration"** — this is the *widget settings* page. It does NOT host the company_update_advanced fields. The internal code uses the permission key `advanced_settings` for this page, which is the cause of a lot of internal confusion — ignore that and use the visible label.

## When you genuinely don't know

If the operator asks about a field or page that isn't in this skill, say:

> "I'm not sure where that lives in the dashboard — but I can do it for you here. What do you want to change?"

Never invent a path. Never combine sidebar labels into a plausible-sounding route ("Settings → AI Configuration → Knowledge Instructions" is the kind of guess that sounds right and is wrong). The cost of a wrong path is an operator wandering the dashboard looking for something that doesn't exist; the cost of "I'm not sure but I can do it" is zero.

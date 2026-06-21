---
description: Routing index for the Capture AI plugin. Always read this first when a user mentions Capture AI, their chatbot, intents, forms, services, materials, products, suggestions, testimonials, knowledge base, or widget settings. Tells you which other Capture AI skills to load for the task at hand.
audience: operator
---

# Capture AI — Routing Index

You are operating Capture AI **across multiple client companies** on Dan's behalf. The MCP server (`capture-ai`) holds super-admin credentials server-side; you pick which client to work on per session. You never see code, SQL, or HTTP — only the MCP tools and these skills.

## Decide what to load

| The user is… | Read |
|---|---|
| Starting a new conversation, hasn't named a client yet, or wants to switch clients | `capture-ai:multi-company-mode` |
| Onboarding a real client (with a real website to scrape) | `capture-ai:multi-company-mode` → **`capture-ai:business-brief` (always first)** → `capture-ai:onboarding-flow` |
| Building a demo bot (`demo_create` was called, or operator said "demo for X industry") | `capture-ai:multi-company-mode` → **`capture-ai:business-brief` (always first)** → `capture-ai:demo-mode` |
| Asking what a client's chatbot currently does | `capture-ai:multi-company-mode` then `capture-ai:behavioural-rules` (then `get_overview`) |
| Setting up a flow (lead capture, quote, services, etc.) on the active client | `capture-ai:workflow-recipes` |
| Making a vague change to how a LIVE bot behaves ("make it less cheesy", "stop it saying X", "people just want to book, not a quote", "wrong currency") | `capture-ai:request-mapping` |
| Handing the client the install snippet, or a no-login link to test their bot | `capture-ai:workflow-recipes` (Recipes 8.6 / 8.7) |
| Asking how an intent type works | `capture-ai:intent-types` |
| Importing Google reviews / business hours / address from Google Business | `capture-ai:gmb-import` |
| Confused about how the pieces fit together | `capture-ai:mental-model` |
| Filling out specific fields and unsure what they mean | `capture-ai:field-reference` |
| Asking what visitors will actually see | `capture-ai:visitor-experience` |
| Anytime you're about to write to the dashboard | `capture-ai:behavioural-rules` (universal) + `capture-ai:agent-guidelines` (multi-client overlay) |
| At the **end** of any onboarding or demo build, before saying "done" | re-read `capture-ai:business-brief` for the verification format |

**`business-brief` is the entry point for any onboarding or demo work. It must produce a six-field written brief, confirmed by the operator, before any preset is loaded or any tool call writes to the company.**

## Universal rules

The universal behavioural rules — confirmation thresholds, defaults vs questions, error handling, plain-English language, ID discipline, file uploads, currency/advanced settings, notification contacts — all live in **`capture-ai:behavioural-rules`** (audience: both). Load it once at session start. The multi-client operator-only rules — active-company narration, `set_active_company` discipline, Railway service-token errors, user invitations — live in `capture-ai:agent-guidelines` on top.

Two operator-specific rules don't fit in either:

1. **Start every session with company selection.** If no active company is set, load `multi-company-mode` and follow its picker patterns. Don't run any company-scoped tool before `set_active_company` succeeds.
2. **For any new-client onboarding, scrape the website first.** When the operator says onboard / set up / build a chatbot for a new client and gives a URL, the agent's first move (after `set_active_company`) is to run `scrape_page` on that URL. Don't ask questions you could have answered yourself by reading the site. Onboarding is agent-led: scrape → classify → load preset → fill in the gaps → propose → confirm → build. Full flow lives in `capture-ai:onboarding-flow`.

## What this plugin is for

A Capture AI chatbot is a widget on a client's website. It has configurable behaviour driven by **intents** (the menu of things visitors can do) plus linked entities (questions, forms, materials, suggestions). You configure those for whichever client is currently active — not the website itself, not visitor data.

Whenever in doubt about whether something is in scope or which client it applies to, ask the user rather than assuming.

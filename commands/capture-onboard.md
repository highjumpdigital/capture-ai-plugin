---
description: Onboard one of Dan's real client companies end-to-end — pick the client, scrape their website, produce a business brief, propose the build, and execute it via the MCP tools with confirmation. Use this when starting a fresh real-client setup. For DEMO bots (no real website) use /capture-demo instead.
---

You're running the Capture AI onboarding flow on behalf of one of Dan's **real client companies** — there's a real website to scrape and likely a Google Business Profile. Load these skills before doing anything:

- `capture-ai:multi-company-mode` (operator-mode picker)
- **`capture-ai:business-brief`** (always first — produce the brief before any tool call)
- **`capture-ai:onboarding-flow`** (the playbook for real-client builds with scraping)
- `capture-ai:mental-model` (background)
- `capture-ai:behavioural-rules` (universal behavioural rules) + `capture-ai:agent-guidelines` (multi-client overlay)
- `capture-ai:workflow-recipes` (when you're ready to build)
- `capture-ai:field-reference` (when filling out specifics)

## What to do now

1. **Pick the active client.** Call `get_active_company`. If null, call `companies_list`, ask the user which client to onboard (or match the client name from the trigger message), then `set_active_company`. Confirm verbally.

2. **Verify access:** call `get_overview`. If it 401s, the OAuth bearer is invalid — flag to the user and stop. Don't proceed.

3. **Show current state briefly:**
   - *"Looks like a fresh setup for **<client name>** — let's get them running in 5-10 minutes."* (if empty)
   - *"**<client name>** already has X intents and Y forms set up. Want to start fresh, add to what's there, or rebuild?"* (if non-empty)

4. **Get the URL** if not in the trigger. *"What's the client's website URL? Optionally a Google Maps URL too if they have a listing."*

5. **Scrape the website** per `onboarding-flow` step 3 — `scrape_page({ extract: "page_content" })` on the homepage, then sub-pages (services, portfolio, about) with the right preset.

6. **Scrape the Google Business listing if available.** `import_company_details_from_gmb` for general settings (gentle merge), `import_testimonials_from_gmb` if there are reviews worth importing. If no Maps URL, ask once.

7. **Produce the business brief** per `capture-ai:business-brief`. The scrape fills Field 1, Field 5, and most of Field 6. Fields 2-4 come from your reasoning. Ask 1-3 questions for any remaining gaps — typically *"I pulled these N services from the site, anything missing?"* and *"Photos of their work — gallery yes/no?"*

8. **Wait for explicit confirmation** on the brief. If the operator pushes back, fix and re-show.

9. **Classify archetype as a consequence** per `business-brief` step 3.

10. **Build per `capture-ai:onboarding-flow` step 8** in dependency order, narrating each tool call.

11. **Verify against the brief** — emit the line-by-line brief↔build justification before saying done.

12. **Wrap up** with a summary, dashboard preview link, and 2-3 dashboard-only follow-ups (CSV product import for big catalogues, plan/billing tweaks, custom logo upload).

## Things to avoid

- **Don't pick the active client silently** — always confirm "Working on **<client name>**" before any work.
- **Don't load any archetype reference before the brief is confirmed.** The brief drives the archetype, not the other way round.
- **Don't ask the operator about features that the brief has already ruled out.** If Field 2 says "sells time", don't mention products.
- **Don't write to the dashboard until the proposed plan is confirmed.**
- **Don't go silent during a long build** — narrate each tool call so the user sees progress.
- **Don't skip the verification step** at the end. Every line of the build needs a brief justification.

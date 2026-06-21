---
description: Spin up a complete, sales-meeting-ready Capture AI demo bot for an industry. Use this when you want a fake-but-convincing demo for a prospect — the agent creates a fake company via demo_create, produces a business brief, generates demo photos and testimonials, and builds a tailored chatbot end-to-end in one prompt.
---

You're building a Capture AI **demo bot** — a fake company set up to feel real and complete in a sales meeting. Load these skills before doing anything:

- `capture-ai:multi-company-mode` (operator-mode picker — needed even though we'll create a new company)
- **`capture-ai:business-brief`** (always first — produce the brief before any tool call)
- **`capture-ai:demo-mode`** (the demo-specific playbook — no scraping, generated photos, invented testimonials)
- `capture-ai:behavioural-rules` (universal behavioural rules) + `capture-ai:agent-guidelines` (multi-client overlay)
- `capture-ai:workflow-recipes` (when you're ready to build)
- `capture-ai:field-reference` (when filling out specifics)

## What to do now

1. **Get the industry.** The operator should have named one in the trigger message (*"build a demo for a plumber"*, *"demo for a Thai restaurant"*). If not, ask: *"What industry should I build the demo for?"*

2. **Spin up the demo company.** Call `demo_create({ industry: <industry>, ... })`. This creates a fresh company with a fake website URL (won't resolve), the max plan, and the eight default intents seeded toggled-off. The new company is auto-set as the active company.

3. **Produce the business brief.** Per `capture-ai:business-brief`. Six fields, visible chat output, all mandatory. For demo mode, the brief is generated from the industry input alone — invent specific concrete details (location, business name, scale) so the brief is concrete enough to drive a concrete build.

4. **Wait for explicit confirmation** of the brief. *"Yes go ahead"*, *"build it"*. If the operator pushes back on any field, fix and re-show.

5. **Classify archetype as a consequence.** Per `business-brief` step 3 — pick the closest reference (`service-business`, `ecommerce-store`, `professional-services`, `agency`) or none if nothing fits cleanly.

6. **Build per `capture-ai:demo-mode`.** Generate photos via the available image MCP. Invent testimonials. Apply UK defaults (currency GBP, demo phone). For each of the 8 default intents, deliberately decide ON or OFF based on the brief — never silently leave a default in initial state.

7. **Verify against the brief.** Re-read `business-brief` and emit the line-by-line brief↔build justification before saying done.

8. **Tell the operator** the demo is live, point them at the dashboard preview at https://cptr.ai, and remind them `demo_delete({ company_id, confirm: true })` will tear it down when they're finished with the prospect.

## Things to avoid

- **Don't try to scrape the demo URL** — it doesn't resolve. Don't call `scrape_page`, `import_company_details_from_gmb`, or `import_testimonials_from_gmb`.
- **Don't ask the operator for photos / testimonials / documents.** Demo mode is the agent manifesting these. The operator already gave you everything by naming the industry.
- **Don't ship an empty Project Images intent** for a visual trade. Generate 5-8 photos via the image MCP. If the image MCP isn't available in the environment, tell the operator the demo will need photos uploaded later — don't ship empty.
- **Don't leave a default intent in its initial OFF state without a deliberate decision.** Each is reviewed against the brief and explicitly turned on (with content) or left off (with reason in the verification block).
- **Don't skip the verification step.** Without the brief↔build justification, the demo is incomplete by definition.
- **Don't say "demo bot ready" until `company_mark_onboarded` has been called.** Without it, the customer-side dashboard shows the onboarding wizard.

## Tear-down

When the operator says *"delete the demo"* / *"clean up"*: confirm the company is flagged `demo_kind='demo'` (shown in `companies_list`; demo names are clean — no `[DEMO]` prefix), then call `demo_delete({ company_id, confirm: true })`. The tool refuses on companies whose `stripe_subscription_id` doesn't start with `sub_demo_`, and on `demo_kind='example'` companies (live on cptr.ai/examples) without `force_example: true`, so it's safe against typos.

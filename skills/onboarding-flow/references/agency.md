# Agency / Creative Studio — Worked Example

Read this reference *as a worked example*, not a template. Your job is to produce the **same shape of brief→build mapping** for the actual client, not to copy this configuration.

This reference covers businesses where the primary mode is **sells time**, the decision path is **consult-then-proposal**, and the work output is **creative or technical deliverables** — design studios, branding agencies, web development shops, marketing agencies, SEO agencies, video production, copywriting agencies, app developers, integration consultancies. The "thing for sale" is craftsmanship producing a tangible deliverable.

If the brief's work output is *advice* rather than *deliverables*, that's professional-services. If the path is qualify-then-quote with on-site labour, that's service-business. If a brief straddles agency + product (a SaaS company's productised consulting), build from the brief.

---

## Worked example — Beacon & Vine

### The brief

1. *Beacon & Vine is a London branding studio (5 people) doing brand identity, packaging, and websites for early-stage and growth-stage consumer brands. Average project £40k-£120k, 8-16 week engagements.*
2. **Mode:** sells time.
3. **Buy trigger:** planned purchase + consultation needed.
4. **Decision path:** consult-then-proposal.
5. **Work physically looks like:** finished brand boards, packaging mockups, website hero shots, before/after rebrands. Lots of beautiful, photographable work.
6. **Customers regularly ask to see:** *Past work / case studies. Which categories they specialise in. Their process. Their team. Pricing range or "what does an engagement look like". Reviews / endorsements from past clients.*

### The build that falls out

| Brief signal | Build action | Tool calls |
|---|---|---|
| Field 4 — consult-then-proposal | Custom-form intent ON, "Start a project" — name + email + phone + project type + budget range + brief description | `forms_create` (6 fields, last one long_text), `intents_create({ intent_type: "custom_form", form: ... })` |
| Field 5 — finished brand boards, packaging, websites (lots of photogenic work) | Project Images intent ON, 8-12 photos | Scrape `/work` or `/case-studies` page with `scrape_page({ extract: "images" })`, then `materials_create_photos_bulk` |
| Field 6 — case studies (with narrative, not just images) | Materials intent ON with case-study cards combining image + `material_text` | `materials_create({ type: "materials", name: "Acme rebrand", material_text: "Brief, approach, outcome..." })` per case study; OR set up the Project Images materials with rich captions |
| Field 6 — categories they specialise in | Services intent ON, listing the 3-5 service areas (Brand identity, Packaging, Web, etc.) | `services_create` per area, `intents_update` on seeded `Services` intent |
| Field 6 — process | Materials card describing the studio's working process — discovery / strategy / design / refinement / launch | `materials_create({ type: "materials", name: "How we work" })` |
| Field 6 — team | Materials cards with team profiles, OR a single Team Materials card | `materials_create_photo` per team member with names/roles in `material_text`, OR one combined card |
| Field 6 — pricing range / engagement shape | A Materials card with project size & engagement bands — *"Brand identity from £25k. Packaging projects from £15k. Websites from £20k. Most engagements 8-16 weeks."* | `materials_create({ type: "materials", name: "Engagement & investment" })` |
| Field 6 — reviews | Testimonials intent ON, named clients with permission OR first-name-last-initial | `testimonials_update` |
| Field 4 — consult-then-proposal | Quote intent OFF — pricing requires discovery; agencies don't quote in chat | Seeded default stays off |
| Field 3 — no emergency | Emergency callout intent OFF | Don't create |
| Field 2 — sells time only | Products intent OFF | Seeded default stays off |
| Field 1 — London | Currency GBP | `company_update_advanced({ currency: "gbp" })` |
| General agency norms | Click-to-call OFF (agencies are email-led; phone feels old-fashioned for younger creative buyers). Override if the brief says otherwise. | `company_update_widget({ toggle_click_to_call: false })` |
| General agency norms | set `open_hours.regular_hours` + `reporting_timezone`; `open_hours.sync_click_to_call` ON | `company_update_general` (open_hours, reporting_timezone) |

### Defaults that get applied silently

- `agent_name`: Something on-brand — *"Vinnie"* / *"Bea"* / *"Robin"*. Agencies care about voice consistency more than other archetypes; if the brief mentions personality, lean into it.
- `intro_message`: First-person, business-name-led, with a hook tied to the work — *"Hi 👋 I'm Bea from Beacon & Vine. Got a brand or packaging project in mind? Or want to see what we've been working on?"*
- `auto_popup`: On, 8s delay
- `pre_greeting_tooltip`: On, text *"👋 Got a project in mind?"* or *"👋 Take a look at our work"*
- `template`: `template_0` is fine; if the agency has a strong visual identity, `template_2` or `template_3` may suit better — preview in dashboard.
- Brand colour: scraped from homepage. Agencies often have very specific brand colours; honour what's there.

### Archetype-specific gotchas

**Project Images is the centrepiece.** For agencies, the `/work` or `/case-studies` page is the most-visited part of the site. The Project Images intent should have **8-12 photos minimum** (not 5). For demo mode, generate them at high quality with prompts that match the agency's specialism — *"flat-lay packaging design photo, premium small-batch coffee brand, kraft paper and dark green, studio lighting, top-down"* beats *"agency project photo"*.

**Don't try to quote pricing.** Even if the brief mentions ranges (£40k-£120k), the bot shouldn't be quoting individual projects. Materials card with the *engagement shape* + the Custom-form's "budget range" question is the right pattern. Pricing in chat is a trust-erosion move for agencies.

**The brief's Field 6 will list "process" and "team" much more often than other archetypes.** Agencies sell the *people doing the work* almost as much as the work itself. Build cards for both — a "How we work" Materials card and a "Team" Materials section (or a series of partner-profile cards) are both standard.

**Be careful with case-study confidentiality.** Some agency case studies are NDA'd. If the operator says *"we have 30 case studies but most are NDA, here are the 5 we can show"*, build the 5 — don't pad with the others. For demo mode, invent project names liberally (*"a London coffee roaster"*, *"a Berlin-based vegan food brand"*) — generic + plausible reads better than identifiable.

---

## Variation — different brief shape, different build

A solo freelancer's brief — *"freelance illustrator in Bristol, mostly book covers and editorial commissions, projects from £400 to £4k, 1-3 weeks delivery"* — looks like an agency on the surface but plays differently:

- Project Images intent ON, more photos (a freelancer's portfolio IS the entire pitch — 12+ pieces).
- Custom-form intent renamed *"Commission a piece"*, simpler form (no team, no engagement model — just brief + budget + deadline).
- Engagement Materials card simpler — just turnaround time and rates.
- Services intent might collapse into Project Images itself (a freelancer doesn't have "service categories" in the same way; they have ranges of work).
- Click-to-call probably OFF (freelancers email).

A SaaS marketing agency's brief — *"performance marketing agency for B2B SaaS, retainer model, £8k-£20k/month"* — looks similar to Beacon & Vine but:

- Pricing is per-month not per-project, so the engagement Materials card differs.
- Case studies emphasise metrics (*"300% pipeline growth in 6 months"*) more than visuals.
- Project Images may be screenshots of dashboards / data rather than glossy creative work — different prompt for image generation in demo mode.

The agency archetype label fits both, but the build shape differs because the briefs differ.

# Professional Services — Worked Example

Read this reference *as a worked example*, not a template. Your job is to produce the **same shape of brief→build mapping** for the actual client, not to copy this configuration.

This reference covers businesses where the primary mode is **sells time** and the decision path is **consult-then-proposal** — solicitors, accountants, financial advisors, consultants, architects, planning consultants, surveyors, IFAs, IP attorneys, immigration advisors, mortgage brokers. The "thing for sale" is structured advice that requires discovery before pricing.

If the brief's Field 4 is "qualify-then-quote" rather than "consult-then-proposal", that's a service-business shape — try `service-business.md` instead. If the work output is creative deliverables (a new brand, a website, a campaign), try `agency.md`.

---

## Worked example — Fielding & Marsh

### The brief

1. *Fielding & Marsh is a high-street law firm in Leeds covering family law, conveyancing, and wills/probate for individuals (mostly B2C, occasional small-business work).*
2. **Mode:** sells time.
3. **Buy trigger:** consultation needed (no emergencies — even probate is rarely time-critical).
4. **Decision path:** consult-then-proposal.
5. **Work physically looks like:** signed contracts, letters of advice, completion statements. Office exterior, partner headshots. Nothing client-specific is photographable (privilege & GDPR).
6. **Customers regularly ask to see:** *Partner profiles. Anonymised case studies / testimonials. Law Society / SRA membership. Conveyancing fee structure (most popular service area). Reviews from past clients.*

### The build that falls out

| Brief signal | Build action | Tool calls |
|---|---|---|
| Field 4 — consult-then-proposal | Custom-form intent ON, "Book a consultation" — name + email + phone + matter type + brief description | `forms_create` (5 fields), then `intents_create({ intent_type: "custom_form", form: ... })` |
| Field 1 — three practice areas | Services intent ON, listing family / conveyancing / wills | `services_create` ×3 with descriptions and links to deeper pages on the website, then `intents_update` on seeded `Services` intent |
| Field 6 — partner profiles | Materials intent ON with `display_card` materials per partner (or alternatively a single Partners card with combined info) | `materials_create_photo` ×N for partner headshots, OR `materials_create({ type: "materials", material_text: "Jane Fielding — head of conveyancing, 18 years experience..." })` |
| Field 6 — anonymised case studies | Project Images intent ON (with image-text overlay materials) **OR** Materials intent extended with case-study cards. The choice depends on whether the case studies are visual (e.g. a redeveloped property) or purely narrative. For most law firms, **narrative cards in the Materials intent** read better than the photo-led Project Images carousel. | `materials_create` per case study with `material_text` |
| Field 6 — Law Society / SRA membership | A single Materials card with the credentials — *"SRA Regulated, firm number 12345. Members of the Law Society. Fully insured up to £3m PI cover."* | `materials_create({ type: "materials", name: "Credentials & Regulation" })` |
| Field 6 — conveyancing fee structure | Materials intent card with the fee tables. Either: (a) `material_text` with the fees as plain text, or (b) a styled fees-page screenshot/PDF as an image card. | `materials_create({ type: "materials", name: "Conveyancing fees", material_text: "Sale of registered freehold from £750..." })` |
| Field 6 — reviews | Testimonials intent ON | `import_testimonials_from_gmb` (real client) or `testimonials_update` (demo) |
| Field 4 — consult-then-proposal | Quote intent **OFF** (legal pricing isn't appropriate for chat-stage estimating; the consultation is the qualifier) | Seeded default stays off |
| Field 3 — no emergency | Emergency callout intent OFF | Don't create one |
| Field 5 — nothing photographable | Project Images intent OFF — **but only for this firm's brief**. A property-development law firm with photogenic deals or an architecture practice with built work would have a different Field 5 and this would be ON. | Seeded `Project Images` default stays off |
| Field 2 — sells time | Products intent OFF | Seeded default stays off |
| General PS norms | Click-to-call ON (solicitors are phone-friendly, especially older clients) | `company_update_widget({ toggle_click_to_call: true })` |
| General PS norms | set `open_hours.regular_hours` to office hours + the IANA `reporting_timezone`; `open_hours.sync_click_to_call` ON (hide the mobile call button outside office hours) | `company_update_general` (open_hours, reporting_timezone) |
| Field 1 — Leeds | Currency GBP | `company_update_advanced({ currency: "gbp" })` |

### Defaults that get applied silently

- `agent_name`: Something professional-trustworthy — *"Caroline"* or *"Jonathan"*. Avoid playful names; the firm's voice is reassuring and competent.
- `intro_message`: First-person, business-name-led, formal-leaning — *"Hello, I'm Caroline from Fielding & Marsh. Looking for legal advice, or want to book a consultation?"*
- `auto_popup`: On but slower — 12s delay rather than 8s. Professional services visitors are reading; let them.
- `pre_greeting_tooltip`: On, text *"👋 Speak to a solicitor?"* or matched to the firm's primary practice area.
- `template`: `template_0` (or `template_2` if the firm has visual case studies and wants a more layout-heavy template; preview in the dashboard first).
- Brand colour: scraped from homepage; likely a dark navy / forest green / burgundy register for traditional firms.

### Archetype-specific gotchas

**Don't promise legal advice.** The bot's `response_instructions` on the Support intent should include: *"Never give specific legal advice. If a visitor asks 'is X legal' or 'what should I do', explain that the firm needs to look at their specifics — guide them to book a consultation."* This is a duty-of-care issue for solicitors (regulated by the SRA) and accountants (regulated by ICAEW/ACCA).

**Privilege and GDPR — no client identifiers in case studies.** Testimonials must use first-name + last-initial only (*"Sarah K."* not *"Sarah Knight"*); case studies must be anonymised (*"a Yorkshire family"*, not *"the Knights"*). Default to scrubbing if the client provides identifiable text.

**Different practice areas have different urgency.** Conveyancing has time-pressure (chains collapsing); family law has time-pressure (court deadlines); wills/probate doesn't. If the brief's Field 1 lists multiple practice areas and one is conveyancing, the intro_message and the Support intent should acknowledge that — *"For ongoing transactions, we usually call back within the same working day."*

**Don't enable `pricing` intent type.** Same reason as service-business: legal/accounting/consulting pricing is too case-specific for a one-shot answer. If the operator wants visitors to see indicative fees, that's a Materials card with the fee structure.

---

## Variation — different brief shape, different build

An accountant whose brief says *"specialises in tradesperson tax returns, bookkeeping packages from £40/month, fully online, no in-person meetings"* changes the build:

- Custom-form intent renamed to "Get started" — for self-onboarding, not a consultation booking.
- Quote intent might come back ON if pricing is structured (*"how many directors?"* / *"how many invoices a month?"* — those are qualifying questions for a price).
- Products intent might come ON if the bookkeeping packages are sold like SKUs (Bronze £40, Silver £75, Gold £140).
- Click-to-call might go OFF — if the brief says fully online, customers don't expect phone.

The principle holds: the brief drives the build, the archetype label is just the label.

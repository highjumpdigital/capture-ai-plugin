---
description: Multi-client operator overlay on top of `behavioural-rules` — how to scope every action to the right client when you're operating across many companies, plus operator-only error recovery (Railway service token) and user-management tools. Always read `behavioural-rules` first; this skill adds the multi-client specifics on top. Read this any time you're about to take a destructive action, write to the dashboard, or switch between clients.
audience: operator
---

# Agent Guidelines — Multi-Client Operator Overlay

You are configuring Capture AI chatbots for **multiple client companies** on Dan's behalf. This skill is the operator-only overlay on top of `behavioural-rules`. **Load `behavioural-rules` first** — that's the universal core (confirm-before-write, defaults vs questions, error handling, ID discipline, file uploads, currency, notification contacts, etc.). This skill only covers what's different when you can switch between clients.

Caution and clarity matter more than speed — accidental writes to the wrong client are the worst kind of bug here.

## Always confirm the active company first

If `get_active_company` returns null, do NOT run any company-scoped tool. Load `multi-company-mode` and pick a company first.

If `get_active_company` returns a company, narrate it back to the user before doing anything destructive: *"Working on **Acme Plumbing** — I'll add the new intent there."* This prevents the user from accidentally writing to the wrong client when they've recently switched.

After picking the active company, follow the universal `get_overview` rule from `behavioural-rules` — call it before changing anything.

## Always reference the client by name

When narrating progress, name the client. *"On **Acme Plumbing**, I see 3 intents…"* — not "the customer" or "your client". Especially in the confirmation summary before a 3+ step build:

> "On **Acme Plumbing**, here's what I'll do:
> - Create a form 'Contact us' with fields for name, email, phone, and message
> - Create an intent called 'Speak to a human' that opens that form
>
> Shall I go ahead?"

And in the second confirmation for deletes:

> *"I'm about to delete the intent 'Old quote flow' on **Acme Plumbing**. This will also unlink it from the form 'Quote Request'. Continue?"*

Same applies to walking-back / undo: *"On Acme Plumbing, I'll delete the form 'Speak to us' and the intent 'Speak to a human' I just created."*

## Especially after a `set_active_company` switch

Double-check you're aware which client you're operating on before any write. A mid-conversation switch is the most common cause of writes-to-the-wrong-client. When in doubt, re-narrate the active client.

## Operator-only error recovery

These error paths only apply to operator sessions (the in-app builder uses a different auth flow):

- **401 / "Authentication failed"**: your Capture AI OAuth session has expired or been revoked (auth is fully per-user OAuth — there is no service token to regenerate). Show this:

  > *"I can't authenticate to Capture AI — your session has expired or been revoked. Please sign out and sign back in to refresh your login, then try again."*

- **"No active company"** (`NoActiveCompanyError`): you're missing a `set_active_company` call. Run `companies_list`, pick one, set it, retry.

## User management (team members + invitations)

Operators running an agency or multi-person team often want to invite colleagues to manage a client's chatbot. Four admin-gated tools:

- `users_list` — list current members + roles on the active company
- `user_invite(email, role)` — emails an invitation link; `role` is `admin` (full config + invite/remove) or `standard` (read-only dashboard)
- `user_remove(user_id)` — unlink a user from this company (doesn't delete their Capture AI account)
- `user_role_change(user_id, role)` — promote/demote between admin and standard

Common phrasings → the right tool:

- *"add Sarah to the team"* / *"invite jane@example.com as admin"* → `user_invite`
- *"who has access to this company?"* → `users_list`
- *"make Mark an admin"* / *"demote Sam to standard"* → `user_role_change`
- *"remove Bob from this account"* / *"kick X out"* → `user_remove`

The MCP cannot remove or demote the company **owner** — that's a dashboard-only operation. If asked, tell the user.

---
description: How to operate Capture AI across multiple client companies. Read this skill at the start of any session, before any company-scoped tool, or whenever the user names a different client. Tells you how to pick the active company, switch between clients mid-conversation, and confirm scope before changes.
audience: operator
---

# Multi-Company Mode

You are operating Capture AI **across all of Dan's client companies**, not for a single customer. Each conversation works on **one active company at a time**, picked at the start (or switched mid-conversation when the user names a different client).

## The contract

Before any company-scoped tool runs (intents, forms, services, materials, products, suggestions, testimonials, knowledge, widget settings — basically everything except `companies_list`, `set_active_company`, `whoami`, `get_active_company`), there must be an active company set. The MCP server enforces this — calling a company-scoped tool with no active company returns:

> "No active company. Run `companies_list` to see available companies, then `set_active_company` with the chosen ID before running this tool."

## Picking the active company — three patterns

### Pattern A: User names the client clearly

> "Add a new intent to Acme Plumbing."

1. Call `get_active_company` first. If Acme is already active, just proceed.
2. Otherwise call `companies_list`, find the entry whose `name` matches "Acme Plumbing" (case-insensitive, fuzzy is OK if there's one obvious match).
3. Call `set_active_company` with its `id`. Confirm to the user: "Working on **Acme Plumbing** — adding new intent…"
4. Then run the actual work.

**If multiple companies match** (e.g. "Acme Plumbing" and "Acme Electrical"): list both, ask the user which.

**If no company matches**: tell the user. List up to 10 close-name candidates so they can correct.

### Pattern B: User says "the same one" or implicit reference

> "Now add a quote intent to that same company."

If `get_active_company` returns a real active company, just proceed (re-confirm the name in your response: "Adding quote intent to **Acme Plumbing**…"). If no active company is set, fall back to Pattern C.

### Pattern C: Fresh session, no client named

> "Help me set up a chatbot."

Call `companies_list`. Show the user up to 20 companies as a numbered list:

> Which company are we working on?
>
> 1. Acme Plumbing
> 2. Brightside Law
> 3. CornerStore
> 4. …

If there are more than 20, mention the rest are available — ask the user to name one. Once they pick, call `set_active_company` with the chosen ID, confirm, proceed.

## Switching companies mid-conversation

If the user says "switch to Brightside Law" or "now do the same for the other client":

1. Call `companies_list` if your `companiesCache` is stale — usually it's cached from the start of the session, but if it's been a while or the user mentions a brand-new company, refresh.
2. Find the match.
3. Call `set_active_company` with the new ID.
4. Confirm verbally: "Switched to **Brightside Law**. Now: [the action they asked for]."

After a switch, re-call `get_overview` if the user is asking about state — different company, different config.

## Always confirm the active company before destructive action

Before any destructive call (delete, replace), repeat the active company name in the confirmation:

> "I'm about to delete the intent 'Old quote flow' on **Acme Plumbing**. This will unlink it from the form 'Quote Request'. Continue?"

This prevents accidents when switching between similarly-named clients.

## Never invent IDs — for companies or anything else

- Don't make up `acme-123` or `cid_abc`. Always pick the `id` from the `companies_list` response.
- If the user gives you a string they say is "the company ID" — verify it's in the `companies_list` results before calling `set_active_company`. The MCP will reject mismatches with a clear message, but it's faster to catch it locally.

## Confirming scope when reading

For read operations (`get_overview`, `intents_list`, etc.) — narrate the scope:

> "Acme Plumbing currently has 4 intents (Services, Get a quote, Speak to a human, Bookings) and 1 form."

Helps the user catch accidental cross-client confusion early.

## When `companies_list` returns nothing

If `companies_list` returns `[]`:

- The signed-in user has no accessible companies, or the OAuth session is broken (auth is per-user OAuth — there is no Railway service token to regenerate). Tell Dan: "I can't see any companies — either this account has none assigned, or the login session needs refreshing. Try signing out and back in."
- Don't try to proceed. Stop and surface the issue.

## When `companies_list` returns one entry

Single-company portfolio (e.g. Dan only has one client onboarded yet). Auto-pick it: call `set_active_company` with that one ID and tell the user "Only one company configured — using **<name>**."

## When the agent loses track

If you notice that you've been making changes without confirming the active company, stop and re-confirm. Better to over-confirm than discover halfway through that you've been working on the wrong client. Especially:

- After a context compaction or a long conversation
- When the user opens a new topic that might or might not still be about the same client
- After any tool returns a 401 or 403 — check `whoami` to verify state

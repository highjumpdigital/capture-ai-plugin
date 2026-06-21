# Capture AI — Claude Plugin

Configure **any** Capture AI client chatbot through natural language inside [Claude Code](https://claude.com/claude-code) or [Claude Cowork](https://claude.com), using your normal Capture AI dashboard credentials.

This is the per-user OAuth plugin (v0.4+): the MCP server is its own OAuth 2.1 + PKCE provider. On first use you're redirected to a hosted login page where you sign in with your Capture AI dashboard email and password. The MCP then operates only on the companies your account has access to — a super-admin user (e.g. an HJD operator) sees every client; a regular customer sees only theirs.

---

## Install

### Claude Code (recommended — one-liner + auto-updates)

Add the Capture AI marketplace once, then install. Claude Code keeps the plugin up to date for you:

```bash
/plugin marketplace add highjumpdigital/capture-ai-plugin
/plugin install capture-ai@capture-ai
```

That's it. New releases (we bump the version in the plugin) are picked up automatically the next time you start Claude Code — no re-downloading.

The first time you call any Capture AI tool, Claude Code detects the OAuth requirement and opens a browser tab to the hosted login page — sign in with your dashboard email + password. The bearer is stored locally; future sessions pick it up automatically.

### Claude Code (manual zip — fallback)

1. Download `capture-ai-plugin-<version>.zip` from the latest release:

   → **<https://github.com/highjumpdigital/capture-ai-plugin/releases/latest>**

2. Unzip into your local Claude Code plugins folder:

   ```bash
   mkdir -p ~/.claude/plugins/local
   unzip capture-ai-plugin-*.zip -d ~/.claude/plugins/local/capture-ai
   ```

3. Open a new Claude Code session and call any Capture AI tool to trigger the OAuth login (as above). Manual installs do not auto-update — re-download when a new release ships.

### Claude Cowork

1. Download the same zip from the releases link above.
2. Open Claude Cowork. From the **Customize** menu, choose **Browse plugins** → **Upload custom plugin** (or the equivalent in your Cowork build), and select the zip.
3. The first time the agent uses a Capture AI tool, Cowork prompts you to authorise — sign in with your Capture AI dashboard credentials in the popup. After that, every conversation in your workspace can use the plugin.

### Try it

Once installed, the plugin's tools and skills are available. Try one of:

- *"What's currently configured on Acme Plumbing?"*
- *"Onboard a new client — their site is https://example.com"*
- *"Build me a demo bot for a Thai restaurant"*
- *"/capture-status"* (Claude Code) or pick from the `/` menu (Cowork)

---

## What it does

The plugin teaches Claude how to:

- Pick which client to operate on (and switch mid-conversation).
- Audit a client's current Capture AI setup.
- **Onboard a real client** — scrape their website + Google Business listing, produce a written six-field business brief, get your confirmation, and build a tailored chatbot end-to-end.
- **Build a demo bot** for a sales meeting — fake company via `demo_create`, business brief generated from the industry input, photos generated via the available image MCP, plausible testimonials invented, no "we'll add this later" gaps.
- Add, edit, or remove intents, forms, services, suggestions, products, knowledge, testimonials.
- Customise the widget — brand colour, intro message, auto-popup, click-to-call, currency, etc.
- Walk through what visitors will actually see for a given intent.

### How it reasons (the business brief)

Before any onboarding or demo build, the agent produces a **written business brief** in chat — six fields covering what the business does, how customers buy, what the work looks like, and what customers regularly ask to see. The brief drives every later configuration decision and is verified line-by-line at the end of the build.

This is the bit that stops the agent from suggesting brochures for plumbers, forgetting to add menus for restaurants, or generally treating "industry name = feature checklist". You confirm the brief before any tool call writes to the company; you can correct it in seconds rather than fixing the build afterwards.

### Slash commands

In Claude Code these are typed as `/capture-ai:<command>`. In Cowork they appear in the `/` skill picker. Either way, you can also just chat naturally — Claude reads the bundled skills and routes itself.

- **`/capture-ai:capture-onboard`** — onboard a real client end-to-end (scrape → brief → propose → build → verify).
- **`/capture-ai:capture-demo`** — spin up a complete, sales-meeting-ready demo bot for an industry.
- **`/capture-ai:capture-status`** — read-only audit of the active client's current configuration.
- **`/capture-ai:capture-add-intent`** — guided creation of a new intent on the active client.
- **`/capture-ai:capture-edit-widget`** — customise the active client's widget.
- **`/capture-ai:capture-test-flow`** — walk through what a visitor sees for one of the active client's intents. Read-only.

### Just chat naturally

You don't have to use slash commands. Try:

- *"Switch to Brightside Law and add a Black Friday special."*
- *"Change Acme Plumbing's brand colour to teal."*
- *"Build a demo bot for an independent bookshop in Bristol."*
- *"Onboard a new client — Hampshire Heating, their website's hampshireheating.co.uk and their Google Maps URL is..."*

---

## What the plugin does NOT do

- **Live chat preview** — the dashboard at <https://cptr.ai> has live preview. The plugin describes what visitors will see; sanity-check visually in the dashboard.
- **CSV bulk imports for big product catalogues** — for >50 products, the dashboard's CSV importer is faster than the bulk MCP tool. The plugin will tell you when you're better off using it.
- **Plan / billing changes** — dashboard.

---

## Privacy & security

- The MCP server itself does not store your dashboard password — the OAuth flow forwards your login directly to the Capture AI backend. The MCP holds only opaque OAuth bearer tokens (encrypted at rest, AES-256-GCM) that map back to a stored Capture AI JWT.
- Your bearer scopes you to **only the companies your account already has access to** in the dashboard. A regular customer cannot see another customer's clients via the MCP. A super-admin user has cross-company visibility because that's what their dashboard role grants them.
- Be cautious with deletes — the agent confirms before destructive actions, but you should still double-check the active company name in the confirmation message.
- To revoke a user globally, revoke them in the Capture AI dashboard. Their refresh tokens fail on next use and the MCP returns 401, forcing re-authentication.

---

## Other AI agents

The Capture AI MCP server itself works with any MCP-compatible client (Cursor, Continue, custom agents using the MCP SDK). Those clients see the raw tools (`companies_list`, `intents_create`, `forms_create`, etc.) without the bundled skills and slash commands — the plugin's reasoning layer (business brief, demo mode, archetype worked examples) is specific to Claude Code and Claude Cowork.

---

## Troubleshooting

**`No active company` errors on every tool**
Run `/capture-ai:capture-status` first — it picks a client. Or chat naturally with the client name: *"what's on Acme Plumbing?"*

**`Authentication failed` errors / browser keeps asking you to log in**
Your Capture AI account's session expired or was revoked. Sign out of the plugin (Claude Code: re-run the OAuth flow on next tool call; Cowork: reconnect from the Customize → Plugins panel) and log in again with your dashboard credentials.

**`companies_list` returns empty**
Your dashboard account doesn't have access to any companies. If you're a super-admin and expect to see everything, verify your account's `user_type` is `super_admin` in the database — the OAuth path uses your normal dashboard role.

**Tools don't appear in Claude Code**
Make sure the plugin folder is at `~/.claude/plugins/local/capture-ai/` (not nested deeper). Run `/reload-plugins`, or quit and restart Claude Code.

**Plugin not showing in Cowork**
Cowork plugin installation can take a moment to propagate. Refresh the Cowork tab; if it's still missing, re-upload the zip via Customize → Browse plugins.

---

## Feedback & support

- Issues / feature requests: <https://github.com/highjumpdigital/capture-ai-plugin/issues>
- Capture AI product support: <https://cptr.ai/support>

---

## License

MIT. See `LICENSE`.

Built with care by [High Jump Digital](https://highjumpdigital.com).

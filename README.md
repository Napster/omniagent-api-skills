# Napster API — Skills

The official Claude Code plugin **and** Agent Skills package for the [Napster API](https://developers.napster.com). It gives an AI coding agent a focused skill for every API concept — personas, agents, tools, knowledge, and every deployment channel (web, audio, phone) — plus a set for agentifying your own website (WebMCP / Edge MCP — expose its real operations and live state so any compatible agent, your Omniagent included, can operate it), a framework-agnostic default panel the skill adapts to your stack, and an optional local token server for prototyping. The skills are grounded in the live documentation through the bundled Napster docs MCP server, so they stay current instead of drifting from training data.

**Where it runs:** the 20 skills (and the bundled MCP docs server) work in any tool that follows the [open Agent Skills spec](https://agentskills.io/specification) — Claude Code, Cursor, Codex, OpenCode, and others — installed via `npx skills add napster/omniagent-api-skills`. The guided **`/omniagent-quickstart`** wizard is a Claude Code slash command, so the wizard itself is Claude-Code-only; the skills it orchestrates run anywhere.

## After install, start here

- **In Claude Code, new to the API?** Run the wizard: `/napster-omniagent-api:omniagent-quickstart`. It walks you from API key to a deployed Omniagent on the channel(s) you pick. (Slash commands are a Claude Code feature — see the natural-language path below in other tools.)
- **In any tool, already know what you want?** Just say it in plain language — "create a persona", "embed the agent in my React app", "set up phone calls", "my mic isn't working" — and the matching skill fires automatically.

## Prerequisites

- A Napster developer account and an API key — see [`setup-api-key`](skills/setup-api-key/SKILL.md).
- Node 18+ (the optional local token server uses native `fetch` and has zero dependencies).
- A project to build into. The skills detect your framework or fall back to plain HTML.

## AI coding agent support

Napster provides three layers of support for AI coding agents — an **MCP server** for documentation access, **agent skills** for architectural guidance, and a **Claude plugin** that bundles everything together. Use one or all three depending on your tool.

| Layer | What it is | Best for |
|---|---|---|
| [MCP server](#mcp-server) | Free docs server for any MCP-compatible tool | Giving your agent live access to the docs |
| [Agent skills](#agent-skills) | Architectural guidance and best practices | Letting your agent generate Omniagent code that follows best practices |
| [Claude plugin](#claude-plugin) | All-in-one plugin with quickstart wizard | The fullest experience in Claude Code or Claude chat |

### MCP server

For coding agents that support the Model Context Protocol, Napster provides a free MCP server with tools for browsing and searching the documentation site. This gives your coding agent direct access to API references, guides, and examples without leaving the editor.

The MCP endpoint is `https://developers.napster.com/mcp`. Add it to your tool:

#### Claude Code

```
claude mcp add napster-docs --transport http https://developers.napster.com/mcp
```

#### Cursor

Add to `.cursor/mcp.json` in your project (or `~/.cursor/mcp.json` for all projects):

```json
{
  "mcpServers": {
    "napster-docs": {
      "url": "https://developers.napster.com/mcp"
    }
  }
}
```

#### VS Code / Copilot (agent mode)

Add to `.vscode/mcp.json` in your workspace (or in your user settings):

```json
{
  "servers": {
    "napster-docs": {
      "type": "http",
      "url": "https://developers.napster.com/mcp"
    }
  }
}
```

#### Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.napster-docs]
url = "https://developers.napster.com/mcp"
```

#### Any other MCP-capable tool

Use your tool's standard MCP HTTP server configuration with:

| Field | Value |
|---|---|
| Name | `napster-docs` |
| Transport | `http` |
| URL | `https://developers.napster.com/mcp` |

### Agent skills

Napster publishes open-source skills for coding agents that provide architectural guidance and best practices for building Omniagents — covering workflow design, channel configuration, tool integration, and deployment patterns. Combined with the MCP server, skills give your coding agent deep expertise about building with the Napster API so it can look up the docs, understand the architecture, and generate code that follows best practices.

Works in any tool that follows the [open Agent Skills spec](https://agentskills.io/specification) — Claude Code, Cursor, Codex, OpenCode, and others. In your project root:

```bash
npx skills add napster/omniagent-api-skills
```

> To check what's installed, run `npx skills list`. If your coding agent doesn't pick up the skills, start a new session.

### Claude plugin

The Napster plugin bundles the MCP server and agent skills into a single package with an interactive `/omniagent-quickstart` wizard. Setup depends on which Claude environment you use.

#### Claude Code (CLI and IDE extensions)

Recommended.

1. Add the Napster marketplace:

    ```
    /plugin marketplace add https://github.com/Napster/omniagent-api-skills.git
    ```

2. Install the plugin:

    ```
    /plugin install napster-omniagent-api@napster
    ```

    Claude Code opens the plugin's details. Choose an installation scope and confirm.

3. If the install summary says `Run /reload-plugins to apply`, load the plugin into your session:

    ```
    /reload-plugins
    ```

To confirm the plugin loaded, run `/skills`. The Napster skills appear in the list.

After install you'll have `/omniagent-quickstart` and all 20 skills auto-triggering on natural language.

#### Update the plugin

We publish plugin updates with each Napster API release.

To update the plugin manually:

1. Run `/plugin`, open the **Installed** tab, select **napster-omniagent-api**, and choose **Update now**. Or run this in your terminal:

    ```
    claude plugin update napster-omniagent-api@napster
    ```

2. Load the new version into your open session:

    ```
    /reload-plugins
    ```

Third-party marketplaces don't auto-update by default in Claude Code. To turn on auto-update:

1. Run `/plugin`, open the **Marketplaces** tab, select **napster**, and turn on auto-update.

2. When an update arrives, run `/reload-plugins` or start a new session to load it.

#### Claude (browser and desktop chat product)

1. Open your plugins. In claude.ai or Claude Desktop, open **Customize** in the left sidebar and select **Plugins**. In the browser, you can also go straight to [claude.ai/customize/plugins](https://claude.ai/customize/plugins).

2. Add the Napster marketplace:

    1. Select **Add**, then **Add marketplace**.
    2. Enter `Napster/omniagent-api-skills`. The full URL, `https://github.com/Napster/omniagent-api-skills`, also works.
    3. To update the plugin automatically, toggle **Sync automatically** on.
    4. Click **Sync**. You'll see **Marketplace added**.

    > In the browser, **Sync automatically** needs the Claude GitHub App on your GitHub account. If prompted, install it with access to any of your repositories.

3. Add the plugin. Find **Napster API** in your plugins list. Open it and select **Add**.

4. Connect the docs server. Open the plugin, go to its **Connectors** tab, and connect **developers.napster.com**. The skills load without it, but they look up API details in the live docs, so connect it before you start building.

5. Try it. In a new chat, type `/`, then `napster`, to see the skills. Or describe what you want, such as "make a digital twin of me that can answer questions on my site," and Claude picks the right skills.

### What you get

Once installed, the plugin gives your coding agent:

- Access to the full Napster API documentation via MCP
- Architectural guidance for building Omniagents
- A quickstart wizard that walks you through creating your first agent

### Manual install (any tool, or if none of the above fits)

```bash
git clone https://github.com/Napster/omniagent-api-skills
```

Then point your tool at the cloned folder — for example, with the Claude Code CLI: `claude --plugin-dir ./omniagent-api-skills`. For other tools, check their docs for "load skills from a local folder."

## What's inside

```
omniagent-api-skills/
├── .claude-plugin/plugin.json          Plugin manifest (only file in this folder)
├── .mcp.json                           Napster docs MCP server (source of truth for API details)
├── .cursor/ .vscode/                   MCP config for cross-tool use
├── commands/
│   ├── omniagent-quickstart.md         The guided end-to-end wizard
│   └── station-quickstart.md           The guided kiosk-conversion wizard
├── skills/
│   ├── setup-api-key/                  Get an API key, store it as NAPSTER_API_KEY
│   ├── create-persona/                 Create the appearance + personality entity
│   ├── create-digital-twin/            Persona from a real person — likeness + voice
│   ├── create-agent/                   Assemble a deployable Omniagent from a persona
│   ├── manage-agents/                  List, update, delete Omniagents
│   ├── create-tool/                    Define a function the agent can call mid-conversation
│   ├── add-mcp-servers/                Attach a remote MCP server or a ready-made connector
│   ├── add-knowledge/                  Upload files, define FAQs, attach to an agent
│   ├── deploy-webrtc/                  Web channel: browser audio + video via the Web SDK
│   ├── deploy-websocket/              Audio or text channel for headless/custom clients
│   ├── deploy-phone/                   Phone channel — a number the agent answers (VoIP or SIP)
│   ├── deploy-kiosk/                   In-person channel — a Napster Station (gated)
│   ├── persist-web-session/            Keep one session alive across page loads on multi-page sites
│   ├── session-runtime/                Per-session config, server events, client commands
│   ├── monitor-sessions/               List, inspect, and delete sessions; pull transcripts; webhooks
│   ├── edge-mcp-setup/                 Agentify your website — the orchestrator that runs the four skills below
│   ├── edge-mcp-plan/                  Plan what an agent can DO and SEE on your site
│   ├── edge-mcp-implement/             Build the approved plan — register tools + live state, verify at runtime
│   ├── edge-mcp-sync/                  Keep your website's agent tools in sync as your app changes
│   ├── station-convert/                Run your website on a Napster station kiosk — the orchestrator
│   ├── station-integrate/              Wire @napster-corp/station-sdk into the site
│   ├── station-kiosk-ux/               Harden the page for a public portrait touchscreen
│   ├── station-provision/              Register functions, agent + kiosk channel, .napster device file
│   ├── station-verify/                 Prove it works — local harness pass, then on-device
│   └── troubleshoot-omniagent/         The pitfall index, organized by area
└── assets/
    ├── omniagent-ui.css                Canonical panel styles (framework-agnostic)
    ├── omniagent-panel-reference.html  Canonical panel structure (header + mount + footer)
    │                                   (brand mark is inlined as SVG in the panel HTML)
    └── local-token-server/             Optional prototyping scaffold (not for production)
```

## Frameworks supported

The deploy skills detect **React, Next.js, Vue, Nuxt, Svelte, Remix, and plain HTML**, and fall back to plain HTML when the stack can't be determined. There are no per-framework component files to maintain: the default panel is one CSS file plus one structural HTML reference (`assets/omniagent-panel-reference.html`), and the skill replicates that structure into your framework's idiom (JSX, Vue template, Svelte markup, or inline HTML).

## Default UI and the "Powered by Napster" footer

The default panel includes a small `Powered by Napster` footer that links to the developer docs. It is **on by default** on every Omniagent surface. The skills will not remove it unless you explicitly ask — for example, when an enterprise deployment has its own brand chrome.

## Conceptual map

| Term | What it is | API resource |
|---|---|---|
| **Omniagent** | The deployed agent — one identity across every channel | `/public/agents` |
| **Persona** | Appearance + personality (voice is set on the agent); a **digital twin** is a persona built from a real person | `/public/companions`, `/public/digital-twins` |
| **Function** | A callable tool the agent invokes mid-conversation | `/public/functions` |
| **Knowledge base / FAQ** | Documents and curated Q&A the agent grounds answers in | `/public/knowledge-bases`, `/public/faqs` |
| **Channel** | The surface a session runs on: WebRTC, WebSocket, Phone (VoIP or SIP), Kiosk | per-session connections + `/channels/{type}` |
| **Modality** | Whether the conversation is audio, text, or video — set per connection (text is WebSocket-only) | `modality` on the connection |
| **Session** | One conversation, with its transcript, cost, and config | `/public/sessions` |

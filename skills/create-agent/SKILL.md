---
name: create-agent
description: Assemble a deployable Omniagent from a persona and a model config — attach voice, language, tools, knowledge, and provider settings via POST /public/agents. Use when the developer says "create an agent", "create an Omniagent", "turn my persona into an agent", "wire up tools and knowledge", or has a persona ID and wants something deployable. Needs a model config ID first — route to [[configure-model]] if there isn't one. Produces an agent ID. The agent is NOT publicly reachable until a channel is configured — route to [[deploy-webrtc]], [[deploy-websocket]], or [[deploy-phone]] after this.
---

# create-agent

An **Omniagent** is the deployable unit: one persistent identity — persona, voice, knowledge, tools, memory — available across every channel. You define it once and deploy it to web, audio, or phone. This skill creates the agent from an existing persona ID; the output is an **agent ID**.

The persona/agent split is deliberate: the persona holds the stable identity (face, personality — the avatar is generated once, there), while the agent holds the configuration around it. Reuse one persona across several agents when you want the same character with different tools or knowledge; reconfiguring an agent never touches the persona or its avatar.

Creating the agent does not make it reachable. End users reach it only after you configure a channel ([[deploy-webrtc]], [[deploy-websocket]], or [[deploy-phone]]).

## Prerequisites

- A persona ID (`companionId`). If you don't have one, route to [[create-persona]].
- A model config ID (`modelConfigId`): the architecture, provider, and model the agent runs on. If you don't have one, route to [[configure-model]] (the default, Realtime on Napster's infrastructure, takes one call and no credentials). Older API keys work differently; see [[configure-model]].
- A voice ID. Required. **Don't hardcode or guess the list — it changes.** Fetch the current supported voices from the docs before choosing one: the docs MCP server `fetch-page` slug `building-your-omniagent/configuration` (the Voice section), or `get-overview`. The examples below use a placeholder value; substitute a voice from that list. Note: an invalid voice is **not** rejected when you create the agent — `POST /public/agents` succeeds regardless. Problems surface later, at one of two points. **When you create the connection**, the API returns a `400` for what it can check itself: a missing `voiceId`, a digital twin whose cloned voice isn't ready, a tool / FAQ collection / MCP server that doesn't exist, a model config whose provider isn't enabled for your organization (`ProviderNotEnabled`), or an agent with no model config (`ModelConfigRequired`). **After the client connects**, the AI provider checks the rest: an unrecognized voice or model, rejected credentials, or instructions that are too long. The connection request succeeds, then the client receives a `provider_connection_aborted` event (`error.code`: `invalid_voice`, `invalid_model`, `invalid_credentials`, `instructions_too_long`, `connection_failed`) and the session closes. Get the voice right up front, and handle that event in your client.
- Optionally: tool IDs ([[create-tool]]), a knowledge base ID and/or one FAQ collection ID ([[add-knowledge]]).

## Create the agent

```bash
curl -X POST https://napster-api.napster.com/public/agents \
  -H "X-Api-Key: $NAPSTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "companionId": "comp_abc123",
    "name": "Support Agent",
    "voiceId": "alloy",
    "modelConfigId": "mc_abc123",
    "language": "en",
    "initialSpeech": "Greet the customer warmly, introduce yourself as Acme Support, and ask what they need help with.",
    "functions": ["fn_abc123"],
    "faqCollections": ["faq_abc123"],
    "knowledgeBaseIds": ["kb_abc123"],
    "providerSettings": {
      "temperature": 0.7,
      "turnDetection": { "threshold": 0.9, "prefix_padding_ms": 400, "silence_duration_ms": 500 },
      "noiseReduction": { "type": "nearField" }
    }
  }'
```

```ts
const res = await fetch("https://napster-api.napster.com/public/agents", {
  method: "POST",
  headers: { "X-Api-Key": process.env.NAPSTER_API_KEY!, "Content-Type": "application/json" },
  body: JSON.stringify({
    companionId: "comp_abc123",
    name: "Support Agent",
    voiceId: "alloy",
    modelConfigId: "mc_abc123",
    language: "en",
    functions: ["fn_abc123"],
    faqCollections: ["faq_abc123"],
    knowledgeBaseIds: ["kb_abc123"],
    providerSettings: { temperature: 0.7 },
  }),
});
const agent = await res.json();
console.log(agent.id); // agent_…
```

```python
import os, requests

res = requests.post(
    "https://napster-api.napster.com/public/agents",
    headers={"X-Api-Key": os.environ["NAPSTER_API_KEY"]},
    json={
        "companionId": "comp_abc123",
        "name": "Support Agent",
        "voiceId": "alloy",
        "modelConfigId": "mc_abc123",
        "language": "en",
        "functions": ["fn_abc123"],
        "faqCollections": ["faq_abc123"],
        "knowledgeBaseIds": ["kb_abc123"],
        "providerSettings": {"temperature": 0.7},
    },
)
print(res.json()["id"])  # agent_…
```

### Fields

<!-- request="POST /public/agents" -->
| Parameter | Type | Required | Description |
|---|---|---|---|
| `companionId` | string | Yes | The persona that defines appearance and personality. |
| `voiceId` | string | Yes, for companions | Speech output voice. Use a current supported value from the docs (see Prerequisites) — don't hardcode the list. Leave it out for a digital twin, which speaks with its cloned voice ([[create-digital-twin]]): any other voice returns `400 VoiceNotAllowedForDigitalTwin`. When you switch `companionId` from a twin to a companion, set `voiceId` in the same request. Leave it out for a Microsoft Foundry agent too, which speaks with the voice set in Foundry: setting it returns `400 VoiceNotAllowedForModelConfig` ([[configure-model]]). |
| `modelConfigId` | string | No | The model config the agent runs on ([[configure-model]]). Every session uses it, on every channel. Creating the agent without it succeeds, but opening a session or setting up a channel then returns `ModelConfigRequired` (older API keys work differently; see [[configure-model]]). |
| `providerSettings` | object | Yes | Model and audio settings (below). Can be `{}` to accept defaults. |
| `name` | string | Yes | A label for the agent. |
| `language` | string | No | ISO 639-1 code (e.g. `en`, `es`, `fr`), or one of the locale codes `en-US`, `si-LK`, `ta-IN`; on Cascade with Azure Speech recognition, a locale also sets the language Azure Speech recognizes. A plain name like `"English"` is rejected with a `400`. If set, the agent stays in that language. If omitted, defaults to English but can switch on request. |
| `initialSpeech` | string | No | How the agent opens every session, before the user speaks: an instruction it follows in its own words, not a verbatim line. Up to 4,000 characters; `""` clears it. Applies on every channel, including inbound SIP and VoIP calls. An `initialSpeech` on a channel config overrides it for that channel, and one on a connection overrides both for that session. See [[session-runtime]]. |
| `functions` | string[] | No | Tool IDs to attach. See [[create-tool]]. |
| `mcp` | object | No | Tools from remote MCP servers: `{ "servers": [...], "connectors": [...] }`. See [[add-mcp-servers]]. |
| `faqCollections` | string[] | No | The ID of **one** FAQ collection — more than one returns `400` ("At most 1 FAQ collection can be attached."). See [[add-knowledge]]. |
| `knowledgeBaseIds` | string[] | No | Up to 5 knowledge collection IDs, all with the same `provider`. The agent searches every one. See [[add-knowledge]]. `knowledgeBaseId` (one ID) is deprecated but still accepted; if you send both, `knowledgeBaseIds` wins. |
| `disableIdleTimeout` | boolean | No | By default a session closes after **3 minutes** without audio or messages (`closeReason: "idle_timeout"`, with `avatar_connection_warning` at 60/30/10 s). Set `true` to keep sessions open indefinitely. This doesn't apply to phone calls: SIP and VoIP calls always close after 3 minutes without anyone speaking. |
| `useWebSearch` | boolean | No | Let the agent search the web during conversations. Off by default; set `true` to turn it on. Agents created before 1.7 keep their setting. Without web search, the agent still answers from its model's general knowledge. Questions about a knowledge base's documents are answered only from the documents and the instructions, even with web search on. |
| `mode` | string | No | `conversation` (default) or `puppeteer` — the agent speaks only the lines your client sends with the `talk` command. Puppeteer needs a Cascade model config (`400 UnsupportedSessionMode` otherwise) and can't use SIP/VoIP (`400 TelephonyChannelNotAllowed`). Can also be set per session on `POST /public/connections` / `POST /public/ws-connections`. See [[session-runtime]]. |
| `tags` | object | No | String key-value labels, returned on every session for filtering. |

### Provider settings

`providerSettings` controls model behavior and audio processing. All fields apply on a **Realtime** model config. On **Cascade**, `instructions` works, `turnDetection` applies only at session start, and `temperature` / `noiseReduction` are ignored. On **Microsoft Foundry**, the model, tools, and knowledge come from the Foundry agent — tools defined on the Napster API aren't used ([Connect a Microsoft Foundry agent](https://developers.napster.com/docs/guides/microsoft-foundry-agent)).

<!-- request="POST /public/agents" field="providerSettings" -->
| Field | Type | Notes |
|---|---|---|
| `temperature` | float | Lower (`0.3`) = focused, higher (`0.9`) = varied. |
| `instructions` | string | Overrides the persona's system prompt without changing the persona. |
| `turnDetection` | object | VAD: `threshold`, `prefix_padding_ms`, `silence_duration_ms`. |
| `noiseReduction` | object | `{ "type": "nearField" }` (laptops/headsets) or `"farField"` (rooms). |

Recommended turn-detection defaults for voice — the API defaults are too trigger-happy and cut the agent off on breaths and background noise:

```json request="POST /public/agents"
{ "providerSettings": { "turnDetection": { "threshold": 0.9, "prefix_padding_ms": 400, "silence_duration_ms": 500 } } }
```

If the agent still interrupts itself, raise `threshold` toward `0.95` or `silence_duration_ms` toward `800`. See [[session-runtime]] for tuning these live with `set_settings` (Realtime only — on Cascade, `set_settings` changes only `instructions` and inline tools).

## After creating

The agent exists but isn't reachable. Pick a channel:

- **Web (audio + video in a browser):** [[deploy-webrtc]]
- **Audio or text (headless / custom client, over WebSocket):** [[deploy-websocket]]
- **Phone (a number the agent answers, via VoIP or SIP):** [[deploy-phone]]
- **In-person on a Napster Station (gated):** [[deploy-kiosk]]

The same agent serves all channels at once — deploy to one now, add more later.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| Session closes right after connecting with `provider_connection_aborted` (`invalid_voice` / `invalid_model` / `invalid_credentials` / `instructions_too_long`) | Voice, model, credentials, and instruction length aren't validated at agent creation or connection creation — the provider checks them when the session starts | Fix the voice (a supported value from `building-your-omniagent/configuration`) on the agent, or the model or credentials on its model config ([[configure-model]]), and open a new session |
| `400` `ModelConfigRequired` when creating the connection or channel | The agent has no `modelConfigId` | Create one ([[configure-model]]) and `PATCH` the agent with it |
| `400` `ProviderNotEnabled` when creating the connection | The model config's provider isn't enabled for your organization | Use a model config with an enabled provider, or ask Napster to enable it |
| `400` missing `providerSettings` | Field omitted | Required — send `{}` to accept defaults |
| `409` code `AgentLimitExceeded` | Organization at its agent cap (100 by default) | Delete unused agents ([[manage-agents]]) or ask Napster to raise the org's limit |
| Agent ignores attached tool | Tool ID not in `functions` | Add the ID; creating a tool does not auto-attach it ([[create-tool]]) |
| Knowledge not used | Wrong or empty `knowledgeBaseIds` | Attach the collection IDs; create collections with `provider: "azureOpenAI"` — they work on Realtime and Cascade ([[add-knowledge]]) |
| `400` `KnowledgeBaseNotFound` / `ProviderMismatch` on `knowledgeBaseIds` | An unknown collection ID, or collections with different providers | Check the IDs; attach collections that share one `provider` ([[add-knowledge]]) |
| `400` on `faqCollections` "At most 1 FAQ collection can be attached." | More than one FAQ collection ID | Merge the pairs into one collection (max 50 pairs) |
| Agent won't switch language | `language` was set | Setting `language` locks it; omit to allow switching |

## Next steps

- Give it tools from an existing service instead of writing your own: [[add-mcp-servers]].
- Manage it later: [[manage-agents]].
- Deploy it: [[deploy-webrtc]] / [[deploy-websocket]] / [[deploy-phone]].
- Per-session behavior, events, and commands: [[session-runtime]].

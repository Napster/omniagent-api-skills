---
name: configure-model
description: Choose the AI an Omniagent runs on — the architecture (Realtime, Cascade, or Microsoft Foundry), the provider, the model, and your own credentials if you use them — by creating a model config via POST /public/model-configs. Use when the developer says "pick a model", "use Cascade", "use Claude / Anthropic", "bring my own OpenAI / Azure OpenAI key", "connect my Microsoft Foundry agent", "use HUMAIN", "change the agent's model", or hits `ModelConfigRequired`. Produces a model config ID that [[create-agent]] sets as `modelConfigId`. Every agent needs one before it can open a session.
---

# configure-model

A **model config** sets the AI an Omniagent runs on: the architecture, the provider, the model, and the developer's own credentials if they use them. You attach it to an agent with `modelConfigId`, and every session the agent runs uses it, on every channel. One model config can serve many agents. The output of this skill is a **model config ID**.

An agent without a model config can't run: opening a session or setting up a channel returns `ModelConfigRequired`.

API keys used to carry the architecture and provider. They're now separate: a key only authenticates, and the model config attached to the agent sets the AI it runs on.

## Pick an architecture

Ask the developer only if they've signalled a preference (a provider, their own keys, Foundry, Arabic). Otherwise create the default: **Realtime on Napster's managed infrastructure**, which needs no credentials.

| Architecture | `provider` | When to use it |
|---|---|---|
| **Realtime** | `azureOpenAI`, `openAI` | One model listens, thinks, and answers in a single step, so conversations feel quick and natural. The default, and the right choice for a first agent. |
| **Cascade** | `cascade` | Speech recognition (ASR), the language model (LLM), and the voice (TTS) run as separate stages, each with its own provider. Use it for control over the parts (for example Claude as the LLM), for HUMAIN, or for **puppeteer mode** (the agent speaks only lines you send). |
| **Microsoft Foundry** | `microsoftFoundry` | The developer already built the agent on Microsoft Foundry. The Napster API connects to it and adds the avatar. Gated. The dashboard lists it under **Other**. |

`deployment` says where the model runs: `platform` is Napster's managed infrastructure (Azure OpenAI only, no credentials), `userProvided` uses the developer's own credentials.

## Create the default model config

```bash
curl -X POST https://napster-api.napster.com/public/model-configs \
  -H "X-Api-Key: $NAPSTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Production realtime",
    "provider": "azureOpenAI",
    "deployment": "platform",
    "model": "gpt-realtime-2.1-mini"
  }'
```

```ts
const res = await fetch("https://napster-api.napster.com/public/model-configs", {
  method: "POST",
  headers: { "X-Api-Key": process.env.NAPSTER_API_KEY!, "Content-Type": "application/json" },
  body: JSON.stringify({ name: "Production realtime", provider: "azureOpenAI", deployment: "platform", model: "gpt-realtime-2.1-mini" }),
});
const modelConfig = await res.json();
console.log(modelConfig.id); // mc_…
```

```python
import os, requests

res = requests.post(
    "https://napster-api.napster.com/public/model-configs",
    headers={"X-Api-Key": os.environ["NAPSTER_API_KEY"]},
    json={"name": "Production realtime", "provider": "azureOpenAI", "deployment": "platform", "model": "gpt-realtime-2.1-mini"},
)
print(res.json()["id"])  # mc_…
```

The response returns the model config `id`, plus the `architecture` the provider implies (`realtime`, `cascade`, or `microsoftFoundry`). Secrets never come back in full: an API key is returned as its first and last three characters around asterisks (`sk-****************xyz`).

### Fields

<!-- request="POST /public/model-configs" -->
| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | A label for the model config. |
| `provider` | string | Yes | `azureOpenAI` or `openAI` (Realtime), `cascade`, or `microsoftFoundry`. Sets the architecture. Can't be changed later. |
| `deployment` | string | Yes, except for `cascade` | `platform` (Azure OpenAI only) or `userProvided`. Leave it out for `cascade`; each stage sets its own. |
| `model` | string | Depends | Required on `platform`: `gpt-realtime-2.1-mini` or `gpt-realtime`. Any other model returns `400` with the allowed list. Required for `userProvided` Azure OpenAI, where it's the developer's deployment name. Not allowed for `microsoftFoundry`. |
| `transcriptionModel` | string | No | The model that transcribes the user's speech, on `platform` Realtime only (`400` anywhere else). Leave it out for the default. |
| `azureOpenAiCredentials` | object | For `userProvided` Azure OpenAI | `url` and `apiKey` of the developer's Azure OpenAI resource. |
| `openAiCredentials` | object | For `openAI` | The developer's OpenAI `apiKey`. |
| `microsoftFoundryCredentials` | object | For `microsoftFoundry` | `endpoint`, `agentName`, `tenantId`, and optionally `agentVersion`. |
| `cascadeSettings` | object | For `cascade` | The `asr`, `llm`, and `tts` stages (below). |

Model names change. Don't hardcode a list: leave `model` out to get the default, or fetch the current allowed models from the docs MCP server (`fetch-page` slug `building-your-omniagent/model-configuration`).

## Realtime

| Provider | Notes |
|---|---|
| `azureOpenAI` | The default. Works on every channel, including phone. `platform` needs no credentials; `userProvided` runs on the developer's own Azure OpenAI deployment. |
| `openAI` | Connects directly to OpenAI. Always `userProvided`, with the developer's OpenAI API key. Required for MCP connectors ([[add-mcp-servers]]). |

On the developer's own Azure OpenAI deployment:

```json request="POST /public/model-configs"
{
  "name": "Realtime on our Azure",
  "provider": "azureOpenAI",
  "deployment": "userProvided",
  "model": "gpt-realtime",
  "azureOpenAiCredentials": {
    "url": "https://my-resource.openai.azure.com",
    "apiKey": "your-azure-openai-key"
  }
}
```

## Cascade

All three stages are required. Each has its own `provider` and `deployment`.

| Stage | What it does | Providers |
|---|---|---|
| `asr` | Turns the user's speech into text | `azureOpenAI`, `azureSpeech`, `humain` |
| `llm` | Decides what to reply | `azureOpenAI`, `anthropic`, `humain` |
| `tts` | Speaks the reply | `azureSpeech`, `humain` |

Azure OpenAI and Azure Speech stages can be `platform` or `userProvided`; every other provider is always `userProvided`. This one runs ASR and TTS on Napster's infrastructure and Claude as the LLM:

```json request="POST /public/model-configs"
{
  "name": "Cascade with Claude",
  "provider": "cascade",
  "cascadeSettings": {
    "asr": { "provider": "azureOpenAI", "deployment": "platform", "model": "gpt-4o-mini-transcribe" },
    "llm": {
      "provider": "anthropic",
      "deployment": "userProvided",
      "model": "claude-sonnet-4-5",
      "anthropicCredentials": { "apiKey": "your-anthropic-key" }
    },
    "tts": { "provider": "azureSpeech", "deployment": "platform" }
  }
}
```

Stage credentials: `azureOpenAiCredentials` (`url`, `apiKey`) for `userProvided` Azure OpenAI, `azureSpeechCredentials` (`region`, `key`) for Azure Speech, `humainCredentials` for HUMAIN, and `anthropicCredentials` (`apiKey`) on the `llm` stage. A stage's `model` is required on `platform` Azure OpenAI (`asr`: `gpt-4o-mini-transcribe`; `llm`: `gpt-5.4-mini`) and on `userProvided` for Azure OpenAI, Anthropic, and HUMAIN `llm`; it's not allowed for Azure Speech or HUMAIN `asr` / `tts`.

A `tts` stage can't be moved to `azureOpenAI` or `openAI`: the create or update returns `400`. Model configs whose `tts` stage already uses one keep working.

HUMAIN is an Arabic-first provider for Arabic-language agents. It's gated: the developer requests access at https://help.napster.com, or creation returns `ProviderNotEnabled`.

What works differently on Cascade:

- **No MCP.** A session with MCP servers or connectors attached returns `400 UnsupportedProvider`.
- **Provider settings:** `instructions` works; `turnDetection` applies only at session start; `temperature` and `noiseReduction` are ignored. Mid-session `set_settings` changes only `instructions` and tools ([[session-runtime]]).
- **User speech events arrive after the transcript,** so `speech_started` can't detect interruptions; interrupted responses report `reason: "interrupted"`.
- **Puppeteer mode** works only on Cascade (`400 UnsupportedSessionMode` otherwise). See [[session-runtime]].

Tools, knowledge, FAQs, and digital twins work the same as on Realtime.

## Microsoft Foundry

Gated: the developer requests access at https://help.napster.com. Always `userProvided`, no `model`:

```json request="POST /public/model-configs"
{
  "name": "Foundry support agent",
  "provider": "microsoftFoundry",
  "deployment": "userProvided",
  "microsoftFoundryCredentials": {
    "endpoint": "https://my-resource.services.ai.azure.com/api/projects/my-project",
    "agentName": "support-agent",
    "agentVersion": "3",
    "tenantId": "00000000-0000-0000-0000-000000000000"
  }
}
```

- `endpoint`: the project's **Home** page in Microsoft Foundry → **Project endpoint**.
- `agentName` / `agentVersion`: the project's **Agents** page, the name exactly as listed and the number in the **Version** column.
- `tenantId`: Azure Portal → **Microsoft Entra ID** → **Overview**.

Before the first session works, in Azure and Foundry:

1. Assign the **Foundry User** role to the **Napster.API** application on the Foundry resource (Azure Portal → **Access control (IAM)** → **Add role assignment**). Without it, sessions fail to start with `provider_connection_aborted` and `invalid_credentials`. A new assignment can take a few minutes.
2. The Foundry agent must have **Interaction type** **Text** with **Voice mode** on, saved.

The model, tools, knowledge, and voice come from the Foundry agent: tools defined on the Napster API aren't used, `set_settings` isn't supported, and digital twins and the SIP / VoIP channels aren't supported. To pick up changes to the Foundry agent, save a new version there and update `agentVersion`. Full walkthrough: docs `fetch-page` slug `guides/microsoft-foundry-agent`.

## In the dashboard

The developer can also create one at [napster-api.napster.com/admin](https://napster-api.napster.com/admin): select the organization and project, **Model configs** (under **Build**) → **+ New model config**, enter a name, choose **Realtime**, **Cascade**, or **Other**, pick the provider and model, tick **Use my own credentials** for `userProvided`, then **+ Create model config**.

## Attach it to an agent

Set `modelConfigId` when creating the agent ([[create-agent]]), or switch an existing agent with `PATCH /public/agents/{agentId}` ([[manage-agents]]). Every session from then on uses the new model config, on every channel.

To see which agents use a model config:

```bash
curl "https://napster-api.napster.com/public/model-configs/agents?modelConfigId=mc_abc123" \
  -H "X-Api-Key: $NAPSTER_API_KEY"
```

## Manage model configs

| Task | Endpoint |
|---|---|
| List | `GET /public/model-configs` (filter with `search`) |
| Get one | `GET /public/model-configs/{modelConfigId}` |
| Update | `PATCH /public/model-configs/{modelConfigId}` — send only what changes. The provider, and a Cascade stage's provider, can't change; create a new model config instead. |
| Delete | `DELETE /public/model-configs/{modelConfigId}` — detach it from every agent first. |

## Common errors

| Code | Cause | Fix |
|---|---|---|
| `ModelConfigRequired` | The agent has no `modelConfigId` and the API key has no provider of its own. Returned when opening a session or setting up a channel. | Create a model config and `PATCH` the agent with its ID. |
| `ModelConfigNotFound` | The `modelConfigId` doesn't exist in this project. | Model configs are per project; use one from the same project as the API key. |
| `ModelConfigInUse` | Deleting a model config an agent still uses. | Find the agents with `GET /public/model-configs/agents` and move them to another model config first. |
| `ProviderMismatch` | A `PATCH` tried to change the provider or a Cascade stage's provider. | Create a new model config. |
| `ProviderNotEnabled` | The provider isn't enabled for the organization (HUMAIN, Microsoft Foundry). | Request access at https://help.napster.com. |
| `400` listing allowed models | `model` or `transcriptionModel` isn't offered. | Use a model from the list, or leave the field out for the default. |
| Session closes with `provider_connection_aborted` (`invalid_credentials`, `invalid_model`, …) | The provider rejected the credentials or model when the session started. | Fix the model config's credentials or model, then open a new session. See [[troubleshoot-omniagent]]. |

## Next steps

- Create the agent with this model config: [[create-agent]].
- Switch an existing agent's model config: [[manage-agents]].
